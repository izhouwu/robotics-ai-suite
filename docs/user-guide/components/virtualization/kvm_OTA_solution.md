{/* Copyright (C) 2026 Intel Corporation

SPDX-License-Identifier: Apache-2.0 */}

# KVM OTA Solution

This document describes a solution for adding over-the-air (OTA) updates to a robotics system that was set up by following the [KVM Guide](./kvm_guide.md). It explains how to convert a stock Ubuntu-based host into a layout that suits [RAUC](https://rauc.readthedocs.io/), and which components you need to develop around it.

The solution is derived from a reference demo that updates the host OS through RAUC A/B slots and the guest OS through incremental `qcow2` images, both delivered in one signed bundle. The demo's OTA client is available as a reference implementation: [ota-demo-service](https://github.com/intel-sandbox/frameworks.industrial.motion-control.robotics.ota-demo-service).

:::note
This is a solution guide, not a step-by-step recipe. Partition sizes, device names, paths, and version numbers depend on your hardware and product requirements. The snippets below are excerpts that illustrate the design; adapt them to your system.
:::

## Solution Overview

In the [Robotics KVM architecture](./kvm_guide.md#scenario), the host OS runs the real-time domain and the KVM/QEMU services, and the guest OS runs in a VM whose disk is a `qcow2` image. The OTA solution treats these parts differently:

| Part of the system | Content | OTA handling |
| --- | --- | --- |
| Host OS | RT kernel, kernel command line (CPU isolation, hugepages, IOMMU), KVM/QEMU/libvirt, OVMF and iGPU ROM files, motion control software | A full root filesystem image is written to the inactive A/B slot. The bootloader switches slots and falls back if the new slot fails to boot. |
| Guest OS | Ubuntu 24.04 guest and its workloads | An incremental `qcow2` image is deployed on top of an unchanged base image. |
| Bootloader | GRUB on the EFI system partition | Not updated. Only the GRUB environment, which holds the slot state, changes. |
| Persistent data | Device-specific configuration, logs, user data, guest disk images, RAUC status | Stored on a separate data partition that updates never overwrite. |

```mermaid
flowchart TB
  subgraph server["OTA server (HTTP with Range requests)"]
    meta["Version metadata endpoint"]
    bundle["Signed RAUC bundle<br/>manifest, host rootfs image,<br/>guest qcow2 increment, hook script"]
  end
  subgraph host["Host OS (Ubuntu 24.04, RT kernel)"]
    client["OTA client<br/>poll, trigger, monitor, report"]
    rauc["RAUC service"]
    good["Boot confirmation service"]
    qemu["KVM / QEMU"]
    subgraph disk["Main storage"]
      efi["EFI partition<br/>static grub.cfg, grubenv"]
      a["Rootfs slot A<br/>read-only"]
      b["Rootfs slot B<br/>read-only"]
      data["Data partition<br/>overlay upper layers, RAUC status,<br/>guest qcow2 chain"]
    end
  end
  guest["Guest OS (Ubuntu 24.04)"]
  client -- "(1) poll version" --> meta
  client -- "(2) install over D-Bus" --> rauc
  bundle -- "(3) stream and verify" --> rauc
  rauc -- "(4a) write rootfs image" --> b
  rauc -- "(4b) deploy guest increment" --> data
  rauc -- "(5) set boot order" --> efi
  good -- "(6) mark slot good" --> efi
  data -- "virtio disk" --> qemu
  qemu --> guest
```

An update runs as follows (slot A is active in this example):

1. The OTA client polls the server for version metadata.
2. When a newer compatible version is available, the client asks the RAUC service to install the bundle over D-Bus.
3. RAUC streams the bundle over HTTP and verifies its signature and content hashes.
4. RAUC writes the host root filesystem image to the inactive slot, and a hook script in the bundle deploys the guest `qcow2` increment to the data partition.
5. RAUC updates the GRUB environment so that the next boot tries the updated slot.
6. After the reboot, a boot confirmation service marks the new slot as good. If the slot is never marked good, GRUB falls back to the previous slot.

## Prerequisites

- A working host and guest set up according to the [KVM Guide](./kvm_guide.md), including [real-time tuning](../realtime_determinism/rt_tuning_guide.md) of the host.
- An HTTP server that is reachable from the robot and supports Range requests.
- A build environment where you can keep the bundle signing key away from the devices.

## Convert the Host to an A/B Layout

### Plan the storage layout

The main storage needs four roles:

| Role | Purpose |
| --- | --- |
| EFI system partition | GRUB, a static `grub.cfg`, and the GRUB environment file. Excluded from OTA updates. |
| Rootfs slot A | Host root filesystem. |
| Rootfs slot B | Host root filesystem, same size as slot A. |
| Data partition | Persistent data: overlay upper layers, RAUC status, and guest disk images. |

Consider the following when you size and create the partitions:

- Both rootfs slots must be large enough for the host root filesystem and its expected growth over the product lifetime.
- The data partition must hold the guest base image, its increments, and the host's persistent data.
- Guest images must not live in a rootfs slot. A system that follows the KVM Guide keeps them under `/var/lib/libvirt/images`; move them to the data partition and update the [disk path](./kvm_guide.md#disk) in the QEMU command or libvirt XML.
- Give every partition a filesystem label. The boot configuration and `/etc/fstab` then refer to labels instead of UUIDs, which differ between slots.

An existing single-rootfs installation can be converted by shrinking the root partition offline (for example from a live USB environment) and creating the second slot and the data partition in the freed space. For a new product, creating this layout at provisioning time is simpler.

### Make GRUB slot-aware

RAUC's GRUB backend expects the boot script to implement slot selection from variables in the GRUB environment: `ORDER` lists the slots in boot priority, and `<slot>_OK` and `<slot>_TRY` record whether each slot is known good and whether a boot attempt is in progress. See the [GRUB integration](https://rauc.readthedocs.io/en/latest/integration.html#grub) section of the RAUC documentation.

Replace the configuration that Ubuntu generates with `update-grub` by a static `grub.cfg` on the EFI partition that does the following:

- Loads the environment file from the EFI partition and selects the first slot in `ORDER` that is good and has not been tried yet.
- Sets the `TRY` flag of the selected slot before booting it, so that a slot that fails to boot is skipped on the next boot.
- Passes `rauc.slot=<bootname>` on the kernel command line so that RAUC can identify the booted slot.

A menu entry for one slot looks like this:

```text
menuentry "Host (slot A)" {
    search --no-floppy --label --set=root rootfs_a
    if [ -f /etc/ker_cmdline ]; then
        source /etc/ker_cmdline
    fi
    save_env A_TRY
    linux /boot/vmlinuz root=<slot A partition> ro rauc.slot=A ${KER_CMDLINE}
    initrd /boot/initrd.img
}
```

Two details keep this file independent of the content of the slots, so it never needs an update:

- **Generic kernel and initrd names.** Each slot provides `/boot/vmlinuz` and `/boot/initrd.img` as symbolic links to its own kernel and initramfs. A host update can then deliver a new RT kernel without touching the EFI partition.
- **Slot-bound kernel command line.** Each slot stores its kernel parameters in a file inside the slot (`/etc/ker_cmdline` in the demo), written as a GRUB variable assignment that `grub.cfg` sources. Parameters such as CPU isolation, hugepages, and `intel_iommu=on` are then updated, and rolled back, together with the kernel and software they belong to. Do not put a `root=` parameter in this file; the menu entry selects the root partition.

:::note
After this change, kernel parameters that were applied through the generated GRUB configuration, such as those from the [RT tuning guide](../realtime_determinism/rt_tuning_guide.md), the [KVM Guide](./kvm_guide.md#memory), or the [KVM Robotics Configurator](./kvm_config_tool_guide.md), no longer take effect. Carry them over to the slot-bound command line file.
:::

### Configure RAUC

Install RAUC and its service from the Ubuntu archive, and describe the system in `/etc/rauc/system.conf`:

```ini
[system]
compatible=<your-product-compatible-string>
bootloader=grub
grubenv=/boot/efi/EFI/ubuntu/grubenv
statusfile=/data/rauc/status.raucs
bundle-formats=plain verity

[keyring]
path=/etc/rauc/ca.cert.pem

[slot.rootfs.0]
device=<slot A partition>
type=ext4
bootname=A

[slot.rootfs.1]
device=<slot B partition>
type=ext4
bootname=B
```

- `compatible` identifies the product. RAUC rejects bundles whose manifest carries a different string.
- `statusfile` must be on the data partition so that slot status survives a slot switch.
- The keyring holds only the certificate that verifies bundle signatures. The private key stays in the build environment.

### Confirm successful boots

A slot is only kept if the system confirms it after booting. Add a systemd service that runs once the system is up and calls `rauc status mark-good`:

```ini
[Unit]
Description=RAUC Good-marking Service
ConditionKernelCommandLine=|rauc.slot
After=local-fs.target multi-user.target
RequiresMountsFor=/boot/efi

[Service]
Type=oneshot
ExecStart=/usr/bin/rauc status mark-good
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

The demo marks the slot good unconditionally. In a product, this service is where you decide what a healthy system is: run your own health checks first (for example, that the real-time application and the guest VM start correctly) and mark the slot good only when they pass.

### Make the root filesystem read-only

A/B updates replace the whole root filesystem, so anything written into a slot at runtime is lost with the next update, and a slot that changes at runtime no longer matches the image that was tested. The solution therefore mounts the root filesystem read-only and redirects writes to the data partition:

- The kernel mounts the root filesystem with `ro`, and `/etc/fstab` has no entry for `/`, because GRUB decides which slot is the root.
- `/tmp` and `/var/tmp` are `tmpfs` mounts.
- Directories that must stay writable and persistent (`/etc`, `/var`, `/home`, and `/root` in the demo) are OverlayFS mounts: the lower layer is the directory in the read-only slot, and the upper layer is a directory on the data partition.

```text
LABEL=data  /data  ext4     defaults,noatime,errors=remount-ro  0 2
tmpfs       /tmp   tmpfs    defaults,nosuid,nodev,mode=1777     0 0
overlay     /etc   overlay  defaults,lowerdir=/etc,upperdir=/data/overlay/etc-upper,workdir=/data/overlay/etc-work,index=off,metacopy=off,x-systemd.requires=/data  0 0
```

Keep the following in mind:

- A file in an upper layer hides the file with the same path in the slot. If a file was modified on the device, for example a libvirt domain definition under `/etc/libvirt/qemu`, the version on the data partition stays in effect after an update. Decide which configuration is owned by the image and which by the device.
- `/etc/fstab` is read before the overlay is mounted. Editing it on a running system only changes the upper layer and has no effect on early boot. To change it during development, boot the slot read-write and edit the file on the underlying partition.

When slot A is complete, initialize slot B as a copy of it with its own filesystem UUID, and label both slots so that `grub.cfg` can find them.

## Build the Update Bundle

A RAUC bundle for this solution contains four items:

| Item | Description |
| --- | --- |
| Manifest | Declares the `compatible` string, the bundle version, the bundle format, the images, and the hooks. |
| Host rootfs image | A filesystem image of the golden host system, installed to the inactive rootfs slot. |
| Guest `qcow2` increment | The guest update, see [Update the Guest OS Image](#update-the-guest-os-image). |
| Hook script | Slot-specific actions that RAUC runs during installation. |

```ini
[update]
compatible=<your-product-compatible-string>
version=<bundle version>

[bundle]
format=verity

[hooks]
filename=hook.sh

[image.rootfs]
filename=rootfs.ext4
hooks=post-install

[image.vm_img]
filename=<guest increment>.qcow2
hooks=install
```

**Host rootfs image.** Create the image from the underlying partition of a golden system, not from its running view, so that device-specific data in the overlay upper layers does not leak into the image. Exclude virtual filesystems, temporary directories, the data partition, and the EFI partition. Put a version stamp inside the image that the OTA client can compare with the version on the server; the demo uses `/etc/ota_version` and an extra field in `/etc/os-release`.

**Hook script.** The script receives the hook name as its first argument and the slot and image properties as `RAUC_*` environment variables:

```sh
case "$1" in
    slot-post-install)
        # rootfs slot: restore the filesystem label that grub.cfg searches for
        ;;
    slot-install)
        # vm_img slot: deploy the guest increment to the data partition
        ;;
esac
```

The rootfs image replaces the filesystem in the slot, including its label, so the `slot-post-install` hook sets the label again according to `RAUC_SLOT_BOOTNAME`.

**Signing.** Create the bundle with `rauc bundle`, signing it with a key whose certificate chains to the keyring on the device. The `verity` format lets RAUC install the bundle while streaming it, without first downloading it to local storage.

:::tip
RAUC can also use casync to transfer only the chunks of an image that differ from what is on the device, which can reduce the download size and time under some conditions. To switch to casync, the demo loads the `nbd` kernel module on the host, adds a `[casync]` section to `system.conf` that points to the chunk store on the server, and converts the bundle with `rauc convert`. The guest image is excluded from the conversion.
:::

## Update the Guest OS Image

A guest image is too large to replace with every update. The `qcow2` format supports backing chains, where an image stores only the blocks that differ from a backing image:

- The initial guest image is deployed once as the base image and is never modified afterwards.
- A guest update is a `qcow2` increment that uses the base image as its backing file. To produce it, create the increment on a build system, boot the VM from it, apply the guest changes, and shut the VM down.
- On the robot, the VM boots from the increment instead of the base image. Change the disk path in the QEMU command or libvirt XML accordingly.

To deliver the increment through RAUC, define an additional slot class in `system.conf`. RAUC needs a device for every slot, so the slot points to a placeholder file on the data partition, and the bundle's `slot-install` hook does the actual work:

```ini
[slot.vm_img.0]
device=/data/rauc/vm_img.slot
type=raw
```

The `slot-install` hook for this slot class should:

1. Copy the image (`RAUC_IMAGE_NAME`) to a temporary file in the guest image directory on the data partition.
2. Verify the copy against the SHA-256 digest from the manifest (`RAUC_IMAGE_DIGEST`), and abort the installation on a mismatch.
3. Set the ownership and permissions that QEMU or libvirt requires.
4. Rename the temporary file to its final name, so that an interrupted installation never leaves a partial image in place.

Design the following for your product:

- **Guest data.** All writes of the running guest go to the increment, and replacing the increment discards them. Keep guest data that must survive an update outside the system disk, for example on a second virtual disk.
- **Base image integrity.** An increment is only valid for the exact base image it was created from. Never write to the base image after deployment.
- **Host and guest consistency.** Guest images are on the data partition and do not take part in the A/B switch. If the host falls back to the previous slot, the guest increment stays updated. Keep host and guest versions compatible across one update step, or extend the hook and the VM launch logic to keep the previous increment and select it together with the host slot.

## Develop the OTA Client and Server

RAUC installs and verifies bundles, but it does not decide when to update. The RAUC version in Ubuntu 24.04 (1.11.3) has no built-in polling, so the solution needs a client service on the host. The reference implementation in [ota-demo-service](https://github.com/intel-sandbox/frameworks.industrial.motion-control.robotics.ota-demo-service) provides `ota_daemon`, which polls the server and drives RAUC, and `ota_monitor`, which shows the update progress and slot status. Use it as a starting point for your own client, which needs to:

- Poll the server for version metadata and compare it with the installed version and the `compatible` string.
- Trigger the installation through RAUC's D-Bus interface (`de.pengutronix.rauc.Installer`) with the bundle URL, and track progress and the result.
- Report the update status back to the server.
- Decide when to reboot into the new slot. A robot should only reboot when it is in a safe state.

Run the client only after the A/B layout, the read-only root filesystem, and the data partition are in place.

On the server side, any HTTP server that supports Range requests can host the bundles; RAUC streaming depends on them. The demo uses Nginx to serve the bundle files and a small metadata API. The API is yours to define. The demo's version metadata looks like this:

```json
{
  "update_available": true,
  "version": "1.0.1",
  "compatible": "<your-product-compatible-string>",
  "bundle_url": "/full-1.0.1.raucb",
  "sha256": "",
  "size": 22436853108,
  "release_notes": "host update"
}
```

## Validate the Solution

Test at least the following before you rely on the update path:

1. **Successful update.** Publish a bundle with a higher version. The client installs it, `rauc status` shows the other slot as the next boot target, and after a reboot the host runs from the new slot with the new version and the slot is marked good.
2. **Guest update.** After the same update, the guest boots from the new increment and reports the new version.
3. **Fallback.** Install a bundle that fails to boot or fails your health checks. The host returns to the previous slot without manual intervention.
4. **Persistence.** Device-specific configuration and data on the data partition are unchanged after the update and after a fallback.
5. **Rejection.** Bundles with a wrong `compatible` string, an invalid signature, or a corrupted guest image are not installed.

## Production Considerations

The reference demo leaves the following topics open. Address them when you develop a product:

- **Bootloader updates.** The EFI partition is not part of the update. Changes to GRUB or `grub.cfg` need a separate mechanism.
- **Power loss.** GRUB and RAUC write the GRUB environment file during boot and during an update. A power loss while this file is written can corrupt it.
- **Chain of trust.** The demo verifies bundle signatures but does not integrate a secure boot chain. Consider UEFI Secure Boot, integrity protection of the root filesystem, and protection of the signing key.
- **Health checks.** Replace the unconditional good-marking with checks that reflect your product, see [Confirm successful boots](#confirm-successful-boots).
- **Guest fallback.** Define how the guest image version follows a host fallback, see [Update the Guest OS Image](#update-the-guest-os-image).
