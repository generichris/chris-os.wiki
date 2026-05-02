# Graphics

ChrisOS uses VESA to show things on the screen. It doesn't use a complicated graphics card driver.

- **VESA Setup:** `vesa.c` talks to the BIOS to set up a graphics mode before we switch to 32-bit mode. It gets a block of memory where we can draw pixels.
- **Drawing:** `draw.c` has simple functions to put pixels on the screen. It can draw lines, rectangles, and clear the screen.
- **Text:** We can't just print text normally in graphics mode. So `font.c` has a map of what each letter looks like, and it draws them pixel by pixel.

It's pretty basic, but it gets the job done and looks good for what it is
