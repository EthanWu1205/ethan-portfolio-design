# Ethan portfolio design

I built my portfolio as one scroll story. Each part hands off to the
next one. Things move, split, zoom in, and turn into the next thing
instead of sitting in separate sections.

By [Ethan Wu](https://github.com/EthanWu1205). I study physics at
UC Berkeley and I am in SCET. I build and sell. I am open to business
development and partnerships work.

## What is in this repo

| File | What it is | Code provided? |
| --- | --- | --- |
| `README.md` | This page. It explains the three effects and the rules I used. | Documentation |
| `demos/01-berkeley-split-hero.html` | The BERKELEY word torn in two. The solid half goes up on scroll, the outline half goes down, and a plane passes behind the letters. | Yes. One HTML file, open it in a browser. |
| `demos/02-route-line-trace.html` | A line draws itself on scroll from Taiwan to Arizona to Berkeley. The plane rides the line. | Yes. One HTML file. |
| `demos/03-open-book-zoom.html` | A notebook opens on scroll and the camera zooms into the page. The page is the selected work list. | Yes. One HTML file. |
| `docs/berkeley-two-part-hero-design-notes.md` | My design notes for the whole portfolio. Exact geometry, timing, and rules. | Design notes. No runnable code. |
| `LICENSE` | MIT license. | No. |

One honest note on scope. The three demos are small. Each one shows a
single mechanic in one file so you can see how it works. They are not
the finished portfolio. The design notes in `docs/` are where the full
version is written down, with the photo sky, the real plane, the torn
edge, and the chained scenes.

## The three effects

### 1. Two-part split hero

One big word, BERKELEY, torn in two by a diagonal edge. The solid
letters sit in the bright sky on top. The outline letters sit in the
deep sky below. Both copies use the same font, size, and position, so
they read as one word split cleanly.

On scroll the halves move apart. Solid goes up, outline goes down. A
plane flies behind the letters. Scroll back up and it seals again
along the same path.

Rules I kept:
- Both copies share the exact same geometry. Any difference shows up
  as a glitch.
- The word fills about 92% of the frame width.
- Scroll drives it 1:1. No timed animation playing on its own.
- Things pass behind the solid letters. That layer order is what
  makes it feel deep.

Demo: [`demos/01-berkeley-split-hero.html`](demos/01-berkeley-split-hero.html)
Full notes: [`docs/berkeley-two-part-hero-design-notes.md`](docs/berkeley-two-part-hero-design-notes.md)

### 2. Route line trace

The sky turns into a route. Taiwan to Arizona to Berkeley. The line
draws itself as you scroll. I used SVG stroke-dashoffset tied to
scroll progress. The plane flies the route and the line lands on the
next scene.

Rules I kept:
- The line has to draw. Fading it in does not count.
- Each stop is a scene. I did not use cards for this.
- The line is thick. A thin line looks unfinished.

Demo: [`demos/02-route-line-trace.html`](demos/02-route-line-trace.html)

### 3. Open book

A notebook opens as you scroll. The camera zooms into the spread.
That spread is the selected work index, so the book becomes the page
you read.

Rules I kept:
- A book has to look like a book. Spine, page edges, cover, page
  curve. A rectangle does not read as a book.
- The zoom ends with every row visible. Nothing gets clipped.
- I checked it at short and wide window sizes. A standard screenshot
  can hide problems.

Demo: [`demos/03-open-book-zoom.html`](demos/03-open-book-zoom.html)

## Rules I used through the whole thing

One signature effect per scene. I would rather do one thing well
than stack effects.

Each stage leads into the next one. No dead gaps where nothing moves.

Objects come in at a big diagonal angle and settle clean. The angle
alternates so it does not feel flat.

When a scene splits, the pieces move outward and show what is inside.
A photo getting bigger is not the same effect.

Hover previews follow the cursor only when a project is closed. When
a project opens, the preview goes away. The preview image always
belongs to that project.

Objects look real or they do not go in. A cartoon plane or a drawn book
drops the whole page.

Five seconds on the first screen should be enough to know my name,
what I do, and where to click.

Case studies say the role, the constraint, the decision, and the
status. I do not invent numbers.

Reduced motion gets a still scene with no pin.

I check the page at the size people actually see it. Desktop, narrow,
short, and my own window.

## Stack

The demos here are plain HTML, CSS, and JavaScript. No build step.
Open any file in `demos/` in a browser and scroll.

The live portfolio uses the same ideas: scroll-scrubbed transforms,
clip-path masks for the torn split, SVG line tracing, and animation
that only changes transform and opacity.

## License

MIT. Learn from the design ideas if they help. Please do not copy my
name, photos, or case studies as your own.
