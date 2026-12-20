# Cofferly

Your clipboard's coffer: a free clipboard manager for macOS 26 that keeps everything you copy
encrypted, on your Mac only. Touch ID locking, a separate vault for passwords and tokens, and
Paste Without Personal Info for sharing text safely. No network access, unless you turn on the
optional AI or automatic update checks (see below).

## Install

With [Homebrew](https://brew.sh):

```bash
brew install --cask iosswiftdev/cofferly/cofferly
```

Or download `Cofferly-<version>.zip` from [Releases](https://github.com/iosswiftdev/homebrew-cofferly/releases),
open it and drag Cofferly to Applications.

Requires macOS 26 (Tahoe) or later. Cofferly is signed with Developer ID and notarized by Apple.

## Privacy and the optional AI

- What you copy never leaves your Mac.
- With Settings › AI off (the default) and update checks off, Cofferly makes no network connections at all.
- **Check for updates automatically** (Settings › General, off until you answer): Cofferly asks this
  repository once a day whether there's a new version, and sends nothing about your Mac. An update
  is downloaded and installed only when you choose Install and Relaunch, and only if it's signed
  with Cofferly's update key. **Check for Updates…** in the menu bar asks once, whenever you choose it.
- Turning on **Find personal info with AI** (Settings › AI) downloads its model once (about 12 MB,
  from Hugging Face) and lets Desert Ant Labs count the Macs that use it: a random ID and how often
  it ran, never anything you copied.
- The **Apple Intelligence** extra check runs on your Mac: nothing is sent or downloaded.

## Update

From 0.5.0, Cofferly can update itself: Check for Updates… in its menu bar menu, then Install and
Relaunch. With Homebrew:

```bash
brew upgrade --cask cofferly
```

## Uninstall

**Easiest (0.2.0 and later):** open Cofferly's Settings › Security › **Uninstall Cofferly…** and
confirm with Touch ID or your Mac password. It removes Cofferly and what it stored on this Mac:
history, settings, caches and its keys in the Keychain (which removing the app alone can't
reach), then moves the app to the Trash. Your backups and history copies aren't touched.
Installed with Homebrew, it shows the one command that finishes the job:
`brew uninstall --cask cofferly`. Want to keep your history? Make a backup first in
Settings › History › **Back Up…**.

Or by hand, as below. That way Cofferly's keys stay in your Keychain: **Uninstall Cofferly…**
above is what removes them. Settings › Security › **Erase History and Start Over** isn't an
uninstall: it erases your history and the keys that opened it, keeps your settings, and makes
new keys for a new, empty history. Backups you made before it can then be restored only on
another Mac.

Copies of your history that Cofferly kept before removing items no key can open (0.5.4 and
later) aren't erased by Uninstall or Start Over: they stay in Application Support › Cofferly
History Copies until you move them to the Trash.

**Installed with Homebrew:**

```bash
brew uninstall --cask cofferly
```

This keeps your history and settings in case you come back. To remove those too:

```bash
brew uninstall --cask --zap cofferly
```

**Downloaded by hand:**

1. Quit Cofferly: menu bar icon › Quit Cofferly.
2. Drag Cofferly from Applications to the Trash.
3. Optionally remove your history and settings:
   - `~/Library/Application Support/Cofferly`
   - `~/Library/Preferences/app.cofferly.macos.cofferly.plist`
   - `~/Library/Application Support/Cofferly History Copies` (0.5.4 and later, if Cofferly kept
     copies of your history): move it to the Trash if you don't want them

**Afterwards**, if you like: remove Cofferly from System Settings › Privacy & Security ›
Accessibility (select it, then −). If "Open at login" was on, its Login Items entry usually
disappears by itself once the app is gone.

## About

Cofferly is free to download and use; its source code is not public. This repository holds only
the Homebrew cask and the downloads.

The optional on-device AI in Paste Without Personal Info is powered by
[Desert Ant Labs](https://desertant.com).
