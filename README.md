<p align="center"><img src="logo.png" width="160" alt="Re-mote's logo: a remote drawn with a pen"></p>

# Re-mote Launcher

A small free helper for **Re-mote**, the universal remote for iPhone and iPad. Install it on a Google TV,
Android TV or Fire TV box, and Re-mote can:

- open the box's built-in apps from Quick Launch,
- show what's playing (title, artwork and progress) in Now Playing, with play, pause, skip and seek,
- turn the box off on time with the Sleep Timer, even while something is playing,
- move a pointer on the TV with the iPhone's touchpad, to tap, scroll and drag in apps that ignore a remote.

Re-mote works without it; Re-mote Launcher only adds these.

## Install

On the box, open the **Downloader** app and enter:

```
https://github.com/ndks2555vn-sudo/Re-mote-Launcher/releases/latest/download/RemoteLauncher.apk
```

That link always gets the newest version. You can also download `RemoteLauncher.apk` from
[Releases](https://github.com/ndks2555vn-sudo/Re-mote-Launcher/releases/latest) and install it from
a USB drive.

Then open **Re-mote Launcher** once from the box's app list. While its screen is open, Re-mote on
your iPhone connects to it. Each row says **On** or **Set Up**; choose one to see its steps:

- **Now Playing** lets it read what apps share with the system for their own playback controls. It
  never reads your notifications.
- **Sleep Timer** lets the Sleep Timer turn the box off. That's all it can do.
- **Re-mote Helper** (optional) is for the pointer, and for TVs and boxes that are missing those
  settings. It's an accessibility service that sees which app is open, turns the screen off for the
  Sleep Timer (Android 9 and later), takes a picture of the screen for Now Playing (Android 11 and
  later) and taps where you point with Re-mote (Android 7 and later). It can't read text or see what
  you type, and only presses where you point.

With ADB debugging on for the box in Re-mote, Re-mote allows the first two by itself.

## Updates

Re-mote Launcher checks this page for a newer version at most twice a day. When there is one, its
screen shows **Update**, and Re-mote's Now Playing shows a note with a button that opens it. Android
asks you to confirm each install (and, the first time, to let Re-mote Launcher install apps). From
version 2.0 on, Re-mote can start the update from your iPhone, and Android 12 and later mostly don't
ask again.

Version 1.4 is the first that can update itself. If an earlier version is installed, uninstall it
before installing 1.4; after that, every update installs over the last one.

## Privacy

Re-mote Launcher only talks to Re-mote on your home Wi-Fi, and only answers the iPhones Re-mote set
up with a key. It sends nothing anywhere else; the only thing it fetches from the internet is the
update check on this page.

The full [privacy policy](PRIVACY.md) and the [terms of use](TERMS.md) cover Re-mote and Re-mote Launcher.

## Questions

See the [support page](SUPPORT.md), or write to [bassettony95@gmail.com](mailto:bassettony95@gmail.com).
