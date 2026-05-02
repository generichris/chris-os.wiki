# Input

Here's how you talk to the OS. It supports standard PS/2 mice and keyboards.

- **Keyboard:** `keyboard.c` listens for key presses. When you press a key, the hardware sends an interrupt. The OS reads the scancode and figures out what letter or number it is.
- **Mouse:** `mouse.c` handles the mouse. The PS/2 mouse sends data in small packets. The OS reads these packets to see how far you moved the mouse and if you clicked a button.

But here's the problem: older PS/2 hardware can be tricky. Sometimes QEMU emulates it slightly differently than a real computer. But the code handles the basics so you can move a pointer and type.
