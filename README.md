# Clicker

A Windows auto-clicker with profiles, a start/stop hotkey, click recording, and two ways to keep clicking while you look at something else.

## Download and install

1. Download `clicker-<version>.zip` from the [latest release](../../releases/latest).
2. Unzip it anywhere, for example your Documents folder.
3. Run `clicker\clicker.exe`.

There's no installer, and nothing else to install. Windows 10 or 11 (64-bit) is needed.

Windows may warn that the app is from an unknown publisher the first time you run it. Choose **More info**, then **Run anyway**.

**Updating:** download the new zip and unzip it over the old folder, or into a new one. Your profiles and settings are kept, because they're stored in `%APPDATA%\Clicker`, not in the app folder.

**Uninstalling:** delete the folder. To remove your profiles too, delete `%APPDATA%\Clicker`.

## Quick start

1. Set the **click interval** (how often to click) and the **hold duration** (how long each click is held down).
2. Optionally turn on the **fixed screen position** and use **Pick**: move the mouse over the spot within 3 seconds.
3. Press **F6** (or click **Start**) to start clicking. Press **F6** again to stop.

## Features

### Clicking
- **Click interval** in milliseconds, measured from the start of one click to the start of the next.
- **Hold duration**: how long each click is held, in milliseconds.
- **Jitter** (± ms): varies each interval by a random amount up to this much, so the clicks aren't evenly spaced. 0 turns it off.
- **Max clicks**: stops after this many clicks. 0 runs until you stop it.
- **Start delay**, to give you time to get the target window ready.
- **Fixed screen position**: clicks one spot instead of wherever the mouse is. **Pick** captures the mouse position after 3 seconds.
- **Nudge the cursor before each click**: moves the pointer 1 pixel and back first, for apps that only react to a click after the mouse hovers.

### Start/stop hotkey
- **F6** starts and stops clicking from any app. Change it with **Set hotkey**, which takes a keyboard key or the middle, back or forward mouse button.
- One hotkey is shared by all profiles.
- The key press still reaches the app you're in, so if you pick the Forward mouse button, it also goes forward in a browser.
- The mouse button is always released when you stop.

### Profiles
- The list on the left holds named sets of options. Create, rename, duplicate, delete and reorder them. To reorder, drag the handle, or use **Move up** / **Move down** in a profile's menu.
- Drag the divider to resize the list. Double-click it to reset.
- Changes save automatically.
- Only the selected profile can run. If you pick another one while it runs, Clicker asks before stopping it.

### Record clicks (F7)
Press **F7**, click the way you want, then press **F7** again. Clicker works out the typical hold time, the typical gap between clicks, and whether every click was in the same spot (within 10 pixels). It then creates a new "Recorded HH:MM" profile set to repeat that pattern.

### How to click
Each profile uses one of three modes.

**Normal:** clicks with your real mouse, so leave the mouse alone while it runs.

**Watch a window:** watch a video or read an article while Clicker clicks a game or app underneath it.
- Turn on the fixed screen position and pick the spot to click in the game or app.
- Pick the window you want to watch, and place it where you like. While clicking runs, it stays on top and lets the clicks pass through to the app below.
- You can look at the watched window, but your mouse and keyboard belong to the clicked app while it runs. Press the hotkey to stop.
- When clicking stops, the watched window goes back to normal. If Clicker closes unexpectedly, it puts the window back the next time it starts.
- **Show a preview of the clicked app** (on by default): a small live view of the clicked app, with the click count. Choose one of eight places around the screen from the grid. If the preview would cover the click spot, it moves somewhere else.
- **Keys kept from the clicked app**: while watching, the keys on this list never reach the clicked app. Each profile has its own list.
  - **Print Screen** is on the list to start with. It copies the whole screen to the clipboard. Paste it wherever you like.
  - For other keys you add, the watched window gets the focus for a moment, the key is pressed there, and the focus goes back to the game. For example, Up, Down, Page Up and Page Down can scroll a web page, and Space or the arrow keys work in YouTube. A held key counts as one press.
  - **Add key** waits for you to press the key, and Esc cancels. Remove a key with its ×.
  - Your start/stop hotkey and F7 can't be added, so they keep working.

**Virtual mouse:** clicks inside one chosen window while you keep using your own mouse and keyboard. Clicker never moves your cursor or takes focus.
- **Pick window** captures the window and the spot under the mouse after 3 seconds.
- It keeps working if the window moves or is covered, and on scaled displays.
- A second pointer shows the spot while the window is visible. It doesn't get in the way of your own clicks.
- Clicking stops with the reason if the window is closed, minimized, hidden, blocked by a dialog, or running as administrator.
- Many apps, including most games, ignore these clicks (see Limits below). If yours does, use **Watch a window** instead.

### While clicking
- **Always on top when active**: keeps Clicker above other windows while a profile is counting down or clicking. It isn't available while watching a window with the preview on.
- **Show overlay when active** (on by default): a small "Clicker ▶ profile name" label at the top centre of the screen, with the click count, while a profile counts down, clicks or records. It ignores the mouse and never takes focus. It shows over games in windowed or borderless fullscreen mode, but not in exclusive fullscreen.

## Limits
- **Apps running as administrator:** Windows blocks Clicker from clicking them, from keeping them on top in watch mode, or from keeping keys from them, unless Clicker also runs as administrator. Right-click `clicker.exe` and choose **Run as administrator**.
- **Scaled displays:** positions are in physical screen pixels. **Pick** is the easiest way to get the right numbers.
- **Virtual mouse:** apps that read the mouse directly, as many games do, ignore its clicks. Some other apps only react when **Hold duration** is 0. Some buttons ignore its clicks while another window covers them.
