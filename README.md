# DriveShift
Clone a running Windows install to another drive, or into a single partition, and make it bootable. UEFI/GPT, C# and WPF.
----------------------------------------------------------------------------------------------
Move Windows to another drive without reinstalling. DriveShift clones your running
Windows installation, including its EFI and recovery partitions, and sets up the copy
to boot on its own.

> ⚠️ **Early version.** DriveShift permanently erases the drive or partition you choose.
> Back up first, and keep your old drive until the new one has booted.

## Features

- **Clones while Windows is running**, using volume snapshots (VSS)
- **Choose where it goes:** a whole drive, one existing partition, or unallocated space
- **Keeps your other partitions** when you clone into just one
- **Extends C:** to fill the new space
- **Repairs the boot setup:** boot entries, drive letters and recovery settings point to the new drive
- **Checks first:** shows what fits, what gets erased and what is kept
- **Verifies the copy** by reading it back and comparing

## Requirements

- 64-bit Windows 10 or 11 on a UEFI/GPT PC
- Administrator rights
- A destination at least as big as your full C: partition, plus the EFI and recovery partitions

## Limitations

- No legacy BIOS/MBR support for the Windows drive
- Partitions can grow but not shrink
- BitLocker drives are cloned unencrypted; turn BitLocker back on afterwards
- The app is unsigned, so SmartScreen may show a warning

## Testing status

A whole-drive clone has booted in a Windows 11 VirtualBox VM with Secure Boot on.
Replacing a single partition passes automated virtual-disk tests but has not been
boot-tested. Not yet tested on physical hardware.
