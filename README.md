# firefox-swipe-navigation

Safari-style back/forward swipes for Firefox on Linux, Windows, and macOS. The
page follows your fingers instead of Firefox's little arrow.

https://github.com/user-attachments/assets/b35baf37-fee2-41d5-a78b-b127e1ce5cc8

The two dots in the video show where the fingers are. That's a screencast
option and it's off by default.

No patched Firefox and no extension. It's two small files in the Firefox install
folder and one script in your home folder.

## Install

Linux and macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/steeb-k/firefox-swipe-navigation/main/get.sh | bash
```

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/steeb-k/firefox-swipe-navigation/main/get.ps1 | iex
```

Then quit Firefox completely and start it again.

Don't run these as root or admin. The script asks for sudo or UAC itself at the
one step that needs it. On macOS it doesn't need sudo at all, and using it
breaks Firefox updates (see [macOS](#macos)).

The script clones this repo to `~/.local/share/firefox-swipe-navigation` (or
`%LOCALAPPDATA%\firefox-swipe-navigation`), lists the Firefox installs it found,
and asks which ones to install into. Run the same line again to update.

Leave that folder where it is. Firefox loads `swipe-anim.js` straight out of it
every time a window opens. That also means you can edit the script and restart
Firefox to see the change, with no reinstall.

On Windows git is optional. Without it the script downloads a zip instead, and
an update stops if it would overwrite a file you changed.

If you'd rather read it before running it:

```sh
curl -fsSL https://raw.githubusercontent.com/steeb-k/firefox-swipe-navigation/main/get.sh -o get.sh
less get.sh
bash get.sh
```

```powershell
irm https://raw.githubusercontent.com/steeb-k/firefox-swipe-navigation/main/get.ps1 -OutFile get.ps1
notepad get.ps1
powershell -ExecutionPolicy Bypass -File .\get.ps1
```

### Doing it by hand

```sh
git clone https://github.com/steeb-k/firefox-swipe-navigation.git
cd firefox-swipe-navigation
sudo ./install.sh
```

```powershell
git clone https://github.com/steeb-k/firefox-swipe-navigation.git
cd firefox-swipe-navigation
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Clone it wherever you want, but don't move or delete it afterward.

With no arguments the installer shows what it found and lets you pick:

```
Detected Firefox installations:

  1) /usr/lib/firefox                     Firefox 152.0.4
  2) /usr/lib/firefox-developer-edition    Firefox 153.0    [already installed]

Select installation(s) to install [e.g. 1  or  1,3  or  all]:
```

To skip the prompt:

```sh
sudo ./install.sh /path/to/firefox /another/firefox   # specific installs
SWIPE_ASSUME_ALL=1 sudo ./install.sh                  # everything it finds
SWIPE_EXTRA_DIRS="/custom/path" sudo ./install.sh     # look in more places
./install.sh --list                                   # show, change nothing
./install.sh /Applications/Firefox.app                # macOS, no sudo
```

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 "C:\Program Files\Mozilla Firefox"
powershell -ExecutionPolicy Bypass -File .\install.ps1 -All
powershell -ExecutionPolicy Bypass -File .\install.ps1 -ExtraDirs "D:\firefox"
powershell -ExecutionPolicy Bypass -File .\install.ps1 -List
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Elevate    # ask UAC instead of reporting
```

`SWIPE_ASSUME_ALL` and `SWIPE_EXTRA_DIRS` work with the one-liners too, and
`SWIPE_HOME` changes where the clone goes.

About `-ExecutionPolicy Bypass`: Windows refuses to run `.ps1` files by default.
The flag allows it for that one command and doesn't change any setting on the
machine. The one-liner doesn't need it. If the policy is set by Group Policy,
the flag won't help and you'll have to talk to whoever manages the machine.

## Requirements

- Firefox 111 or newer. The installer won't touch anything older. I've tested
  152, 154, and 155. Versions between 111 and 152 should work but I haven't
  tried them.
- A trackpad that does two-finger horizontal swipes. On Windows that means a
  Precision Touchpad.
- Write access to the Firefox install folder, once. That's sudo on Linux, UAC on
  Windows (not needed for a per-user Firefox under `%LOCALAPPDATA%`), and
  neither on macOS.

If you installed a while ago and swiping stopped doing anything after Firefox
updated to 155, run the install line again. 155 stopped loading scripts from
`file:` URLs, so old installs fail without any visible error.

## macOS

- **Turn the gesture on.** In System Settings > Trackpad > More Gestures, set
  "Swipe between pages" to "Scroll left or right with two fingers" or "Swipe
  with two or three fingers". With the three-finger setting, or with it off,
  macOS never sends the swipe and you get an instant jump with no animation.
  You can check with `SwipeAnim.health(window).swipeGestureAvailable` in the
  Browser Console.
- **Don't use sudo.** `Firefox.app` already belongs to you. If the folders this
  creates end up owned by root, Firefox's updater fails on them and every
  future update breaks.
- **If the write is refused anyway**, it's App Management, not permissions. Turn
  your terminal on under System Settings > Privacy & Security > App Management,
  then quit and reopen the terminal.
- **Launch Firefox once before installing.** Changing an app that's still
  quarantined is how you get "Firefox is damaged and can't be opened". The
  installer refuses to touch a quarantined app.
- **The code signature will show as modified.** `codesign --verify` complains
  from then on. Firefox still runs fine. Don't re-sign it, because that breaks
  the updater.
- Firefox's own updates keep the install. `brew upgrade --cask firefox` replaces
  the whole app, so run the installer again after one.

## Uninstall

```sh
cd ~/.local/share/firefox-swipe-navigation   # or wherever you cloned it
sudo ./uninstall.sh                          # no sudo on macOS
```

```powershell
cd $env:LOCALAPPDATA\firefox-swipe-navigation
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

It lists the installs that have it, asks which to clean, and confirms first. It
takes the same paths and `SWIPE_ASSUME_ALL=1` as the installer.

The installer only writes `mozilla.cfg` and `defaults/pref/local-settings.js`.
If either already exists it saves a `.orig` copy first, and uninstalling puts
the original back.

To turn it off without uninstalling, set `widget.disable-swipe-tracker` to
`true` in `about:config`. That turns off Firefox's swipe navigation entirely.

## Settings

These are read live from `about:config`. They won't show up in a search until
you create them. Pick the type from the table, or set one from the Browser
Console:

```js
Services.prefs.setBoolPref("swipeAnim.fingerDots", true)
```

| Preference | Default | What it does |
| --- | --- | --- |
| `swipeAnim.parallax` | `0` | `0` keeps the page underneath still. `1` moves both pages together like a filmstrip. `0.15` to `0.3` is a subtle parallax. |
| `swipeAnim.dim` | `0.28` | How dark the page underneath gets. `0` turns it off. |
| `swipeAnim.shadow` | `true` | Edge shadow on the moving page. |
| `swipeAnim.commitMs` | `260` | How long the finishing animation takes after you let go. |
| `swipeAnim.fullTraverse` | `true` | Keeps `widget.swipe.pixel-size` equal to the window width. Firefox's default is narrower than most windows, and the page stops partway across. |
| `swipeAnim.positionalCommit` | `true` | Decides back vs. cancel by where you let go, not by speed. Without it, reversing direction mid-swipe makes the page jump. |
| `swipeAnim.staleFallback` | `true` | Use the arrows when the saved picture of the target page is known to be out of date. `false` animates anyway, and the scroll position may be wrong. |
| `swipeAnim.urlCheck` | `true` | Checks that the saved picture's URL matches the history entry before using it. |
| `swipeAnim.fingerDots` | `false` | Draws two dots that follow the swipe. For screencasts. |

## Troubleshooting

If nothing happens and `SwipeAnim` is undefined in the Browser Console
(`Ctrl+Shift+J`), the script never loaded. Look for `[swipe-anim]` lines in the
console. The usual cause is an old install on Firefox 155, and running the
install line again fixes it.

Otherwise, two helpers in the Browser Console:

```js
SwipeAnim.health(window)   // stuck state, caught errors, recent swipes
SwipeAnim.reset(window)    // clear state, keep the saved pictures
```

If you get Firefox's arrows instead of the animation, there was no usable
picture of the page you were swiping to. Either you haven't visited it this
session, it got pushed out of the cache, or it's out of date. `gestureLog` in
`health()` gives the reason for each swipe.

If that happens a lot, look at `SwipeAnim.stats(window).staleMarks`. A climbing
number means the last-second capture before a navigation keeps losing the race.
Setting `swipeAnim.staleFallback` to `false` gets the animation back, at the
cost of a sometimes-wrong scroll position.

## How it works

Firefox already tracks the two-finger swipe continuously. It just uses that to
slide an arrow. The arrow code is `gHistorySwipeAnimation`, plain JavaScript on
the browser window, so it can be swapped out at runtime.

- `defaults/pref/local-settings.js` points Firefox at `mozilla.cfg` (autoconfig,
  the supported way to run privileged script at startup).
- `mozilla.cfg` loads `swipe-anim.js` into each window through a `resource:`
  mapping onto the clone folder.
- `swipe-anim.js` replaces the four `gHistorySwipeAnimation` entry points.

Pictures of pages come from `drawSnapshot()`. They're taken when a page finishes
loading, when you leave it, when you switch to a tab, and at the start of every
swipe. They're cached per tab and keyed by history entry, so one tab never shows
another tab's page.

Back slides the current page off the previous one. Forward slides the next page
in over the current one. The page underneath is dimmed and the moving one gets a
shadow.

## Limitations

- Each platform has been tested on one machine: Linux, Windows 11 ARM64 with a
  Precision Touchpad at 1.25x scaling, and an M2 MacBook Pro on macOS 26 with
  the built-in trackpad. External displays, a Magic Mouse, touchscreens, and
  older macOS versions are untested.
- A regular wheel mouse never produces a swipe.
- The cache holds 4 pages per tab and 24 per window. Swiping further back than
  that gives you the arrows.
- Only the tab you're looking at gets captured, so pages a background tab loaded
  have no picture.
- The pictures are static. Video and anything that changed since the capture
  won't be live during the swipe.
- After a window resize, an older picture is cropped, not stretched, so you may
  see a filled strip along one edge.
- Your package manager doesn't own the installed files, so they survive Firefox
  upgrades. Check that swiping still works after a major version.

## License

MPL-2.0
