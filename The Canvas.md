The core of Gaia is of course the canvas itself.
Well, to be precise, it's _two_ canvases: there's the on-screen canvas that the user sees (which we'll refer to as the **viewport**), but the real work is done on another, larger offscreen canvas (which we'll refer to as the **buffer**).

All draws and updates are written to the buffer; the viewport serves only as a means of viewing a specific portion of that buffer:

![Viewport and buffer](images/buffer-canvas.png)

As you can see in the diagram above, the buffer stays at a constant size and position at all times.
The viewport, on the other hand, has a width and height greater than or equal to those of the buffer, along with an offset relative to the top-left corner of the buffer.
