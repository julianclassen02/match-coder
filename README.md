# Match Coder

Light video analysis tool. Open a match video from your computer, code it with hotkeys, play clips back, and draw on freeze-frames to export JPGs for presentations.

**Live:** https://julianclassen02.github.io/match-coder/

- Video plays from your own computer. Nothing is uploaded.
- Coding, clips and drawings are saved in your browser, per video file. Open the same file again to carry on.
- Use **••• → Back up session** to keep a copy or move to another computer.
- Press **?** in the app for all keyboard shortcuts.

Works best in Chrome.

## Two workflows

The top bar switches between two apps that share the same saved games and presentations:

- **Live match**: team-level coding while the match is played, then a fast half-time presentation. Sub-tabs: **Code**, **Present** and **Completed matches**.
- **Post-match**: detailed coding of a full video. Sub-tabs: **Code**, **Present** and **Stats**. Opening a video and **Edit hotkeys** live here only.

## Draw mode

Press **D** on a paused frame. The video fills the screen with effects on the left and settings on the right. **Esc** goes back (unsaved work is kept as a draft in Frames), **Save** stores it in Frames, **Save JPG** downloads it.

- **Calibrate (P):** click a point on the pitch diagram, then the same spot in the video. 4 or more points spread out. Set up for the main halfway camera.
- **Key (K):** keys the grass automatically so keyed effects go under the players. **+ Add colour** for grass still showing over an effect, **− Remove colour** for a kit that disappears.
- **Effects:** pass, run, dribble, curve, line, ring, spotlight, pointer, link, zone, area, offside line, measure, label. Each has colour, size, opacity, Keyed and 2D settings.

## Present mode

Switch to **Present** in the header to build a presentation instead of using Canva.

- **Slides:** title, bullet points, tactics board, and clips or drawn frames from any coded game (**+ Add slide → Clips and frames**). Drag slides in the list to reorder.
- **Tactics board:** formations for both teams, drag players, plus the same arrows, runs, zones and areas as draw mode. Add **phases** in the top bar: each phase is a step of the move, and presenting animates the players between them.
- **Clips** play in the slide and freeze on any drawn frame inside them, with the graphics fading in. Click or press → to carry on.
- **Presenting:** ▶ Present goes full screen. → / Space / click for the next step, ← back, B black screen, N presenter notes, Esc to stop.
- Clips from other games need their video file: you pick it once, and Chrome remembers it.
- **Live draw (press D, or pause a playing clip with Space):** telestrate in front of the room. On a clip it freezes the frame, keys the grass automatically so marks sit under the players, and uses a default "Cam 1" pitch (a wide camera on the halfway line). On a tactics board it draws on the current phase. A vertical bar on the side has Select, pass, **ball flight** (a 3D arc that leaves the ground, with its shadow on the grass), curved arrow, pointer, ring, player link, area and label, plus colour, undo, a trash can that clears everything, and a button to move the bar to the other side.
  - Like the draw page, each effect switches to Select once placed (the pointer stays on its tool), so you can drag it or its handles straight away. Delete or Backspace removes the selected effect.
  - The curved arrow follows the way you drag. The pointer is a flat marker placed where you click. Pointer and ball flight are never keyed under the players.
  - Keys: V A R U H C J X T pick the tools, Q colour, Ctrl+Z or right-click undo. **Space finishes live draw, wipes the marks and carries on with the clip. Esc (or D) wipes the marks and stays paused.** Nothing is saved. Link and area: click each point, then Enter or double-click to finish.
  - If the pitch lines do not sit on the real pitch, press **M** (GRID): drag sideways or scroll to turn the pitch around its centre spot to match a swinging camera, M again to finish. If the grass key misses, press **G** (GRAB) and click a patch of grass. **K** toggles marks under or over the players.
  - If the clip has a calibrated frame inside it, that calibration is used instead of Cam 1.

## Live match (half-time workflow)

Optimised for speed. The app always opens on **Post-match**. **Live match** opens on a faded screen with a **Start new session** button top left (the **Present** and **Completed matches** tabs work from there). Press it and a **Match details** pop-up asks for our team (from Club settings), the opponent (required), the competition, the date (today by default) and Home/Away. They then show as plain text along the top: teams on the left, the **Kick off** button and the clock side by side in the centre, and the competition, date, Home/Away and **Edit hotkeys** on the right. Click **Edit** next to the teams to change them. The button runs the match (**Kick off → Half-time → Start 2nd half → End game → Start next match**); after a match, **Start next match** returns to the blank New match screen.

- **Clock:** ending a half or the game asks for a second tap. A small **Resume** link under the clock brings it back if you ended one by mistake. The laptop stays awake while a half runs, and every press is saved as you go.
- **Us and them are separate.** Number keys `1 2 3…` are your team; `Q W E R…` are the opponent. Eight team-level events by default (Goal, Shot, Big chance, Corner, Free kick, Final third entry, Won ball, Lost ball). **Edit hotkeys** changes names, colours, before/after seconds and the kind of event. Ten is the maximum, and there is no player-level detail on purpose.
- **Completed matches:** every live match that has kicked off, with date, team, opponent, competition, home/away, goals for and against (counted from the Goal button), result and status. Click a heading to sort, click a row to reopen the match, and use ✕ at the end of the row to delete it (it asks first; clips already added to a video stay in that game). A new match can only be started once the current one has reached full time: the centre button then reads **Start next match**.
- **Leave session** (bottom right while a match is running): asks you to confirm. **Save and exit** keeps the match so far in **Completed matches**, marked **⚠ Not completed** (no result is shown), and returns to the blank New match screen. **Discard** deletes the match and everything coded in it. Cancel carries on.
- **Fixing mistakes:** `Backspace` (or the Undo button above the list) removes the last press; `←` / `→` move it 3 seconds; the last six presses also have their own nudge and remove buttons.
- **So far:** a live table of every event for us and them, with a last-10-minutes column. **Export events** downloads a CSV.
- **Video sync pops up by itself.** Confirm half-time and a window opens: **Choose video file…**, scrub to the referee's first whistle, press **Confirm kick-off**, and the events snap onto the footage as clips and the half-time deck is built. **Skip for now** closes it (a small "Sync the 1st-half video…" button stays at the bottom until it is done). Confirm full time and the same window opens for the 2nd half, with **Skip and end session**: the match is already in **Completed matches**, and Live match resets to the blank **New match** screen ready for the next kick-off. Most matches never need an immediate post-match workflow, so skipping is normal.
- **Half-time pack:** builds itself as soon as you confirm the first-half kick-off. It is deliberately small: a title slide, two empty **playlist** slides and one bullet-point slide. Nothing is pre-filled. Pick a playlist slide, choose a **Category** (any of your hotkeys) and **For us / Against us**, and it fills with that half's clips straight away. It always uses the game you just live-coded, plays with sound off and has no freeze frames, max clips, player, outcome or presenter notes. Add more playlists, title or bullet slides with **+ Add slide**. No stats slide here (see the to-do list).
- **Present** (Live match's half-time deck) is the simple version, then ▶ Present, where the coach can draw on the clips with Live draw (press `D`). The **Completed matches** list has a **Half-time deck** button on each row that jumps straight to that match's deck.
- The kick-off press is the zero point, so press it at the whistle. If you were a few seconds late, clips shift by that much; the before-times usually cover it.

## Move player (Draw and Live draw)
Pick **Move** (L) and drag a player to a new spot. He is lifted out of the frozen frame, the grass is patched where he stood, and he is scaled with depth if the pitch is calibrated (Live draw always is). Hold **Shift** while you grab him to leave a copy behind (also a tick-box in the effect panel). It needs the grass key, and turns it on automatically if it can. It works best on a player standing on grass: players touching each other can come out as one cut-out, and the patch is approximate near lines and shadows. Moved players are saved with the frame.

## Collapsing the bottom panel
The **▾** button at the end of the control row (or **B**) hides the timeline and hotkeys and leaves the video controls, so the video gets the space. It works in Focus mode too and is remembered.

## Managing past matches
Both apps have a **Completed matches** tab, and it is one list of every match: Live match opens it showing live sessions, Post-match opens it showing video games, and the toggle at the top right shows **All matches** together. Rows are not clickable; the buttons on each row take you to its **Playlists** (the clips), **Drawings** (the frames), **Presentations** and **Stats**, with a dash where none exist. Opening clips or drawings asks for the video file if the browser has lost it. Live match also has a **Stats** tab (live-coded matches that have a video, no add-to-presentation button).

The **✕** deletes a match and everything built from it, with nothing left behind: the coded events, clips, drawn frames and their images, stats, presentations made from it (or the slides that use it), the saved link to the video file, and the hidden for/against tags it created. Deleting a Live session removes the games synced to it as well. It asks first and says what goes. It can't be undone, so take a backup first if you might want it.

## Light and dark mode
**••• → Appearance** switches between **Auto** (follows the browser or laptop setting), **Light** and **Dark**. The choice is remembered in this browser. Slides, video and drawings look the same in both.

## First-run setup
The first time the app opens in a browser a single **Welcome to Match Coder** pop-up asks you to register (username and an optional password), your team (name, optional logo, colour), Light/Dark/Auto, and an optional auto-backup folder (Chrome only). It only shows once; everything in it (and the password) can be changed later in User settings, Appearance and Auto-backup in the ••• menu.

**Password:** if you set one, the app asks for your username and password every time the site opens. If you don't, it opens straight away. This is a simple lock on this browser only: the password is stored as a salted hash and nothing is sent anywhere, but the match data stays in the browser and is not encrypted, so it keeps casual users out rather than protecting against a determined one. There is no reset: clearing site data is the only way past a forgotten password (and deletes the saved matches unless you have a backup).

## User settings
**••• → User settings…** sets your username and job role (the role is kept here and shown nowhere; the username is added after the team name at the top left, like "FSV FRANKFURT · JULIAN CLASSEN"), the team name, a logo (top right of the header) and one colour. The name replaces "Match Coder" in the header, and the greys, accent and slide accents lean a few percent towards your colour. Upload a logo and the colour is picked from it automatically; only then can you change it by hand with **Choose colour** (greyed out until there is a logo). The colour also becomes the default colour for effects in Draw and Live draw; the other swatches are white, black, red, blue and yellow. Reset clears the team name and logo and puts back the standard dark grey, red and white. It is included in "Back up everything".

## Presentations: naming and export
- A new blank presentation has to be named: type the name and press **Enter** or **Save**.
- **Export video** next to Export PDF makes an MP4 (WebM in browsers without H.264) of the whole presentation: each slide, board phase or paused drawn frame stays on screen for the number of seconds in the box (3 by default). Keep the tab open while it records.

## Backup, tags, playlists, stats and export

- **Back up everything** (••• menu) saves every game, tag, presentation and saved picture to one JSON file. **Restore everything** loads it again on any computer. The app also asks the browser to keep its storage permanently, and reminds you after a week without a backup.
- **Auto-backup to a folder** (Chrome and Edge): pick a folder, for example one synced by OneDrive or Google Drive, and the app keeps `match-coder-backup.json` up to date there.
- **Tag next clips with** (under the timeline): team, player and outcome are added to every clip you code until you change or clear them. You can also edit them per clip in the clip details, and filter the clip list by them.
- **Playlist slides** are built from a filter (game, tags, team, player, outcome) and expand into one clip per match when presenting. **Match stats slides** show counts and a timeline.
- **Stats tab**: counts by event, per half and per player, plus a timeline per game. Set kick-off and half-time for exact halves.
- **Presenting**: clip slides show a countdown to the end of the clip.
- **Export**: **Export PDF** (Present tab) saves the whole presentation, with one page per board phase. **Export video** (clip details) records the clip with its telestrated frames as MP4 in Chrome (WebM elsewhere).
- **Templates**: Present, New, then pick a template (player meeting, block meetings, team meeting, opposition, training, pre- and post-match).

## Workflow

1. Drag the video into the video window, or click the window to pick it (dragging a new file in at any time switches games). The **Game details** dialog opens: your team, opponent, home/away, date, kick-off, second-half start, and both matchday lineups (paste `8 John Smith` lines or load a CSV/TXT). Tick *Save as our full squad* to reuse it with *Use saved squad* next time. Coding is blocked until both lineups are in. Click the game title in the header to reopen the dialog. The title becomes e.g. "Hemel (A) · 14 Dec".
2. **Code** with the hotkeys. Each hotkey can have a preset team and a list of outcome options (Edit hotkeys). For hotkeys without a team, the bar under the timeline sets which team they count for (Not set by default, reset for each game).
3. The clip you just coded is selected. Set its **player** and **outcome** in the clip panel on the right, or press **Shift+1-9** for the outcome.
4. **Stats** shows the tables and timeline per game, using that game's team names.
5. **Present**: add a stats slide, playlists (filtered by team, player and outcome from dropdowns), clips, telestrated frames and tactics boards, then present.

Backups (••• menu): *Back up everything* includes your club name and squad; *Back up this game only* includes its details and lineups.

**Focus mode (F):** full screen with the video as large as possible and only the controls, timeline and hotkey bar below it. Press F or Esc to leave. Shift+1-9 still sets the outcome of the last coded clip, and a toast confirms it.

**Board direction:** in the Board tab, *Attacking direction* turns the whole board (all phases, arrows and areas) round so it matches the clip. Default is our team attacking left to right.
