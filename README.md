# Timber Frame Barn Designer

An interactive designer for a timber-framed garage or barn: frame, joinery, cut sheets, bill of
materials, purchase list and a 3D site view. It's one self-contained web page, with no server.

## Layout

- `src/` – the source: `index.html`, `styles.css` and the JavaScript modules (each under 500 lines)
- `build.py` – bundles `src/` into one page
- `dist/index.html` – the built page, for hosting as a website
- `timber-frame-barn.html` – the same built page

## Build

    python3 build.py

## Host on Cloudflare Pages from GitHub

1. Put this folder in a GitHub repository (all files, including `build.py` and `src/`).
2. In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**, and pick the repository.
3. Build settings:
   - Framework preset: **None**
   - Build command: `python3 build.py`
   - Build output directory: `dist`
4. Save and deploy. Every push to the main branch rebuilds and republishes the site.

The page loads Three.js from cdnjs and fonts from Google Fonts; everything else is in the page.
Designs are kept in the visitor's browser, and **Save design file** downloads a `.json` file.

## Google Drive (save and open designs)

On the hosted website, **File management** has **Save to Google Drive** and **Open from Google
Drive**. They need three values from a Google Cloud project, pasted once into **Google Drive
setup** on the page (they're kept in that browser, not in the code).

1. Go to <https://console.cloud.google.com/> and create a project (any name).
2. **APIs & Services → Library**: enable **Google Drive API** and **Google Picker API**.
3. **APIs & Services → OAuth consent screen** (Google Auth Platform → Branding/Audience):
   - User type **External**, app name, your email.
   - Under **Data access**, add the scope `.../auth/drive.file`.
   - Under **Audience**, add your Google account (and anyone else's) as a **test user**.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**:
   - Application type **Web application**.
   - **Authorized JavaScript origins**: your site, e.g. `https://your-project.pages.dev`
     (and your custom domain, if you add one).
   - Copy the **Client ID**.
5. **Credentials → Create credentials → API key**. Restrict it: **Application restrictions →
   Websites**, add `https://your-project.pages.dev/*`; **API restrictions → Google Picker API**.
   Copy the **API key**.
6. The **project number** is on the project's **Dashboard** (IAM & Admin → Settings).
7. On your site: **File management → Google Drive setup**, paste the three values, and save.

The first time you save or open, Google asks you to sign in and allow access. The site only
gets the `drive.file` permission: it can see the files it saves and the files you pick, nothing
else in your Drive.

## Structural check
The Structural check section checks every timber for dead load and roof snow (balanced and
drifted) by the NDS allowable-stress method, with Massachusetts snow loads by town (780 CMR,
10th edition, Table 301.2(2)). Code: src/structsolve.js (plane-frame solver), src/structcheck.js
(loads, grades, plate/purlin/ridge spans), src/structbent.js (each bent as a frame),
src/structui.js (settings, report, alert, "Size up the weak members"). It is a design aid for
the engineer, not a substitute for stamped drawings; wind, racking and joints are not checked.

## Upper door post ties

"Upper door post tie" (Garage opening) adds a second short tie from each corner post to the outer
door post beside it on the garage bent, in place of the knee braces at that bent's top corners. Its
bottom height above the sill is set beside it; it is kept 1″ under the door headers and above the
lower door post tie, and the note says when the height used differs from the one set. Not over
full-height doors (no header to sit under). It is cut, joined and drawn like the lower tie (type
dtie), and goes to the build viewer and the assembly puzzle as a door post tie.

## Wider garage doors

"Wall kept at each corner beside the doors" (Garage opening, inches, 24 by default) sets how much
wall the doors leave at each corner; less wall lets the doors widen (about 9′ 11″ each for two doors
on a 24′ barn at 13″). Door post ties are made down to 7″ clear between the corner post and the door
post (a note gives their clear length, and warns below 10″); shorter than that they are left out.

## Bent setups and assembly orders in the design

The design keeps each bent's default supports and its assembly order from the bent assembly puzzle
(settings `asm`, `src/asmdesign.js`). They go out in the build link, so the puzzle and the build
viewer open with them on any device; the link also carries the design itself, so the puzzle can
hand back a whole design file. Changes made in the puzzle come back either as that downloaded design
file (Open design file), or pasted in File management with "Paste from the assembly puzzle" (from the
puzzle's "Copy for the designer"); then save the design. "Clear setups and orders" removes them.

## Transfer to the build
In the Data tab, numbered steps take a finished design to the live build animation: save the
design; choose the raising apparatus; work out each bent in the assembly puzzle; bring the
puzzle's work back; save again; watch the build. Each button does the same as its twin elsewhere.

Choosing the raising apparatus (`src/raise.js`): one rig raises both the front and back bents.
Pick one, tap "Preview raising" to see it raise both bents in the build viewer (in a frame, over
and over), then accept or decline it. Only one is accepted, kept as `S.raise` in the design and
sent to the viewer and puzzle in the build link (`raise`, `methods`). "Change" reopens the
choice; the accepted one stays until another is accepted.

Each rig in the menu carries an estimated price tag ("≈ $2,200") with a "What's in the price"
list (`RIG_PARTS` and `RIG_COMMON` in `src/raise.js`): materials bought new, steel parts made in
your own shop, timber priced as bought lumber. Edit the numbers there to match your suppliers.

## File names and the package
Design files are named `<size>_D_<rig>_<YYMMDD_HHMM>.json` in Eastern time (`src/filenames.js`):
the size index is a capital for the width (A = 12 … O = 40 ft) and a lower-case letter for the
length (a = 12 … y = 60 ft), so 24 × 36 is `Gm`; the rig letter (`T`, `Q`, `S`, `A`, `W`) is left
out until a raising apparatus is accepted. The smallest design is now 12 × 12, where the index
starts. Every save to Google Drive is a new file.

Transfer to the build, step 7, "Make the package" (`src/package.js`), saves
`Gm_P_A_YYMMDD_HHMM.zip`: README.md, MANIFEST.txt (sizes and checksums), the design, one order
file per bent that has an order (`Gm_O_A1_…json`, bent codes `A1 a2 a3 A4`: rig letter, capitals
for the end bents, lower case for the inner ones), and links.txt (build viewer and puzzle on this
design). It's only allowed once a raising apparatus is accepted. The zip is written in the browser.

King posts now go to the puzzle and the build viewer as bent parts, standing on the collar. The
slide track's price tag includes its holding struts, post brackets and outside guys (about $2,500).

## Bays, roof done and the raising rig (2026-12-24)
- **Bay lengths** (Dimensions): each bay can be set on its own, in inches from the front; the length
  is their sum. "Equal bays", or moving the Length or Bays slider, goes back to equal bays. Every part
  that runs bent to bent (plates, girts, purlins, ridge, braces, scarfs, the breezeway, back-to-back
  bents, the 2D views) uses the real bay lengths (`src/bays.js`).
- **Front-bay rule** (replaced 2026-12-26 by the tilt-fit check below).
- **Grade** outside, below the slab, front and back (inches), sent to the build viewer.
- **Roof done** (Roof section): the assembly puzzle and the package wait until it is tapped; changing a
  roof setting clears it (`src/roofdone.js`).
- **Raising apparatus**: quadrants or the axle rig, one rig for every bent, each shown with ✓ / ⚠ / ✗
  per bent in raising order (front first) and a price tag; the preview plays every bent. The tripod,
  slide track and counterweight rig are gone. Bent codes are all capitals: Q1 Q2 Q3 Q4.

## Frame tilt, post hinges and 2″ tenons (2026-12-26)
- **Tilt-fit check** (Dimensions, under the bays; `src/bayui.js`, `src/raisefit.js`, `src/tiltfit.js`):
  each bent in raising order (front, back, then the inner bents from the back forward) goes up full
  (framed whole), with its Q1 flat, or with its Q1 framed tilted at 21½° against brackets on the bent
  beside it (no staging); the queens, collar, their braces and the king post of a bent that isn't full
  go on by post hinge (H). Per bent: the gap where a tilted bent lies, and the exact fit check from the
  rig pivot over the whole wind-up and let-down (⚠ under 4″, ✗ touching), the post hinge fit (a post's
  length from the pin plus 6″ within the clear bay), floor gear, loads and the centre post's swing. With
  equal 12′ bays (24 x 36) bent 2 is framed tilted; the front, back and bent 3 go up full.
- **Raising apparatus**: each bent shows how it goes up; the price adds a pair of post hinges on rollers
  (strut channels and roller trolleys) when a bent needs them and the frame-tilt brackets when a bent is
  framed tilted (`src/raise.js`).
- **Tenons are 2″ thick** everywhere except braces, wind braces and struts (angled tenons, 1½″):
  cut sheets, joint sizes, cut drawings, tenon positions and the 3D tenons (`TEN_T`, `tenT()` in
  `src/model.js`).
- **Steel tie splices** are never less than the permanent splice: ⅜″ × 7″ × 36″ plates on both faces and
  eight ¾″ through-bolts (`src/steelsplice.js`).

## Snatch block floor gear and king posts by post hinge (2026-12-26, P1 and P2)
- **P1** (`src/raisefit.js`): where the winch wouldn't fit 12″ beyond the eye plate, a 2-ton snatch block on the plate turns
  the line back and the winch is bolted to the slab between the plate and the rig. The apparatus price adds the snatch
  block and the winch's anchor bolts ($60) when a bent needs it (`src/raise.js`).
- **P2**: a full bent under 4″ from the bent ahead goes up whole less its king post when that clears 4″; the king post
  goes on by post hinge. The tilt-fit check and the apparatus menu show it as "full bent less its king post, then H".

## Queen post brace stagger (2026-12-26, P3)
- Where a queen post takes both a collar brace (from the inner face) and purlin braces (from the front and back
  faces), the collar brace is lengthened, both legs so it stays at 45°, until its mortise sits at least 5½″ below
  the purlin braces' mortises (`addAutoBraces()` in `src/autobrace.js`). The purlin braces keep their length. This
  leaves a full band of uncut wood across the queen between the joints, instead of mortises crossing at one height.
- On the 24 x 36 the collar braces go from about 2′ 4″ to 2′ 10″ legs; the clash check lists the pairs as
  "at different heights" with about 5½″ between them.

## Speed (2026-12-26, P4)
- The raising fit check (`raiseFit()` in `src/raisefit.js`) runs once per rig per design and its result is reused by
  the rig prices, parts lists, fit rows, the Accepted line and the tilt-fit panel; it used to run about nine times
  on every change.
- Those parts of the page fill in ¼ second after the last change (`RF_WAIT` in `src/raise.js`, and `renderBays()`
  in `src/bayui.js`), so typing and sliders aren't held up by the check.
- The sweep (`tfSweep()` in `src/tiltfit.js`) measures every 2° and fills in the degrees between only where the
  gap could be the least; `tfGap()` skips pairs whose outlines' boxes are already farther apart than the least gap
  found. Both give exactly the same answers as measuring every pair at every degree (checked on ten layouts).
- On the 24 x 36: a change takes about 0.45 s (was about 4.8 s); the fit check for both rigs about 60 ms (was 1.1 s).

## Fit check on Accept only, no raising costs (2026-12-26, P5)
- The raising fit check runs only when a rig is accepted (`raiseFitAccept()` in `src/raisefit.js`, called from the
  Accept button in `src/raise.js`). Picking, previewing, Change, Keep and design changes run no check.
- The result shows on the Accepted line, on the accepted rig's card and in the tilt-fit panel (`renderTiltFit()` in
  `src/bayui.js`). After a frame change: "Checked before your last frame change. Accept the rig again to recheck."
- No raising costs are shown: the rig price tags, "What's in the price" lists and the price on the Accepted line are
  gone. The price lists stay in `src/raise.js`, unused.

## Approved fit saved with the design (2026-12-26, P6)
- On Accept, a fit result with no ✗ bent (every bent ✓ or ⚠) is marked Approved with the date and saved in the design
  as `S.rffit` (rig, a hash of the frame it was checked against, date, each bent's result). Opening the design shows
  it straight away with no check run. A result with a ✗ is shown for that visit only and not saved.
- The frame is what the check reads from the payload (bents, species, sill height, walls); the grade and other
  settings don't count. A frame change drops the
  approval before the design is next kept or saved, and the result shows "Checked before your last frame change.
  Accept the rig again to recheck." until the next Accept.

## Frame check at save only; cut list worked out once (2026-12-26, P7, P8)
- P7: edits no longer compare the frame with the approved one. The comparison runs once when the design is saved
  (file, Google Drive, copy design text) and once when a design opens or the page reloads (`rfVerify()` in
  `src/raisefit.js`). If the frame has changed, the approval is left out of the file, the save message says so, and
  the result shows "Not approved for this frame … Accept the rig again to recheck." Between saves, an approval stays
  on screen after frame changes.
- P8: `cutGroups()` in `src/cutsheet.js` is worked out once per change (it was worked out twice, for the cut sheet
  and the log list) and shared; each caller gets its own copies of the groups.

## Approval compared on page load, not on opening (2026-12-26, P9)
- Opening a design file, pasted design text or a Google Drive file shows its saved approval as it is, with no
  comparison; it's compared at the next save. The comparison still runs once when the page loads, for the copy kept
  in this browser (written on every change). A file approved before a designer update that changes the frame from
  the same settings shows its old approval until it's next saved.

## Panel housekeeping (2026-12-27, H1–H16)
Selections moved so related ones sit together (ids unchanged, so saved designs open as before; results identical):
- Plates → **Plates and tie beams**, now with Tie beam joints (from Roof).
- **Member sizes** holds every size: posts, queen, king, struts, knee braces, plates, common rafters, windbraces,
  principal queen posts, then the per-member list.
- New **Knee braces** section (from Dimensions): on/off, wood, automatic, legs, stagger.
- New **Outer shell** and **Upper storage** sections (from Roof); the shell's prices are under Pricing.
- Roof gets Purlins per frame (from Dimensions). Dimensions gets the species (from pricing) and the interior post
  clearance (from Design fixes). Foundation gets the grade outside (from Dimensions).
- Garage opening → **Doors and openings**, now with the walk doors (from Foundation).
- **Joinery** gets Girts on/off and the scarf joint choices.
- **Transfer to the build** gets Show the build, Assembly puzzle, Copy build link and the puzzle paste (from File management).
- Garage pricing and the purchase list's prices → one **Pricing** section; the two log sections → one **Logs and sawing**.

## Girts, tenons and the joint check, IPB tab, rack-and-pinion lowering (2026-12-27, P10–P15)

- **Girts section** (`girts.js`): girt size from 3 × 6 up (`GIRT_OPTS`, default 3 × 6); end wall
  girts above or below the side girts, rear and front set apart (`S.goffR`, `S.goffF`, signed
  inches; the gap is at least the girt tenon's height + 2″; limits come from the frame);
  installation `S.gmethod` hung (P13) or plain.
- **Tenons and mortises section** (`tenonset.js`, `jointcheck.js`, `tenonui.js`): tenon thickness,
  length, height, housing and peg sizes for ordinary joints, braces and narrow girts, and girts
  (3″ tenons, centred). 4″-wide girts take 1½″ tenons and ¾″ pegs; joints cut into 3″ girts (the
  loose tenon, door posts) 1″ with ⅝″ pegs. The joint check runs ¼ second after a size here
  changes (not on other edits) against the structural check's forces: peg shear, relish, mortise
  walls, peg distance from the face, the tenon's shoulder, bearing, and how much of a post is cut
  away at one height. A size that fails is kept and marked ✗ (warn) and listed in Design fixes;
  the recommended set has a Use these button. The "Where tenons meet" table moved here.
- **Hung girts** (P13): the cut sheet words each side girt end by its role (hung, rising, tilt,
  loose) with the relief for the rig, and lists the loose tenons; `makeBuildPayload()` sends
  `building.sidegirts` so the build viewer shows the girts hung during the raises.
- **IPB tab** (`ipbtab.js`, `src/ipb/`): parts breakdowns of everything that isn't all wood, each
  marked needed or not used for this design: steel tie splices, post collars or bases, sill anchor
  bolts, the quadrant and axle rigs, rig components, post hinges, frame-tilt brackets, snatch block
  and winch mount, assembly carts, girt shores, the rack-and-pinion rig. Sub-assembly IPBs as
  sub-tabs with breadcrumbs, shared parts listed once, no prices, purchased items flagged with an
  All / Made / Purchased filter. `build.py` bundles `src/ipb/` as `IPB_SRC`; each page runs in a
  frame (three.js r128 and OrbitControls from the CDN).
- **Post-foot lowering** (`raise.js`, P15): the rig's own or the rack-and-pinion rig (`S.lowgear`),
  sent to the build viewer as `building.lowgear`.

## Steel only as a last resort, and the raise (2026-12-27, P16)

- **No scarf joints** anywhere (the scarf switches are gone). A tie too long for the timber is cut over a
  post standing under it: the post runs up to the tie's top and each piece is tenoned and pegged into it
  (`tiesplice.js`, `m.tpb`).
- **No steel by default.** Collars are off and have no switch; posts on concrete are "not held yet" until
  the steel post base fix is accepted (`S.slabbase`). Designs saved before P16 open with their steel undone
  and offered back as fixes (`S.p16` marks newer files).
- **Design fixes, joints and steel** (`steelfix.js`): every joint failing or at its limit (⚠ 90–100%) lists
  wood fixes first with the rating each gives (four pegs in two rows, `jcLen4`; a wedged through tenon; the
  timber it enters one size up), then a steel option every time (straps across the joint, `jcStrap`, or the
  steel splice for tie pieces). Fixes combine (`S.jfix` "kind=pegs4+…"). A bent whose raise needs its tie
  joined by steel (framed tilted, or a tie butted over a door post) is offered the splice for that bent
  (`S.tiesteel`). Nothing changes until a fix is accepted; accepted ones are listed with Remove, worded on
  the cut sheet, priced under Steel (with `S.pbase` per post base), drawn in the IPB tab and, for straps,
  in 3D (`jstrap`, `jbolt`).
- **Build link:** each bent's `tiejoin` (`steel` or `butt`), `building.collars`, and a `joint` flag
  (`tight` or `fail`, with its text) on the members of joints at their limit or failing.

## Steel tap removal, Roof done gate, 3″ tenon fix, Show buttons (2026-12-28, P18–P21)

- **P18** (`removals.js`, `steelfix.js` `sfRemoveByPiece`): in "Remove by tapping", tapping a steel piece
  (splice plate, strap, strap bolt) takes off the whole Design fix it came from (that bent's splice, the
  straps on every joint of that kind); the fix is offered again and the status line says what came off.
- **P19** (`roofdone.js`): when the Assembly puzzle or package button is held for "Roof done", the reason
  shows beside the button, and the designer opens the Design tab and the Roof section at the Roof done
  button. A Design fix that changes a roof size says it will need Roof done again.
- **P20** (`jointcheck.js`, `steelfix.js`): for a joint that doesn't pull apart (no end pulling more than
  half of what one ¾″ peg carries; not braces or girts), Design fixes offers a 3″ tenon with a ¾″ peg
  (`short3`) where the 4″ fails and the 3″ passes. Only wood fixes that pass get a button; steel is shown
  when it passes, with a note when the problem isn't the pull.
- **P21** (`showjoint.js`): Show buttons on the joint check, Design fixes and "Where tenons meet" rows.
  One tap opens the 3D view at the top of the window, aims and zooms at the joint (the worst place first;
  Next steps through the rest) and flashes it red, or yellow at its limit, until the view is tapped or
  Done; Back to list returns to the row.

## Roof done kept, taller post at tie butts, foundation in the site view (2026-12-29, P22–P23)

- **P22** (`roofdone.js`): `S.roofdone` is in the defaults, so a design file keeps its Roof done mark when
  it is opened (before, it was dropped on every open and the Assembly puzzle button stayed blocked).
  Where tie pieces butt over a post that runs only to the tie's top (P16) and the joint audit finds too
  little wood above the mortises, Design fixes offers "Let the post under each tie butt run N″ above the
  tie (wood)" (`S.tpbup`, inches; `tiesplice.js`, `designfix.js`).
- **P23** (`site3d.js`): with a foundation, the site view stands the garage on it: the siding starts at
  the sill, the sill shows on the walls, and the foundation walls show above the ground in front in poured
  concrete (`--s-found`, form-board lines every 8″, form-tie dots; a canvas texture), with the gaps at the
  doors. The garage doors run down to the slab, the door post casing between them too, and the driveway
  sits at the front grade.
- **P24** (`site3d.js`): the garage end's siding is built around the door openings (beside them, the
  door post casing between them down to the slab, and the gable above the headers), so nothing crosses a
  doorway; each door is drawn slab to header in four even panels.
- **P25** (`designfix.js`, `steelfix.js`, `styles.css`): the Design fixes heading shows the state with a count
  badge: green when there is nothing to fix, yellow when every listed flaw has a fix button, red when any has
  no fix in the app. Failing joints in the steel group now count toward the total.
- **P26** (`autofix.js`, new): **Auto fix** under the Design fixes heading when it's yellow or red. Works through
  the list one fix at a time, wood first (3″ tenon, four pegs, through tenon, more wood past the joint, one size
  up for that member, bigger sizes, Fix structural issues, restore, a stronger species) and steel last; never
  scarfs; leaves passing joints at 90–100% alone. A fix is kept only if the design comes out better (a first
  size step or steel the raise needs gets a few tries' grace). Shows a numbered report (wood/steel); the whole
  run is one Undo. The tie-beam scarf button is gone from Design fixes; Undo now re-runs the joint check.
