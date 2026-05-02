# Storage

ChrisOS can read and write files. It doesn't need to load everything into memory at boot.

Here's the setup:
- **ATA Hard Drives:** `ata.c` handles talking to standard hard drives. It sends commands to the hard drive controller to read and write raw blocks of data.
- **FAT32:** Reading raw blocks isn't very useful on its own. So `fat32.c` understands the FAT32 file system. This means it knows how to find files, read directories, and create new files.

This might work for you if you need to save data. It's a standard format, so you can make a disk image, format it as FAT32, put files on it from Linux, and ChrisOS will be able to read them.
