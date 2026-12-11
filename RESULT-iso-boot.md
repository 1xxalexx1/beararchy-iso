# ISO stick does not boot on the ASUS-style desktop: investigation

Branch: `iso-boot-detective` (worktree `/home/alex/.claude/worktrees/iso-boot`). Nothing pushed or merged.
Nothing here was proved on the real desktop. Everything below about that machine is inference.

## What the built ISO actually contains

Inspected `release/omarchy-2026.12.09-x86_64-fast-local.iso` read-only (python3, `xorriso` and `mtools` in `beararchy-vm`).

- Protective MBR: entry 0 is type 0xEE from LBA 1; entry 1 is an empty (type 0) entry flagged active at LBA 0, length 1 (xorriso's `--mbr-force-bootable` with isohdpfx). Entries 2 and 3 are empty.
- GPT: header and entry-array CRCs both valid, backup header present at the last LBA, 248 entry slots. Part 1 = ISO9660 (basic data GUID) from LBA 64. Part 2 = ESP GUID `C12A7328-...`, LBA 12664456, 4 KiB aligned, 46104 sectors.
- ESP (the 23 MB `ARCHISO_EFI` partition): made by `mkfs.fat`, **FAT16**, 2 KiB clusters, 11.7k clusters. Holds only `EFI/BOOT/BOOTx64.EFI` (8,155,136 bytes, GRUB 2.16 standalone, PE32+ machine 0x8664, subsystem 10, NX_COMPAT set, 8 MB `mods` section) and `BOOTIA32.EFI`. The 8.3 names are correct (`BOOTX64 EFI`), so case is not the problem.
- El Torito: BIOS isolinux plus an EFI entry pointing at the same appended partition.
- The embedded GRUB config only searches for the ISO and loads `boot/grub/grub.cfg`; the real menu has `timeout=0`, hidden.

## Ranked hypotheses

1. **FAT16 ESP on a medium the firmware treats as a fixed disk (most likely, not proved).**
   Evidence: `builder/archiso-valid-gpt.patch` and `iso-partition-table.sh` already record that this firmware family treats such sticks as "fixed". `mkarchiso` sizes the FAT image as payload + 8 MiB and only uses FAT32 at 36 MiB or more (`_make_efibootimg`). With GRUB only (14.7 MB of loaders) the image comes out at 23 MiB, so FAT16. Stock archiso's default systemd-boot ESP carries kernel and initramfs, is always far above 36 MiB, and is therefore always FAT32. So this ISO is in an unusual region. The UEFI spec wants FAT32 for the ESP of a fixed disk and allows FAT12/16 on removable media; an AMI-style FAT driver that refuses the volume would make "UEFI: USB, Partition 2" appear in the menu (it is built from the GPT entry alone) and then fail on load, falling through to the next entry exactly as seen. A failed LoadImage is the only thing that fits "fell through" quickly: a started GRUB would show a prompt or boot Linux, not exit.
   Against: FAT16 ESPs boot on many machines, so this is a plausible cause, not a certain one.
2. **The GRUB PE image itself.** 8 MB, NX_COMPAT, GRUB 2.16. A firmware with strict image or memory-protection handling could reject it. Against: the host's own GRUB boots the kernel fine, and OVMF runs this image. Cannot be fixed from this repo (it is whatever Arch ships).
3. **Protective MBR oddities.** The extra active/empty entry violates the spec's "single 0xEE entry" wording, and a firmware that validates strictly could discard the GPT. Against: then no `Partition 2` entry would be listed at all, which it was. Low.
4. **The stick was written or read wrongly** (truncated tail, so the backup GPT and the ESP at the very end of a 6.5 GB image are damaged). The author should rule it out with the test below.
5. **El Torito only, firmware prefers CD semantics.** Against: the entry is a GPT partition entry, not a CD one.

Ruled out from the evidence: wrong ESP GUID, ESP not the first appended partition (it is the only one), partition misalignment, missing fallback file name or its case, invalid GPT/CRC, GRUB module list (the same image boots in OVMF).

## What was changed

Branch `iso-boot-detective`, one commit:

- `builder/archiso-fat32-esp.patch` (new): patches `_make_efibootimg` in mkarchiso so the ESP is always FAT32 and never under 36 MiB (the size archiso itself says is the FAT32 minimum at 512-byte sectors).
- `builder/build-iso.sh`: applies the patch to the x86_64 mkarchiso right after `archiso-valid-gpt.patch` (aarch64 untouched).
- This file.

Cost: about +13 MB on a 6.5 GB ISO.

## Verification, with real results

- The new patch applies with `--fuzz=0` to the submodule's `mkarchiso`, alone and after `archiso-valid-gpt.patch`; the result passes `bash -O extglob -n`.
- The full ISO build was **not** run (build-iso.sh was only `bash -n`-checked: ok). The VM proof used a derived image instead of a rebuild: a 36 MiB FAT32 ESP built with `mkfs.fat -C -n ARCHISO_EFI -F 32` (dosfstools 4.2, `fsck.fat -n` clean, 72562 clusters, same two EFI files copied in), swapped into a copy of the existing ISO with `xorriso -boot_image any replay -append_partition 2 ... ` (GPT and MBR rewritten consistently: ESP at LBA 12664508, backup header moved).
- Booted that image under OVMF (qemu, q35, KVM, fresh NVRAM) twice: as a USB mass-storage disk (the GPT / ESP path that fails on the desktop) and as a CD-ROM (El Torito path). Both reached the Beararchy live installer ("Press Return to Start Install") within 40 to 60 s. Screenshots were read; they were not kept.
- Caveat found while doing this: a 36 MiB image is 73728 sectors, over the 16-bit El Torito sector count, so xorriso writes load size 0 for the EFI entry. OVMF accepts that. Real firmware booting the stick as an optical disc might not; the USB (GPT) path does not use that field. Stock archiso has the same behaviour for any ESP of 32 MiB or more.
- Not done: boot of the baseline (FAT16) image in OVMF was not repeated; the spec states it boots there.

## Test for the author on the real desktop (cannot be done from here)

Write the **new** ISO to the stick, then on the desktop, without root where possible:

1. Before booting from it, check the stick: `lsblk -f` should show partition 2 as `vfat` labelled `ARCHISO_EFI`; `sudo fsck.fat -n /dev/sdX2` (read-only) should say FAT32 (the old image says FAT16); `sudo cmp` the first and last few MB of the stick against the ISO file (`cmp -n 100000000 iso /dev/sdX`; and the tail with `--ignore-initial`) to rule out a bad write (hypothesis 4).
2. Reboot, F8 one-time boot menu, choose `UEFI: USB, Partition 2`. Pass = GRUB hands over and the Beararchy screen appears. Fail = it falls through to Limine again.
3. Decisive A/B if it still fails, to separate hypothesis 1 from 2: from the host's GRUB prompt run `ls (hdN,gpt2)/EFI/BOOT/` (does GRUB read the ESP: yes means the data is fine) then `chainloader (hdN,gpt2)/EFI/BOOT/BOOTx64.EFI` and `boot`. If the chainloaded image shows the menu, the image is fine and the firmware's own FAT/loader path is rejecting the partition; if it dies, suspect the GRUB image (hypothesis 2). Also try the same ISO on the same stick with CSM and Secure Boot unchanged but with the other port (USB 2 vs 3).

## Open questions

- If FAT32 does not fix it, the next move is a small systemd-boot or rEFInd fallback image as `EFI/BOOT/BOOTX64.EFI` that chainloads GRUB, to test hypothesis 2; not built here (it needs ESP space and a second full build).
- The desktop's firmware vendor and version are unknown; hypothesis 1 rests on the ASUS-style description only.
