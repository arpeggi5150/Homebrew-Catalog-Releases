# Homebrew Search Catalog — Windows releases

Free download. Homebrew Search Catalog searches GitHub for homebrew games,
ROM hacks, ports, and demos for classic consoles, and keeps a list of the
ones you own or want. GitHub repository search is the only source it
searches. You review the results and save the ones you want. It only saves
names, links, and file names — it does not download games for you.

## Download

Pick the latest release on the right (Releases) and download its
`HomebrewCatalog-<version>-Setup.exe`, then run it. It installs to your
Programs folder and adds a Start Menu shortcut.

Your catalog, settings, and backups live separately in
`%LOCALAPPDATA%\HomebrewCatalog` and are never touched by the installer,
so installing a newer version over an older one keeps your list.

## What is in this repo

Built installers only. No source code lives here — the source is private.
Each release ships with a `SHA256SUMS.txt` so you can verify the download.

## Updates

From version 1.5.0, use **Update → Update now** in the app's top menu. One
click: the app checks this page's latest release, and if it is newer a
separate updater downloads only the files that changed, checks every file's
SHA-256, waits for the app to close, swaps the files in (keeping a backup of
the old ones) and starts the app again. Each release ships its
`update-manifest-windows.json` and a small archive of just the changed files.

You can still download the new installer from
https://github.com/arpeggi5150/Homebrew-Catalog-Releases/releases
and run it over the old install. Either way your catalog carries over.

## Silent install

For an install with no windows or questions, run the installer from a
command prompt:

    HomebrewCatalog-<version>-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART

Add `/TASKS="desktopicon"` for a desktop shortcut. A silent install does not
start the app.

## Mac and web

A macOS build (`HomebrewCatalog-<version>-macOS.zip`, holding
"Homebrew Search Catalog.app") is attached to releases built on the Mac. The
app also has a read-only web view of your catalog: **View → Open web view**
opens it in your browser on this computer only.

The public app does not include Notion syncing; that needs a private
setup. Your catalog stays on your own computer.

## Please read — use only what you have the rights to

Only catalog, download, patch, copy, or share files you are legally
entitled to access: your own lawful dumps and backups, homebrew and hacks
you own or that the creator has released for you to use, and
creator-authorized releases and patches. If you do not own a game and do
not have the creator's permission, do not use a copy of it. Apply patches
only to your own lawful dumps.

You are responsible for checking copyright, licenses, distribution
permission, and your local law before downloading, patching, copying, or
sharing anything. This app does not check that for you, does not grant
rights, does not provide legal advice, and does not verify that a file is
legal. Homebrew, hacks, and ports each have their own creators and
licenses — follow the creator's terms and do not redistribute work the
creator has not released for sharing. If you are unsure whether you have
the rights to a file, do not use it until you are sure.

The app is provided as-is, without a promise that its metadata, backups,
syncs, or compatibility notes are complete or error-free. Keep separate
backups of important data. Any use is at your own risk. This notice does
not replace legal advice and does not change your legal obligations.

**In short: only use what you have the rights to. If it is not yours and
not freely given by its creator, leave it alone.**

## Support

This is a small personal project, provided as-is. The installer shows
this same disclaimer during setup, before anything is installed.
