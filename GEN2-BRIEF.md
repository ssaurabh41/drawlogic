# drawlogic gen 2 -- brief

Written at the close of drawlogic gen 1, for the first session of gen 2,
which lives in a new repository. Read this first; it is meant to replace
the gen 1 conversation, not summarise all of it. The gen 1 repository
(`ssaurabh41/drawlogic`) stays as it is, for reference: its `SESSION.md` is
the detailed work log, `DOCUMENTATION.md` the full user reference, and
`findings1-3.md` three outside reviews with what was done about each.

Gen 1 ends on `main` with the commit that added this brief (`e8b6139`) and
the one after it, which only corrected this line.

## What gen 1 is

A tool for drawing logic schematics and architecture block diagrams.

- A drawing is a `.dlg` file: plain JSON. Wires name the pins they join
  (`u1.y -> ff1.d`), not coordinates, so moving a gate drags its wires.
- Every cell type -- gates, flops, ports, blocks -- is data in
  `symbols.json` (outline + pins), not code. A folder may carry its own
  `symbols.json`; a drawing reads the built-ins plus its own folder's.
- Python, standard library only (3.9+): CLI (`export`, `validate`,
  `layout`, `import` from Verilog, `doctor`, `symbols`, `info`) and a small
  HTTP server for the browser editor. Plain-ESM JavaScript editor, no build
  step, no npm.
- Features: orthogonal wire routing with junction dots and bridges; an A*
  path-finder for the hard cases; layered auto-layout; containers (titled
  boxes that own what is inside); named styles; hierarchy (a block that is
  another drawing) and linked components (`components/<name>.dlg`, edit
  once, every instance follows); design-rule checks run live; SVG export
  and copy-as-PNG; a one-file text bundle of the whole repo.
- Size: about 26,000 lines (`main.js` 3,000; `layout.py` 2,100;
  `model.js` 2,000; `render_svg.py` 1,800; `panels.js` 1,700; routing
  1,500 in Python plus 1,300 in JS). 632 tests, about 25 s.

## Keep from gen 1

These held up and are worth carrying over as ideas, if not as code.

- **Wires as pin references** in a diffable text format.
- **Symbols as data.** Adding a gate is a JSON edit.
- **One renderer for exported files.** The editor never screenshots
  itself; export goes through the same code as the CLI, so they cannot
  disagree.
- **Design rules in one place**, with a test that fails if any rule is
  never exercised.
- **Deliberate-breakage testing.** After every fix, remove it and watch a
  test fail. It caught several fixes that only looked tested.
- **Golden SVGs, read before regenerating.** A golden updated unread is
  worse than none.
- **Outside reviews** (an external reviewer wrote `findings1-3.md`): each
  finding was reproduced before it was fixed, and about one in three
  needed a design decision from the owner, not just code.

## What hurt -- rethink these first

1. **The routing and rendering logic is written twice**, in Python (for
   export) and JavaScript (for live dragging), kept equal by a parity test
   that compares every point. It works, but every change is made twice,
   and the two drift in ways the test does not see: the JS copy never got a
   Python speed-up, and a large drawing took a second to redraw because
   of it. Gen 2 should decide early whether one implementation can
   serve both (one language everywhere, or the editor calling the server
   fast enough), and what giving up "standard library only" would buy.
2. **Every edit redraws and reroutes the whole drawing.** About 0.25 s on
   a 60-wire drawing after the fix, and it grows with size. Rerouting only
   what changed is a design decision, not a patch.
3. **Very large editor files.** `main.js` (3,000 lines), `model.js`,
   `panels.js`: state, commands and UI are tangled. Fixes kept landing in
   the wrong place (focus lost after a panel rebuild, the palette dropping
   its choice, Duplicate writing the shared clipboard).
4. **No browser in the test suite.** Everything in the DOM -- tools,
   panels, tabs, drag and drop -- was checked by hand in headless
   Chromium. The suite only holds the "shape" of those fixes. Gen 2 can
   choose a browser test harness from the start.
5. **Layout is heuristic and touchy.** Layered layout plus containers,
   pinned cells, notes and loops produced a long tail of drift and
   idempotency bugs. A clearer model of what layout promises would help.
6. **Fixed pin counts on generic blocks** (`block` 2/2, `block6` 3/3,
   `block8` 4/4) made architecture diagrams awkward. A block whose pins you
   choose was proposed and never built.

## Agreed in gen 1, never built

The owner approved these in a design session; they are free to reuse.

- Properties panel: Cell, Text inside, Appearance first; Geometry, Drawing
  and Pins folded at the bottom, for every kind of item; a fold the user
  chose stays as they left it.
- A new container around items already in a neat row, column or grid sets
  its arrangement to match (columns and measured gap), decided once at
  creation; "neat" = edges within about a quarter of a block, rows equal
  but the last.
- Flow layout with nothing wired wraps into a roughly square grid instead
  of one tall column (show before/after pictures first).
- A component made with no ports says how to add them (a hint, nothing
  automatic).
- A greyed-out menu item says on hover what to select.
- Rejected: a live summary line in the Repeat form.

Also left over: canonical style comparison on paste; a lifetime for cached
child-drawing symbols; a message when pins make a top-to-bottom order
impossible; a Repeat preview; layout presets.

## Questions to settle before writing code

Use `/grilling` on these; they decide most of the rest.

1. What is gen 2 for: logic schematics, architecture diagrams, or both
   equally? Gen 1 started with the first and drifted to the second.
2. One implementation of routing and rendering, or two? (See "What hurt" 1.)
3. Is "no dependencies" still a hard rule, for Python and for the browser?
4. Does gen 2 read gen 1 `.dlg` files, convert them once, or start fresh?
5. Where does the editor run: a local server as now, the browser alone, or
   a desktop app?
6. How is the editor tested: a browser harness in the suite or not?

## How the owner works

- Plain language. `/bro` (a skill in this repo) restates the last reply
  simply; it gets used a lot, so write plainly in the first place.
- Ask before assuming; when a decision is theirs, put it to them with a
  recommendation. Use pictures -- real screenshots or mock-ups -- for any
  visual or design question; text alone did not land.
- Simplest solution that works. Don't touch unrelated code, but report
  smells you find. Say when unsure; a small experiment beats a confident
  guess.
- Work on `main`, push there, no pull requests unless asked. Commit
  messages explain why, and end with the Co-Authored-By and Claude-Session
  lines. No model names in commits or code.
- Commit author: "Peace" (set by the environment) with the dummy email
  `peace@example.com`: `GIT_AUTHOR_EMAIL=peace@example.com git commit ...`.
- Keep a `SESSION.md` work log so a new session can pick up from it.

## Practical setup for the new repository

- Copy `.claude/skills/bro/` and `.claude/skills/grilling/` from the gen 1
  repo into the new one, and commit them; they load in every session.
- Start a `CLAUDE.md` early (commands, architecture, conventions) and keep
  it current; gen 1's is a usable template.
- The cloud environment's setup script installs `rtk` (shortens command
  output) and carries over to any session using the same environment. On
  test runs it saves nothing by default and hides which tests failed when
  used explicitly, so run tests plainly.
- Known limits of the cloud sessions: pushing git tags was refused once
  (a branch worked instead); GitHub's GraphQL API is refused, so `gh pr` /
  `gh issue` do not work -- use `gh api` (REST). Chromium and Playwright
  are preinstalled for browser checks; use real (trusted) input events.
- The new repository has to be connected to Claude (GitHub app access) and
  selected when the session starts.

## First steps for the gen 2 session

1. Read this brief; skim gen 1's `DOCUMENTATION.md` table of contents.
2. Settle the six questions above with the owner (`/grilling`).
3. Write `CLAUDE.md` and a first `SESSION.md` from the answers.
4. Build the smallest end-to-end slice -- one gate, one wire, saved,
   rendered, exported -- before anything else, and test it the gen 1 way.
