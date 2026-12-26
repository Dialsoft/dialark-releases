# DIALARK release notes

> Brick Storm: a real-time ANSI brick-breaker game with power-ups and high scores
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALARK\DIALARK.RLN.

## v0.5.3 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALARK now places the cursor again before a line gets that
  long.

Nothing else has changed. Your settings and data stay as they are.

## v0.5.2 (2026-12-26) Settings screen opens

> The settings screen no longer locks up the sysop who opens it

Fixed
- **S** (settings) locked up the channel: the screen never came and no key
  was taken any more. The BBS locks the keyboard until such a screen has
  been sent, and DIALARK forgot to send it. Every version up to 0.5.1
  has this fault.
- DIALARK looked for the settings screen in whichever message file the BBS had
  used last. It now selects its own first.
- Keys typed right after S no longer act on the game behind the settings
  screen.

Nothing else has changed. Your settings and data stay as they are.

## v0.5.1 (2026-12-25) Music and sound

> Five original tunes and 13 sound effects

New
- **Music**: a title tune, three tunes that change with the levels, one for
  winning and one for game over. A drum joins in on your last paddle and for
  the last few bricks.
- **Sound effects** for bricks, steel, bombs, the paddle, capsules, zappers
  and lost paddles. In stereo they come from where the ball is.
- DialComm and SyncTERM play everything; they are asked when a caller enters.
  In other programs, N on the title screen turns on ANSI music.
- **N** switches between music and effects, effects only, and off. Each
  caller's choice is kept for next time, in DIALARK\DIALARK.SND.
- New settings: Sound, New callers hear, Music volume, Effects volume. They
  take effect at once, also for callers who are playing.

Changed
- DIALARK.MSG has a new layout. Setup merges your edits into it, as always.

## v0.4.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 0.4.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **It notices a running BBS**, waits until you have shut it down, and never replaces files under it. That also holds for a silent installation (`/S`).
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALARK folder records what Setup did.
- The module itself has not changed.

## v0.3 (2026-12-22) Settings screen and Beep fixes

> Install this before turning Beep on or opening the settings screen: v0.2 could stop the BBS or shift settings there

Fixed
- With Beep set to YES, losing a paddle could stop the whole BBS. The beep was
  sent from read-only memory, and the BBS writes into the text it sends. Beep
  is NO unless you changed it.
- The settings screen: four one-digit boxes (Paddles, Most paddles, Paddle
  step, Most balls) were too narrow for the BBS to accept as boxes, so every
  value after them landed in the wrong place and Exit could be out of reach.
  They are two wide now.
- The settings screen also overwrote information the BBS needs to lay out its
  boxes. The screen is now cleared at the right moment.
- A key pressed at the very moment a caller hung up or left could reach memory
  that had just been released. Each channel now keeps its memory.
- The MDF said the game uses one Btrieve file. It uses none.

New
- If the settings screen and the game's list of settings ever disagree, the
  screen stays closed, says so, and writes ARK FSD SCREEN OFF to the audit
  trail. Nothing is changed.
- On upgrades, one of your edited texts is replaced by the new one if its
  %s or %d codes don't fit this release, because that could stop the BBS. The
  old file stays in DIALARK\BACKUP.

Changed
- Settings-screen templates are now marked as such in DIALARK.MSG (LEVEL99, as
  the v10 Developer's Guide asks), so the CNF text editor can't damage them.
  This changes the option numbering (MSG layout 2): install the MSG that comes
  with this release. Setup.exe does that for you and keeps your own settings.
- Every build now checks the source against the rules of the v10 Server
  Developer's Guide and the GSBL Programmer's Guide that led to these fixes,
  and the stand-in BBS used for testing enforces them too.

## v0.2 (2026-12-21) North American English

Changed
- All text now uses North American English spelling: settings
  screen, DIALARK.MSG option prompts, in-game screens, install guide,
  release notes and source comments (color, center, behavior...).
- No gameplay or option changes. Upgrading keeps your settings,
  levels and high scores (the installer merges DIALARK.MSG as usual).

## v0.1 (2026-12-21) First release

New
- Brick Storm, a real-time ANSI brick-breaker door for The Major BBS v10:
  paddle, ball, 16 original levels, colored, steel, titan, wall and
  bomb bricks.
- Nine power-up capsules: Wide paddle, Slow ball, Glue, Multi-ball,
  Zappers, Extra paddle, Fireball, and the bad Narrow and Fast.
- Smooth play over telnet: half-block graphics, only the changed parts
  of the screen are sent, never more than the caller's line can take.
- Title screen with a big block-letter title, menu and top players;
  all-time and this-month high score tables; how-to-play screen.
- Sysop settings screen (S on the title screen) with 44 options: paddles,
  speeds, paddle mode, every power-up, scores, theme, frame style, title,
  time limit, idle pause, starting level choice, key to play.
- Your own levels in DIALARK\DIALARK.LVL (checked line by line; falls
  back to the built-in levels if anything is wrong).
- Pages held off during a game; games pause by themselves when the
  caller stops pressing keys.
- Fail-safe start: a mismatched DIALARK.MSG, bad data folder, broken
  level file or damaged score file never stops the BBS.
- Setup.exe installer with uninstaller, or a plain zip.
