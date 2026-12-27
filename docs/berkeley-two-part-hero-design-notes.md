# BERKELEY two-part torn hero, design notes

These are my design notes for my portfolio. I wrote down the exact
geometry, timing, and rules so the page keeps the same finish every
time I change it. The numbers here came from checking the page at my
own window size and fixing what looked off.

## The idea

One page. The signature effect is a word split in two by a torn edge.
BERKELEY exists twice as live type, clipped by one shared hand-torn
diagonal across two grades of the same sky photo. Scrolling pulls the
two halves apart while a plane flies behind the letters.

Below the hero the same split idea carries the whole page. Pinned
scenes hand off to each other. Sky turns into a flight route, the
route lands on me, the photo zooms into About. A notebook opens and
the camera zooms into its page, and that page is the selected work
list. A canyon photo splits into shards and the gallery sits behind
it.

This is a movement piece. Moving through it should feel like one
camera travelling through scenes. Stacked sections and cards would
kill it, however clean the code is.

## 1. Quality bar I set for myself

- Hero imagery at photographic, detailed, fancy, high-resolution fidelity.
  I want photographic detail at high resolution. Flat SVG or CSS
  shapes standing in for real things do not reach the level.
- Objects must read as the real, fully detailed thing: a real airliner
  cutout (windows, doors, livery, turbofan readable), a real notebook
  (spine, elastic band, ruled pages, gutter shadow, page edges), real
  photos. A cartoon plane, a CSS cloud, a square standing in for a
  book, or a basic flat button fails the level even if the code is
  correct.
- I use my own real photos where I can. Grain /
  halftone / print texture pass last so photos read printed into the
  surface, not pasted on.
- Bold confident line weights, never thin. Real hierarchy and asymmetry.
  No equal-card grids. Ranked things get ranked sizes.
- Cut the generic stuff first: sparkle badges, invented stats (120+ projects,
  4.9 stars), generic hero furniture, gradient blobs, emoji icons.
- Five-second guardrail: a visitor can say what the page offers in five
  seconds. Beauty never trades against usefulness.
- One element built to reference level beats several mediocre ones.
  Fewer effects, done deeper. Never present a token-saved approximation
  as finished. My own screenshot at my actual window size is the
  deciding evidence, not how it looks in a standard preview.

## 2. Deliverable shape

- One self-contained HTML file + an assets folder. No server, no
  database, no animation library required. Vanilla JS,
  requestAnimationFrame, writing transform / opacity / clip-path /
  stroke-dashoffset only.
- Fonts: Anton (400 only) for all display; Archivo 400-700 for body/UI;
  ui-monospace / SF Mono for meta labels. Self-host woff2 if possible.
- Palette (sampled from sky + Berkeley gold; refit if the sky changes,
  keep one loud accent only):
  cobalt #0057c8, azure #0a7be0, deep #04275e, ink #071a33,
  paper #f4f7fb, paper2 #e9eff7, gold #fdb515 (the single accent:
  route line, dots, offset frames, hover, selection).
  Dark mode: paper #05182f, ink #eef5ff, gold focus. Hero is always
  white-on-sky regardless of scheme.
- Glass: nav pill + identity bar rgba(4,30,70,.78), backdrop blur(24px)
  saturate(1.8), 1px white-35% border, inset top highlight, squircle
  corners (corner-shape: squircle with 999px / large radius fallback).
- Buttons: press scale .97 in .08s. Ease cubic-bezier(.22,1,.36,1);
  spring cubic-bezier(.34,1.4,.64,1) for small pops/previews.

## 3. Assets you must obtain or make (photographic, high-res)

1. sky.jpg, one dramatic sky photo used for BOTH hero halves and the
   closing. Two grades of one photo is the trick; do not use two skies.
2. cloud.jpg, a warm cumulus with soft edges, masked radially.
3. plane.webp, photorealistic commercial airliner cutout, transparent
   background, detailed enough that windows/doors/engines read at
   420px wide. Never an icon, emoji, or flat illustration.
4. Owner portrait (real photo, 4/5 crop, enhanced faithfully if small:
   detail recovery only, no identity/pose/color change).
5. Project images (real screenshots/photos preferred; if none exist,
   labelled diagrams, never fake screenshots).
6. Gallery photos, my own, one wide landscape for the shard reveal.

If you cannot get an asset, generate it at crystal-level fidelity and
say so. Do not silently substitute a CSS shape.

## 4. THE HERO, exact construction

### 4.1 Pinned track
- .hero-track height 160svh (152svh mobile). .hero sticky top:0,
  height 100svh, overflow hidden.
- Progress p = scrollY / (trackH - heroH), clamped 0..1.
- One smoothing layer only: p eases toward scroll target with
  k = 1 - exp(-dt/105ms). Every other scene reads scroll directly.
- Scrolling up reverses every value 1:1. Nothing in the scrub is
  time-based except entrance and idle drift. Interruptible always:
  reverse mid-gesture and everything retraces from current position.

### 4.2 Layer sandwich (back to front, exact z-order)
1. Deep lower sky (sky.jpg, object-position 50% 82%,
   filter brightness(.66) saturate(1.34) contrast(1.07), radial glows:
   pale blue bottom-left, deep navy bottom-right) = cobalt night half.
2. BERKELEY outline copy (transparent fill, white stroke).
3. Warm cumulus subject (cloud.jpg, radial-gradient mask, clipped
   BELOW the tear, so it can never cross into the bright half).
4. Bright upper sky + upper-life layer (sky.jpg object-position
   50% 12%, brightness(1.16) saturate(1.18), conic sun-ray fan from
   top-left, golden radial glow left edge, white top wash; contains
   sun, far/near clouds, birds, plane; clipped ABOVE the tear).
5. BERKELEY solid copy (white fill, white stroke).
6. Torn-edge SVG stroke (the bright rim).
7. Eyebrow box: "ETHAN WU · UC BERKELEY" (refit name/school).
8. Bottom plate + identity bar + Replay button (reserved grid rows,
   never overlapping the word).
9. Fixed nav pill, liquid glass, z50, above all.

Because the plane lives at layer 4 and solid type at layer 5, the plane
passes BEHIND the letters. That sandwich is the depth. Do not flatten it.

### 4.3 The torn edge (one polygon generates everything)
- A 25-point hand-torn polygon, steep diagonal rising left to right.
  Desktop y from 61.50% at x=0 to 37.50% at x=100%, in ~4.17% x-steps
  with alternating wave offsets, e.g. 61.50, 60.60, 59.10, 58.40,
  57.20, 56.60, 55.10, 54.40, 53.00 … 37.50: a long fall then a small
  lip, repeating, so it reads torn paper, not a ruler. A straight
  diagonal fails.
- Portrait/mobile: separate shallow tear, 37.35% → 32.35%, ±0.3% wave,
  because the tall word would otherwise be cut too high.
- The identical point list generates four clip-paths:
  polygon(points, 100% 0, 0 0) for upper sky + upper-life;
  polygon(points, 100% 100%, 0 100%) for the cumulus;
  and for the two word copies, remap points from hero coordinates into
  the word's own bounding box:
  x% = (px*heroW - (wordLeft - heroLeft)) / wordW, same for y.
  Solid clipped above the tear, outline clipped below.
- Torn rim: full-frame SVG, viewBox 1000x1000,
  preserveAspectRatio="none", vector-effect="non-scaling-stroke",
  stroke the same polyline twice: soft white 9px at 20% opacity under
  crisp white 4.4px (3.6px mobile).

### 4.4 Word fit (the alignment trick, get this exactly right)
- Anton, letter-spacing .008em, line-height .86, uppercase. Each letter
  its own span>i for entrance stagger.
- JS measures at 100px, then sets font-size so the word is exactly 92%
  of frame width. No horizontal stretch, ever.
- Vertical scale only: cap-height target 39% of hero height desktop
  (30% mobile). Anton cap = .859em.
  scaleY = clamp(1, capTarget / (.859 * fontSize), 1.25 desktop /
  2.3 mobile). Top = max(178px, 23.5%H) desktop,
  max(140px, 17.5%H) mobile.
- Overlap-proofing: capTarget is also capped by measured hero-bottom
  height + 52px reserve, so on short windows the word gets shorter
  instead of sliding under the identity bar.
- CRITICAL: both copies share font, size, tracking, position, transform
  AND -webkit-text-stroke width (.02em; .024em mobile). Solid = white
  fill + white stroke. Outline = transparent fill + same white stroke.
  Identical stroke = identical outer glyph edge, so halves meet
  pixel-for-pixel at the tear. Unequal strokes were the original bug,
  worst on L/E/Y. Clips ride with each layer, so separation opens a
  clean gap along the tear instead of fragmenting letters.
- Substituting a flat image of text, SVG text, or two separately fitted
  copies breaks the effect even if a screenshot looks similar.

### 4.5 Scroll separation (p: 0 → 1)
- Solid copy translateY -15.5% of hero height × p.
  Outline copy +12.5%H × p. Mobile travel × 0.65.
- Skies counter-move so the tear opens between two skies, not just two
  text halves: lower scales 1.06→1.11, sinks +1.6%; upper scales
  1.08→1.13, slides -1.1% / -1.9%.
- Eyebrow rises -34px, fades out by p=.32. Plate sinks +36px, identity
  +30px, both faded/inert by ~p=.3.
- Cumulus travels from (62vw, 82svh) by +8vw / +15svh, scale ×(1+.18p),
  rotate to +4.5deg.
- Settle: smoothstep(.7, 1, p) scales whole hero-inner to .978,
  border-radius to 28px squircle, deep drop shadow. The hero becomes a
  card releasing into the page.

### 4.6 Plane, birds, clouds, sun (inside hero)
- Plane width clamp(300px, 28vw, 420px); mobile min(64vw, 260px).
  Grade brightness(1.04), warm top rim drop-shadow
  rgba(255,205,120,.28), blue under-shadow.
- Path scrubbed by p: x 18vw→80vw (mobile 27→72); y starts 20.5%H,
  climbs late via -7.5%H×p² minus sin(pi p)×2.6%H arc, clearing the
  eyebrow while visible, crossing behind BERKELEY tops. Bank -5deg→-2deg,
  scale .96→1.03, ±4px idle bob.
- Two contrails anchored at engine exhausts (right:58%/top:83% and
  right:29%/top:78%): tapered clip-path polygons, blur 6-7px, white
  gradient fading backward, scaleX .28→1 and opacity up with p, droop
  rotate(-2.5deg). Diffuse plumes, never a hard line.
- Counter-motion: 5 SVG birds (stroke arcs, flap scaleY .52→1.06,
  1.05-1.4s alternate, staggered) drift right→left 77vw→52vw against
  the plane. Far cloud 84vw→78vw opacity .4, near cloud 4vw→16vw
  opacity .52 (~3x parallax), both cloud.jpg radial-masked. Sun
  top-left, conic rays rotate idle×1.1 + p×26deg, glow opacity .45→.95.
- Idle drift is small sinusoidal breathing layered UNDER scrub. It keeps
  the hero alive pre-scroll (clouds alone do not read as moving; the
  plane/birds/sun do) and never overrides scroll position.

### 4.7 Entrance (1.5s, replayable)
- Solid letters drop from translateY(-62%), staggered .04s/letter.
  Outline letters rise from +62%, lagging exactly one letter behind
  solid. easeOut cubic, .3 of timeline each.
- Eyebrow box border draws left→right via clip inset over first 32%;
  words rise 115%→0 scaling .74→1.
- Plate text rises 95% into its fixed white pill. Identity fades/rises
  last. Cumulus starts dark/small (brightness .52, scale .58,
  rotate -6deg) and grows into sunlight.
- Replay button scrolls to top and reruns. Nav / "See work" smooth-
  scroll THROUGH the scrub, never jump past it.

## 5. THE SPLIT STORYLINE (same grammar, chained scenes)

Grammar for every scene: pinned sticky stage inside a tall track;
progress q 0..1 from scroll; beats in explicit q-windows with
smoothstep t*t*(3-2t); readable plateaus between beats; end state of
one scene composes the next; exactly reversible; transforms+opacity
only (plus clip-path / dashoffset); will-change on moving layers;
scenes run only while on screen; prefers-reduced-motion collapses each
track to a static composed state. Chapter numbers in mono meta labels
(01 About, 02 Selected work, 03 How I work, 04 Photography, 05 Contact)
stitch the story. Editorial sections between scenes are normal flow
with small 18px scrub-rise reveals. No element stranded mid-transition,
no text layers colliding mid-scroll, no dead gaps at handoffs.

### 5.1 Route scene, sky becomes the journey (330svh)
- Sticky stage, deep sky background. SVG viewBox 1000x620. Cubic path
  M70,500 C250,470 320,330 510,345 C680,358 740,215 905,165 drawn in
  gold #fdb515 stroke 5, over a 2.5px white-28% ghost of the same path.
  stroke-dashoffset 100→0 over smoothstep(0, .42, q).
- Same plane flies the line piecewise (6vw,74svh)→(42,52)→(74,29),
  rotate -9→-4deg, scale .82→1.12, exits up/fades q .44-.58.
- Place names Anton clamp(42px,6.4vw,96px): TAIWAN bottom-left,
  ARIZONA center, BERKELEY top-right in gold; gold dot + halo rings +
  mono sublabel each; reveal in sequence (Arizona q .1-.28, Berkeley
  .26-.44, rise 44px). The places are my real route.
- Beat 2, enter = smoothstep(.4,.62,q): places layer pans -16vw/-7svh
  and fades, route fades, blurred copy of portrait fades in as
  background, huge outlined ETHAN WU (Anton clamp(92px,14.5vw,230px),
  transparent fill, 2.5px white-50% stroke) behind a 4/5 portrait card
  (gold 16px offset shadow, squircle 26px) arriving from +17vw/+9svh
  rotate 5deg→-1.2deg; copy "I BUILD AND SELL" (Anton
  clamp(52px,7vw,104px)) rises left. Layer sandwich again: type behind,
  subject in front, letters trailing behind subject.
- Beat 3, zoom = smoothstep(.78,1,q): portrait scales +95% toward
  center, gold frame/radius/caption dissolve to 0, name/copy exit,
  paper-colored fade rises. Photo fills frame, then releases into the
  About intro. Zoom magnification eased so the photo never goes blurry;
  clean up the source faithfully to ~1600px first if needed.

### 5.2 About intro (editorial, normal flow)
- Archivo 700, letter-spacing -.03em, clamp(44px,7.4vw,108px) headline.
  Facts in a clean two-column grid ABOVE the headline so nothing sticks
  or collides on mobile. Short plain lines, honest facts, no wall of
  words. One special display font + one plain font, two fonts max for
  text (mono labels excepted).

### 5.3 Notebook scene, the page becomes the work (290svh)
- Sticky stage, perspective 1700px, paper radial background. Huge
  outlined BUILD & SELL (Anton clamp(90px,15vw,240px), 2.5px
  cobalt-20% stroke) behind. Head top-left: "OPEN THE NOTEBOOK." with
  one short supporting line, in a reserved top band.
- Notebook 8/5 aspect, width min(900px, 90vw, (100svh-320px)*1.6):
  sized to the height UNDER the head, so wide-short windows shrink it
  instead of overlapping text. container-type: inline-size; ALL
  interior type/padding in cqw units so page text scales with the
  notebook and never clips rows. (This cqw rule exists because vw-sized
  page text clipped the bottom row on wide-short windows.)
- Closed cover: blue gradient #0a7be0→#04275e, crosshatch texture,
  spine shading, gold elastic band, FIELD NOTES in Anton 11cqw, gold
  rule. Inside of cover gold with route place names.
- Spread beneath: white ruled pages (repeating-linear-gradient 32px
  lines), center gutter shadow, stacked page-edge offset shadows, 3px
  ink border. Left page: checklist with checkbox squares (bilingual if
  I am). Right page: ranked project list 01..05 in Anton.
  Colored side tabs per project.
- Motion: cover rotateY 0→-172deg over smoothstep(.08,.42,q),
  transform-origin left edge, preserve-3d, backface hidden; fade cover
  FACES individually past edge-on (not the container, or you get a
  mirrored-cover bug and an orange sliver). Notebook straightens
  rotate -2.5→0deg, scale .85→.82. Readable plateau. Head fades
  q .48-.58 BEFORE zoom. Zoom smoothstep(.60,.94,q) to computed end
  scale min(vh*1.015/noteH, vw*1.04/(noteW/2)) with
  tx = -zoom*(noteW/4)*scale so the right page centers and fills frame
  height with all rows visible. BUILD & SELL scales 1.34 behind.
- Releases straight into Selected Work: same projects, same order.
  The page becomes the section. That handoff is the point.

### 5.4 Selected Work, ranked index, not cards
- Flagship project largest (Anton clamp(52px,8.6vw,124px)), descending
  sizes per rank. Hairline dividers. Hover/open floods deep navy
  scaleY from bottom, name slides 14px, number turns gold, plus rotates
  45deg. One case open at a time, grid-template-rows 0fr→1fr .4s.
- Rows scrub in with alternating diagonal travel (±16vw, rotate 2.5deg)
  settling to clean readable layout. Movement is the journey, not the
  destination.
- Desktop hover image reveal: one cursor-following 4/5 preview, spring
  lag (.14 lerp), velocity tilt ±9deg, scale/clip in on enter, crossfade
  per project, scale out on leave, images preloaded. Show ONLY for
  closed projects; the moment one opens, its preview disappears and
  never shows over the open case. Preview image must be project-related,
  never random. Touch fallback: tap shows image inline in the case.
- Case panels: one gradient per project, giant outlined number, honest
  diagram (nodes/funnel/orbit) if no real screenshot, outcome first,
  then Context/Role/Constraint/Decision/Status/Measure grid. Cut every
  case to short lines, bigger outcome, more whitespace. A wall of words
  is a failure I have flagged in my own drafts before.

### 5.5 How I work
- Three numbered claims, plain specific language. No filler, no
  buzzwords, negative parallelism, and padded lists of three.

### 5.6 Iceberg / radial shard reveal → gallery (250svh)
- One landscape photo duplicated into 10 full-frame shards, each a
  clip-path polygon wedge from center (50% 46%), with outward direction
  vectors. Scroll translates shards up to 64vw/64svh with slight
  rotate/scale, revealing SHOT BY ME (Anton clamp(64px,13vw,196px))
  scaling .9→1 behind. Radial outward reveal means the outer scene
  splits into pieces moving outward in all directions revealing inside
  content. A photo simply scaling up is NOT this effect.
- Then asymmetric 12-column photo grid (e.g. 7x3, 5x3, 4x2, 4x2, 4x2,
  5x2, 7x2), hover scale 1.045. Owner's real photos, captions in mono.

### 5.7 Contact closing
- sky.jpg darkened brightness(.4). LET'S TALK Anton
  clamp(72px,13vw,200px). Copy-email / copy-handle pill buttons with
  instant transient "Copied" check feedback. No LinkedIn link unless
  I decide otherwise. Right now, no.

## 6. Typography system

- Anton 400: all display (BERKELEY, places, name, BUILD & SELL, project
  names, SHOT BY ME, LET'S TALK), uppercase, line-height .84-.98,
  near-zero tracking. Outline echoes: transparent fill + 1.5-2.5px
  stroke.
- Archivo 400-700: body/UI 18px/1.55; headlines 700, -.03em.
- Mono 12-12.5px, letter-spacing .12-.18em, uppercase: meta labels,
  numbers, captions, footers. The instrument-label voice.
- Eyebrow: Archivo 500, .14em tracking, caps, 2.5px white outline box.
- Font is tone of voice: standardized block/sans for trust and
  competence; script only for warmth/personal accents. Match personality
  to message before looks.

## 7. Motion physics (Apple rules, applied everywhere)

1. Interruptibility: never make the user wait. Reverse any animation
   instantly from current position/velocity. Scroll-scrubbed scenes
   retrace exactly.
2. Momentum: springs carry velocity through retargeting; nothing starts
   from zero speed mid-gesture. Hover preview lag is a spring, not a
   delay.
3. Depth: layers float above content with real z-separation; bigger
   surface, deeper shadow; background dimmed/pushed back. The hero
   sandwich is this rule made visible.
- Squircle corners (G2 continuity) on cards/buttons/sheets/images:
  Figma corner smoothing 60% equivalent; CSS corner-shape: squircle
  with radius fallback.
- Name the effect, then the feeling, with parameters. Never brief
  "make it premium." Restraint is the premium signal: no effect under a
  2s wait, never two effects on neighbouring elements.
- Reduced motion: every pinned track collapses to a static composed
  state; entrance/idle off; content fully readable.
- Touch: hover previews become inline; scrub still 1:1; targets ≥44px.

## 8. Responsive rules (where this design actually breaks)

Verify at: desktop 1440x900, wide-short ~1352x685 (my real
window), 1280x720, 1024x768, phone 390x844 and 360x740, landscape
phone. Standard screenshots alone have lied before; short/narrow and
my actual window size decide.
- ≤1100px: hero bottom stacks in reserved grid rows.
- ≤720px: shallow tear, smaller plane/birds, identity bar compacts,
  word cap 30%H, scaleY clamp to 2.3, travel ×0.65.
- ≤820px: route/notebook recompose (notebook 4/3.85 aspect, larger cqw
  coefficients, secondary labels hidden), gallery 2-column.
- Short-height queries shrink notebook/head via the height-based width
  formula, never by overlapping.
- Reserved bands + measured-fit math are mandatory: word fit capped by
  hero-bottom reserve; notebook sized under its head; head fades before
  notebook zoom; zoom end scale computed from measured notebook size.

## 9. Do / Don't

DO: duplicated live type with identical stroke; one torn polygon for
all clips; two grades of one sky counter-moving; plane/birds/clouds
sandwiched between outline and solid; pinned sticky tracks with
p/q-scrubbed opposite travel; scene end state = next scene start;
photographic assets; grain/halftone last; honest copy; check
against these notes before I call a scene done.
DON'T: flat image of the word; SVG text; unequal strokes; straight
diagonal tear; time-based (non-scrubbed) hero animation; cartoon plane /
CSS cloud / rectangle book; equal-card grids; invented stats; random
hover images; preview over an open case; text colliding mid-transition;
element stranded mid-scene; LinkedIn link; dark
theme forced over readability.

## 10. How I check it

I check each scene against these notes, name what is off in plain
words, fix that one thing, and screenshot again. I repeat that until
no checklist item fails. What I see on my own screen at my window
size is the final call.

Check at desktop, wide-short, and phone, at rest AND at transition
midpoints (p/q = .25, .5, .75 of every scene), scrolling down and up:
- [ ] Tear halves meet pixel-for-pixel at p=0; gap opens cleanly, no
      fragmented letters, rim stroke follows the tear.
- [ ] Word is 92% frame width, no horizontal stretch, clear of eyebrow
      and identity bar at every size including wide-short.
- [ ] Plane passes behind solid letters, in front of outline/sky;
      contrails diffuse; birds counter-drift; idle motion visible but
      quiet; clouds alone are not the only movement.
- [ ] Scroll up retraces every scene exactly; no locked timeline.
- [ ] Route line draws, places reveal in order, plane lands the story
      on the person; portrait composed into scene, not standing alone
      mid-page; zoom into photo stays sharp.
- [ ] Notebook: head never overlaps notebook; cover opens without
      mirrored face or orange sliver; all project rows fully visible
      open and at zoom end, nothing clipped at page edge, at wide-short
      and phone; page releases into the same list as Selected Work.
- [ ] Work rows ranked unequal sizes; hover preview follows with spring
      lag/tilt, project-related, gone when that case opens; cases short
      lines, no wall of words.
- [ ] Shards split radially outward revealing title; gallery asymmetric.
- [ ] Nothing generic: no sparkle badge, fake stats, thin type,
      cartoon assets, plastic subject, pasted-on photo without grain.
- [ ] Five-second test: visitor can say what the page offers.
- [ ] Reduced motion static states readable; touch fallbacks work;
      no horizontal overflow anywhere; console clean.
- [ ] Copy honest: no invented numbers/traction; gaps labelled.

## 11. If the word or route changes

Keep ratios and grammar, refit values: word length changes font fit
(92% width rule stays); places, projects, and photos are my real
ones; palette sampled from the chosen sky photo with one loud accent;
track heights 160/330/290/250svh are tuned to 8-letter word, 3 places,
5 projects, adjust proportionally, keep beat windows and plateaus.
The non-negotiable core: (1) duplicated live type, identical stroke,
shared torn clip; (2) two grades of one sky counter-moving; (3) life
sandwiched between the halves; (4) pinned scrub, opposite travel,
exactly reversible; (5) chained scenes whose end state composes the
next section. Remove any one and it is a different, weaker effect.

## 12. What I keep with each version

For each version I keep screenshots at desktop, wide-short, and
phone, including transition midpoints. I also note where each photo
came from and what is still open. Short, plain, specific.
