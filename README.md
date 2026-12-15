UnStuckNuker

A lightweight Windows 10/11 utility for killing frozen fullscreen games and unresponsive apps without fighting Task Manager — styled with a classic Windows 7 Aero Glass look.
When a game locks up in exclusive fullscreen and traps Alt+Tab or Ctrl+Shift+Esc behind the frozen screen, UnStuckNuker lets you force-close the active window with a single hotkey, automatically catch hung apps in the background, and relaunch them if you want.

Features

• Blind Hotkeys: Force-close whatever window is currently focused (Ctrl+Shift+X) or wipe all frozen windows at once (Ctrl+Shift+A) without opening any UI.
• Auto-Watchdog: Watches for windows that stop responding for ~5 seconds and terminates them automatically.
• Auto-Restart (R): Optionally relaunches apps right after they get terminated so you don't have to reopen them yourself.
• App Protection & System Whitelist: Lock specific apps (S or Ctrl+P) so they can't be killed by accident. Core Windows processes (explorer, dwm, csrss, svchost, etc.) are blocked from ever being targeted.
• Cancel Countdown: Manual kills show a 1.5-second cancel bar (Esc or click to abort) in case you misclick.
• Admin Once (No UAC): Lets you grant admin permissions once via Task Scheduler so future launches and startup runs don't nag you with UAC popups.
• Recovery Logs (L): Keeps a simple timestamped log (%AppData%\UnStuckNuker\nuke_log.txt) of what got terminated and when.

Install

1. Grab UnStuckNuker.exe from the Releases page.
2. Run it — it copies itself into %LocalAppData%\Programs\UnStuckNuker and adds a shortcut to your Start Menu.
3. Press F1 (or click ? GUIDE) if you want to toggle Watchdog, Auto-Restart, Admin Once, or Run at Boot.

Controls


Key / Shortcut	What it does
Ctrl + Shift + K
	Show or hide the overlay
Ctrl + Shift + X
	Kill the currently focused window immediately
Ctrl + Shift + A
	Kill all unresponsive windows
Enter / Click
	Start 1.5s countdown to kill selected app (press Enter again for instant)
Esc
	Cancel countdown or hide to system tray
S / Ctrl + P
	Protect or unprotect the selected app
R
	Toggle Auto-Restart
W
	Toggle 5s Auto-Watchdog
Space
	Arm or Disarm the nuker
L
	Open the recovery log file
F1
	Open Setup & Guide


License

Freeware — All rights reserved. Free to download and use; see License for details.
