# laufrandsen.dk

Jonas Biune Frandsen's CV: a static page (plain HTML, CSS and JavaScript, no build step) on cream paper, with a WebGL graphic made of small ink squares, each with a soft burn around it. Each visit starts on one of the graphics at random, the orb or the flower, and every 3 minutes the squares rearrange themselves into the next one. A speaker button in the corner turns on sound: effects for everything the graphics do, over slow, somber background music, all of it synthesized live in the browser (no audio files).

## Run locally

```bash
node .claude/serve.mjs 8080
```

Then open http://localhost:8080. Add `?graphic=orb` or `?graphic=flower` to start on a graphic, and `?tune` for a live slider panel (e.g. http://localhost:8080/?graphic=flower&tune). The panel's "Next graphic" button morphs into the next graphic without waiting, and "Copy values" copies the settings so they can be pasted into `CONFIG` in that graphic's file in `graphics/`.

## Files

- `index.html`: all CV content. Each experience/project entry with `data-drop` sends squares into the graphic when it scrolls into view: in ink, or in the entry's `--dot` colour if one is set (e.g. `style="--dot: #8a3b1e"`).
- For crawlers and AI agents: `robots.txt` welcomes everyone to search the site and answer with it, but not to train AI models on it (Cloudflare's `Content-Signal: search=yes, ai-input=yes, ai-train=no`, the AI search bots and user-triggered fetchers welcomed by name, the training-only crawlers and tokens turned away), and points to `llms.txt` (a short guide to the site and how to reach Jonas, per llmstxt.org), `llms-full.txt` (the whole CV as plain markdown) and `sitemap.xml` (the one page there is). `index.html`'s head also says who the page is about in schema.org JSON-LD (a ProfilePage of a Person).
  `llms-full.txt` is made from the CV in `index.html` by `tools/llms.mjs` (no dependencies), which `node tools/version.mjs` runs on every publish, so it always says what the page says; don't edit it by hand. `llms.txt` and the JSON-LD are written by hand: update them when something they mention changes (the role, the employer, how to reach Jonas).
- `style.css`: colour tokens (paper, ink, burn) at the top, layout, phone breakpoints and the print/PDF version (at the end: two sheets of A4, sized in pt and mm; the profile there is the lead, the quote and the four buckets, the projects sit side by side in short, and the skills are rows of plain text). In `index.html`, `print-hide` keeps something off the paper, `print-only` puts it only there (the still orb in the header, the site's address) and `screen-only` is its opposite. After changing the CV's text, print it once to see that it still fills two sheets. `.voxel-rest` sets where the graphic rests once scrolled: beside the text from 1100px, and below that on the bottom edge as a "horizon", with the text fading into the paper (`.paper-fade`) just above it. `html[data-graphic="…"]` rules place a graphic its own way.
- `voxel.js`: the engine every graphic shares (WebGL). It draws the squares and their burn, glides the graphic with the page (hero, rest, horizon, beside a project pane), drops the CV entries' squares in, handles the pointer, presses and adaptive quality, and morphs from one graphic into the next. Its camera usually looks at the graphic from straight in front; for the tour, `riding(true)` flies it off to where the graphic's `rider()` says (`RIDE`: the flight's length, the ride's wider view), and `riding(false)` flies it back.
- `graphics/orb.js`: the orb. A breathing shell of squares with three orbits around it. As the page opens, its squares blip in one by one, packed into a small core, and the core then opens out into the orb (the intro; `?tune` has "Play intro"); then rockets lift off from it, unfold into satellites and lay the orbits' dotted lines on a fast first lap. Now and then a satellite comes back down onto its pad, its orbit dissolving, and a new rocket relaunches it. Tapping a satellite shoots it down: it bursts and crashes onto the orb instead. The tour rides on the back of a satellite (`RIDER`), the orb a planet below whose far side is hidden; meanwhile no satellite comes down, the orbits open out fully and slow to a cruise, and the ridden orbit's own line fades. New squares arrive by orbit and ripple the surface where they land. Other looks (`LOOKS`, buttons in the `?tune` panel) trade the orbits for traces, a turning grid with data arcs, or antennas.
- `graphics/flower.js`: the flower. It grows once out of the ground, every square coming in from the side of the screen, through the soil and up the stem. The ground is full near the flower and thins and fades out to a little past the screen's edges (`groundReach`), so it seems to carry on; beside the CV it stops short on the text's side. It then stays mostly whole: now and then a petal (at most two) breaks away and a new one grows back. Tapping a petal breaks it off too. High above it, three satellites cross the sky on wide orbits around a planet out of sight below (`SKY`), so only the orbits' tops show, as dotted arcs crossing over the flower: each satellite lays its line as it first crosses, like the orb's, and warms it each time it comes by again.
- `sound.js`: all sound, made with the Web Audio API. `SOUNDS` holds the effects (deep, short, in A minor), which the graphics, the engine and `page.js` play by name with `play()` as things happen: the orb's intro, rockets, satellites landing or shot down, squares slotting in, the flower's growth part by part, petals breaking and regrowing, the morph, CV entries' squares, project panes. "The music" section makes the background music as it plays: a low drone with a dark wind, slow pad chords in A minor and the odd bell, in a long reverb. Off until the speaker button (`#sound-button`) turns it on; the choice is kept in `localStorage`, and browsers only start audio after a tap, click or key press. `SOUND` holds the overall, music and room levels. Effects get quieter once the graphic has glided aside; the music doesn't.
- `callouts.js`: now and then (every 12-24 s) a square of the graphic blinks purple (`--signal`), turns purple and grows a little, and a line draws out from it to a small window with something from the CV, read from the page: mostly a technical or personal skill (the skill groups' chips under their heading, or a chip's own `data-category` as on Linux, Windows and macOS; the personal skills' headings), less often a speciality, seldom an operating system or language (`WEIGHT`); about one in five shows a project instead, with a few squares lighting up one after another, each drawing a line to its window. The same (with a skill) happens on the square nearest the mouse once it has rested over the graphic for 0.8 s (staying within a few px; the square needn't stay under it, so the flower's swaying doesn't get in the way). The window stays open while the mouse is on it, and clicking it scrolls to that place in the CV and picks it out for a moment (the projects' own chips, only shown in a project's pane, are left out). The graphic draws the squares' change itself (`setMarks` in `voxel.js`), so they move as the squares do, and the lines follow them. Only once the graphic's opening is over (the orb's intro, its rockets launched and orbits laid; the flower grown and in bloom), and only while it is in the hero or resting beside the CV, never over the text. The graphics say which squares may be pointed at, where they are and how their shader knows them (`marks()`, `markAt()`, `markKey()`).
- `page.js`: picks the first graphic and the rotation (`GRAPHICS`, `ROTATE_SECONDS`); section reveals, entry squares, project panes, PDF button, sound button.
- `tour.js`: the guided tour. The hero's Explore button (its edge a loose band of ink squares like the orb's rim, with strays drifting outside it, which blip in at random, breathe, ripple now and then and are drawn toward the mouse; the CSS makes it float, and its hint shows on hover, or for a while on a touch screen where there's room; "…or see more" under it scrolls down to the CV) starts it, and so does a small Tour button by the sound button once the page is scrolled: a bar along the bottom takes the visitor through the CV stop by stop, a stop being each part of the page with a `data-tour` (the line shown there), named by its heading or `data-tour-title`; ← → and Esc work too. The ride starts with an introduction, `#hello` in `index.html`: a section for the tour only (hidden on the page), each paragraph a window (`data-kind` its small line, `data-note` the one beside it, a `<strong>` its title). Where WebGL runs and motion is welcome, the tour is a ride: the page's text fades and the camera flies off to follow one of the orb's satellites from above and behind (from the flower, morphing into the orb on the way up), and back down when the tour ends. At each stop the satellite speeds on, then slows, and squares of the orb light up purple one after another (the stop's name then drawn out of them, a purple square flying up to each letter), a dotted trail walking between them, each with a line to a window holding a piece of that part of the CV, read from the page (`itemsOf`): the role, an entry, a project, a group of skills... A window with more opens on a tap (the others step aside), and a project's opens its pane. On a wide screen the windows stand in a column on the left; on a phone they stack above the bar, squeezed if they'd cover too much of the orb, their lines running up lanes at the right edge. Otherwise it goes down the page: each stop scrolls into view, the rest of the CV dims around it, and the bar follows the visitor's own scrolling.
- `tune.js`: the `?tune` panel, with each graphic's own sliders and buttons plus shared ones, and a Sound section: the levels, and every effect to play on its own.

## Adding a graphic

Add `graphics/<name>.js`, whose default export describes the graphic (see the comment at the top of `voxel.js`): its `CONFIG`, its squares (`build()`), its vertex shader (which ends by calling the shared `emit()`), a `frame()` that sets its uniforms, and a `pose()` that says where its visible squares are, which is what the morph flies squares from and to. If it builds up over time, give it a `settle()` that puts it in its finished state, so it appears whole when it's morphed into. Then add its name to `GRAPHICS` in `page.js`, and it joins the rotation. Keep the story squares (CV entries) at the front of its data, and shuffle the rest, so drawing only part of it on a slow device still looks whole.

The morph pairs squares by position (bottom to top, then left to right), so each part of one graphic flows into the part of the next that sits in the same place. Squares one graphic has more of come in from, or leave to, the side of the screen.

## Future work: make the graphics feel interactive on phones

On phones the graphics look right but are mostly something you watch, not something you play with. That needs research into how other sites keep large visual elements feeling interactive on touch screens.

Why it's limited today:

- There is no hover on touch screens, so the pointer pull (squares drawn toward the cursor) only happens while a finger is down.
- A swipe that starts on the graphic has to scroll the page (`touch-action: pan-y`), so dragging across it scrolls instead of playing with it.
- Once scrolled, the graphic rests on the bottom edge as a horizon. It sits above the text there but lets touches through (`pointer-events: none`), so the page stays usable; it can't be touched either.

Research: look at how sites with large hero visuals, 3D scenes or canvas animations handle this on phones, and what makes them feel responsive. Ideas to evaluate:

- Tap-and-hold on the graphic to "grab" it (and stop the page from scrolling while held), with a visible cue that it can be held.
- Scroll itself as the interaction: the graphic reacting to scroll speed and direction.
- Tilting the phone (device orientation) to move or light the graphic. iOS asks for permission first, so it needs a clear, optional trigger.
- Short haptic feedback on taps where supported (not available on iOS Safari).
- A dedicated, clearly interactive area in the hero, separate from the scroll gesture.
- Larger, more forgiving touch targets and effects sized for fingers rather than a cursor.

## Publishing

`gh-pages` is the live branch (custom domain in `CNAME`). GitHub Pages builds it with its standard Jekyll build, which copies the site as-is (`_config.yml` only keeps the notes and `tools/` unpublished). Work happens on `light` (the ink-on-paper design) and gets merged into `gh-pages` when it is ready.

Before publishing, set the site's version: `index.html` loads every file under a version code (`?v=…`, through an import map for the scripts), so visitors' browsers never mix cached files from the last publish with new ones. GitHub Pages lets browsers keep each file for 10 minutes, and a mix can break the page. The script sets the code from the files' contents; commit the change, then publish:

```bash
node tools/version.mjs
```

```bash
git switch gh-pages && git merge light && git push && git switch light
```

A new graphic needs an entry in the import map in `index.html`; the script warns if one is missing.

The earlier dark, blue-dot version is kept on `orb`, and the old Jekyll CV lives on in `gh-pages`' history. Its `projects.html` URL now redirects to `/#projects`. A planned move to `biunefrandsen.dk` is described in `DOMAIN-MIGRATION.md`.
