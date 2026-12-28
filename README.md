# DriveShift

Move Windows to another drive, clone drives, and get files back from drives that won't open.

![DriveShift main menu](<img width="900" height="720" alt="screenshot" src="https://github.com/user-attachments/assets/ce03f539-ef56-44a9-b79b-258c1dec3456" />
)

> **Early version.** MigrateShift and CloneShift erase the drive or space you copy to. Back up anything important first, on both drives.

## Download

Get the latest zip from the **Releases** page, extract all of it, and double-click **Start DriveShift**.
It needs 64-bit Windows and administrator rights. Nothing has to be installed.

The app isn't signed, so SmartScreen may appear. Choose **More info**, then **Run anyway**.

## Tools

| Tool | What it does |
|---|---|
| **MigrateShift** | Moves Windows, with your apps and files, to another drive while you keep using the PC |
| **AfterShift** | Checks that the new drive starts by itself before you erase the old one, and can fix the boot order |
| **CloneShift** | Copies a whole drive onto another, with all its partitions |
| **RecoveryShift** | Finds deleted files, or searches a formatted drive |
| **PartitionShift** | Finds lost partitions on a drive that shows as unallocated |
| **CarveShift** | Reads every sector and recognises files by their content, with 97 known file types you can add to |
| **RawShift** | Examines a drive that Windows won't open, and says what is wrong |
| **ByteShift** | Copies a whole drive into one image file, even if it has bad spots |

The recovery tools only read the drive you're recovering from. They can open NTFS, FAT, exFAT, ext2/3/4, APFS and HFS+, and BitLocker drives if you have the recovery key or password.

## Moving Windows

MigrateShift needs Windows 10 or 11 on a UEFI/GPT PC.

1. Save your BitLocker recovery key if encryption is on. The copy starts out unencrypted.
2. Open **MigrateShift**, choose the new drive, and check the review page carefully.
3. Restart, open the boot menu (often F8, F11 or F12) and choose the new drive.
4. Open **AfterShift** there, and follow it until it says "This drive starts by itself".
5. Shut down, unplug the old drive, and start the PC once without it.
6. Only then erase the old drive.

If the PC doesn't start, `READ ME FIRST.txt` in the download explains how to repair the boot files.

## Limits

- PCs that start in legacy BIOS mode can't be migrated.
- SSDs often wipe deleted files within minutes. Those can't be recovered.
- A drive that clicks, or that Windows doesn't detect at all, needs a data recovery company.
- FileVault, LVM, Btrfs and XFS volumes can't be opened.

## Disclaimer

DriveShift comes without any warranty. You use it at your own risk, and the author isn't responsible for lost data.

DriveShift is free to download and use. Its source code isn't public.

