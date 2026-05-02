# ChrisOS Wiki

Here's ChrisOS. 

It's a custom 32-bit operating system built from scratch. It's not meant to replace Windows or Linux, but it shows how things work 

Here's what it can do:

- **[Graphics](Graphics.md):** It uses VESA to draw things on the screen. There's a graphical terminal and basic drawing tools.
- **[Input](Input.md):** You can use a PS/2 mouse and keyboard.
- **[Storage](Storage.md):** It reads and writes to ATA hard drives and uses the FAT32 file system.
- **[Booting](Bootloader.md):** It has its own custom bootloader written in assembly.
- **[Kernel](Kernel.md):** The core that ties everything together.
- **[User Interface](UI.md):** The shell and terminal you interact with.

## How to build it

You need a cross-compiler first. There's a script called `i686-elf-gcc_install.sh` that sets this up for you. 

Once you have that, just run `make all`. It cleans and compiles everything and puts the output in the `build` folder. 

## Files and what they do

Here's a quick look at the main files:

- `boot.asm`: The bootloader. This runs right when the computer turns on.
- `kernel.c`: The main entry point. 
- `mouse.c` and `keyboard.c`: Handle your clicks and typing.
- `vesa.c` and `draw.c`: Handle putting pixels on the screen.
- `ata.c` and `fat32.c`: Let the OS read and write files.

This might work for you if you're trying to learn about OS development. The code is pretty straightforward. You can look at `kernel.c` to see how everything starts up.
