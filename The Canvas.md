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
But if you stop there, you end up with strokes that looks like this:

![Jittery curve](images/smooth0thin2.png)

Now this one's not _bad_ by any means, but it's got that telltale jitter of a mouse-drawn stroke, and we'd rather avoid that.
Not convinced that that's a problem?
Take a look at what happens when you bump up the thickness of a stroke:

![Broken thick curve](images/smooth0fat.png)

We need to do better.
Which we do.
Enter [quadratic Bézier curves](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#Quadratic_B%C3%A9zier_curves).

(If you don't feel like going through the linked section of a Wikipedia article, just know that a quadratic Bézier curve has a starting point, an endpoint, and a control point which defines the curvature of the corresponding curve.)

Instead of just drawing lines from point to point, what if we drew curves instead? 
That way, we could smoothly link adjacent points, and if we skipped a couple points instead of going for singly-adjacent ones, we could smooth out those deadly mouse jitters.

The simplest kind of curve we can use is the quadratic Bézier curve, which has one fewer point than its cubic counterpart.
We can take two "adjacent" (term loosely used) points A = `(x1, y1)` and B = `(x2, y2)` and use their midpoint, defined as `((x1 + x2)/2 , (y1 + y2)/2)`, as the third.
But which one should be the control point?

One might assume that the midpoint be the control point and A and B be the start and end points.
Unfortunately, one would be mistaken, because that would lead to this:

![Blocky curve](images/smooth1thin2bad.png)

It's smoother, sure, but weirdly blocky, which is the _opposite_ of what we're trying to achieve.
The mistake made here is that for a quadratic Bézier curve, having the midpoint between the start and end points be the control point means you're essentially just drawing a straight line.
What we need is to somehow have one curve smoothly join into another curve.

The trick is simple: have the midpoint of A and B be the _endpoint_ of the curve (and the startpoint of the next), and let A be the control point.
This way, the curve might not pass through each point exactly, but each curve will feed into the next smoothly.
Sure enough, we end up with these:

![Smooth thin curve](images/smooth2thin.png) ![Smooth fat curve](images/smooth1fat.png)

Perfect.
The source code for this can be found in the `drawCurveFromCoordPath` function in `src/utils/PaintUtils.ts`.

Of course, it's hard to do this kind of approximation and conversion while the user is drawing a stroke, so instead we use the first method while the user's mouse button is down---the loss in visual fidelity is acceptable temporarily---and immediately smooth it over when they let go.

The only issue here is that while the user's mouse button is down, lines are still being drawn to the canvas.
We need a way to somehow get rid of these temporary strokes.

### A way to get rid of those temporary strokes

Technically two ways.

The first way is simple and fast, at the cost of causing some visual artifacting and general ugliness:
just trace over the path of the previous stroke, erasing instead of drawing.
This has the side effect of erasing anything that the stroke may have been overlapping, which is naturally exacerbated by a larger stroke width, and so should only be used if things are going especially slowly.

The second way is [TODO: will change soon].

## Seeing things

Remember how we said the core of Gaia is "the canvas itself"?
Well, to be precise, it's _two_ canvases (canvi? canvapodes?): there's the on-screen canvas that the user sees (which we'll refer to as the **viewport**), but the real work is done on another, larger offscreen canvas (which we'll refer to as the **buffer**).

![Viewport and buffer](images/gaia-canvas.png)

As you can see in the diagram above, the buffer stays at a constant size and position at all times.
The viewport, on the other hand, has a width and height less than or equal to those of the buffer, along with an offset relative to the top-left corner of the buffer.
Each update, like a new stroke, is drawn to the buffer, and then the buffer as a whole is drawn to the viewport.

In this way, we decouple drawing updates from "physical" changes to the onscreen canvas itself, including resizing the window or trying to pan across the canvas.
If we had a single canvas, then every such change would require the canvas to redraw every stroke (which, as explained in **Drawing on the canvas** above, would slow down fast as the number of strokes on screen increases).
Instead, the buffer need only draw once for each update, and the viewport can run around to its heart's content.

