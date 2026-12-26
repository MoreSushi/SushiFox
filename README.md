# SushiFox
My personal Firefox setup based on [Downtown UI](https://github.com/oviung/DownToneUI-Firefox) with custom CSS, Sidebery layout, extensions, and UI tweaks.

![Preview of my Firefox](https://github.com/MoreSushi/SushiFox/blob/091450564a0d6a73503f964d9f55e5527c5eef45/Demo/demo.gif)

# Installation

### Requirements

* Firefox **162 or newer**
* Sidebery - [Addon page](https://addons.mozilla.org/firefox/addon/sidebery/) | [Github Release](https://github.com/mbnuqw/sidebery/releases)


### 1 — Enable Custom CSS Support

- Disable vertical tabs if they are enabled
- Go to `about:config` (in the URL bar) and set:

```
widget.windows.mica.popups → 0 (Windows only)
widget.gtk.ignore-bogus-leave-notify → 1 (Linux only)
toolkit.legacyUserProfileCustomizations.stylesheets → true
sidebar.revamp → false
```

### 2 — Copy Chrome Folder

* Go to `about:profiles`
* Find **"This is the profile in use"**
* Click **Open Folder** for "Root Directory"
* Paste the SushiFox **chrome** folder inside
* Restart Firefox

### 3 — Import Sidebery Config

* Open Sidebery → **Settings**
* Scroll down to help → **Import adddon data**
* Import `sidebery.json`

# Credits

* **[Firefox Downtown UI](https://github.com/oviung/DownToneUI-Firefox)** — Base theme with modified colors and details
* **[potatofox](https://codeberg.org/da157/potatofox)** — Icons and small code parts
* **[Win11 25H2 Monochrome Theme (Komorebi WM)](https://youtu.be/d1PvD31yQhc)** — Color palette inspiration
