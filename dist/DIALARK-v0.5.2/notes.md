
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

