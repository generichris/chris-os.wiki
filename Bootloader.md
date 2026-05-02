# Bootloader

Here's how ChrisOS starts.

The bootloader is the first thing that runs when you turn on the computer. It's written in assembly language in the `boot.asm` file. 

Here's what it does:
- It tells the computer we are leaving the old 16-bit real mode.
- It switches the computer into 32-bit protected mode. This gives us access to more memory.
- It sets up a basic environment so C code can run.
- Finally, it hands control over to the main kernel.

So basically, it's just a bridge between the computer turning on and my C code actually running.
