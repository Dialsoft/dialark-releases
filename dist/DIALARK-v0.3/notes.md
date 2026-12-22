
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

