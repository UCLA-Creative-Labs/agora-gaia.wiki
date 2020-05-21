Gaia is written in TypeScript, built using only vanilla React and a dash of CSS to make it all pretty.
The core of Gaia is of course the canvas itself, which is a plain old HTML5 Canvas.
No additional libraries, no extra toolsets---we needed the kind of flexibility that only comes with rolling our own stuff.

## Drawing on the canvas

So how can a user actually draw on this thing?
Thankfully, the [HTML5 Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) makes this pretty simple.
As soon as the left mouse button is pressed, a boolean flag is flipped and the canvas starts tracking the user's mouse movements.
On each fire of the `mousemove` event, two coordinates---the mouse's original position and its new position---are fed to a function which draws a single line between them.
You can find the source code for this under the `drawLine` function in `src/utils/PaintUtils.ts`.

Adding things like changing the thickness or the color of a stroke is as simple as changing the `lineWidth` and `strokeStyle` properties, respectively, of [`CanvasRenderingContext2D`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)

And boom.
You can draw on your canvas, easy as pie.
But if you stop there, you end up with a stroke that looks like this:

![Jittery curve](images/smooth0thin2.png)

Now this one's not _bad_ by any means, but it's got that telltale jitter of a mouse-drawn stroke, and we'd rather avoid that.
Not convinced that that's a problem?
Take a look at what happens when you bump up the thickness of a line:

![Broken thick curve](images/smooth0fat.png)

We need to do better.
Which we do.
Enter [quadratic Bézier curves](https://www.wikiwand.com/en/B%C3%A9zier_curve#/Quadratic_B%C3%A9zier_curves).

If you don't feel like going through the linked section of a Wikipedia article, just know that a quadratic Bézier curve has a starting point, an endpoint, and a control point which defines the curvature of the corresponding curve.

## Seeing things

Remember how we said the core of Gaia is "the canvas itself"?
Well, to be precise, it's _two_ canvases (canvi? canvapodes?): there's the on-screen canvas that the user sees (which we'll refer to as the **viewport**), but the real work is done on another, larger offscreen canvas (which we'll refer to as the **buffer**).

![Viewport and buffer](images/gaia-canvas.png)

As you can see in the diagram above, the buffer stays at a constant size and position at all times.
The viewport, on the other hand, has a width and height less than or equal to those of the buffer, along with an offset relative to the top-left corner of the buffer.
Each update, like a new stroke, is drawn to the buffer, and then the buffer as a whole is drawn to the viewport.

In this way, we decouple drawing updates from "physical" changes to the onscreen canvas itself, including resizing the window or trying to pan across the canvas.
If we had a single canvas, then every such change would require the canvas to redraw every stroke (which, as explained in **Drawing on the canvas** below, would slow down fast as the number of strokes on screen increases).
Instead, the buffer need only draw once for each update, and the viewport can run around to its heart's content.

