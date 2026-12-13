# Twindesk setup page

One-click setup for the Twindesk switch: it reads this PC's screens and sends them, with the PC's
operating system and which side the other PC is on, to the switch over Web Bluetooth.

Press **Right Ctrl + S** on the switch's keyboard and the switch opens this page for you.
Needs Google Chrome or Microsoft Edge (on Linux, Chrome's "Experimental Web Platform features" flag).

## Mac

Chrome can't reach the switch on a Mac (macOS holds it as a keyboard), so a small menu-bar app does it:
it sends the Mac's screens to the switch at start and whenever they change. Install it in Terminal:

    curl -fsSL https://moemenmostafa.github.io/edge-km-setup/install.sh | sh

Or press **Right Ctrl + S** with the Mac active: the switch opens Terminal and types that command for you
(without Enter). Sources: `helper/mac/`, built by GitHub Actions on `helper-v*` tags.
