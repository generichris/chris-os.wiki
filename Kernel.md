# Kernel

The kernel is the main engine of ChrisOS. You can find the main loop in `kernel.c`.

Here's how it works. When the bootloader finishes, it calls the kernel. The kernel then starts setting up all the other pieces.

It does a few main things:
- **Memory Management:** It uses `mm.c` to keep track of what memory is free and what is being used.
- **Interrupts:** It uses `idt.c`, `isr.c`, and `irq.c` to handle hardware signals. This is how the computer knows when you move the mouse or press a key.
- **Hardware setup:** It turns on the screen, starts the mouse, and looks for hard drives.

Once everything is set up, it just waits for you to do something.
