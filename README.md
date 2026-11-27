# GrrrDog 360TM

GrrrDog 360TM is a Windows title manager for Xbox 360 libraries and FTP-enabled consoles. Browse and identify titles, plan transfers, and manage title folders on your console.

## Install

Download [GrrrDog-360TM-Setup.exe](./GrrrDog-360TM-Setup.exe) and run it on Windows 10 version 1809 or later, or Windows 11. The installer installs for the current user and creates a Start menu shortcut. The installer is unsigned, so Windows SmartScreen may show a warning.

On first launch, choose an existing PC library folder. An FTP destination can also be configured, or skipped until later. No game files or third-party title database are included.

## Library and identification

- Scan a collection of eight-character hexadecimal title-ID folders, including folders under an `XBLA` subfolder.
- Search and sort titles; view sizes in decimal MB and export the visible list as CSV or text.
- Identify titles using an optional CSV or tab-separated list with `title_id` and `title_name` columns, package headers, and online matches. Names and genres can be incomplete or ambiguous; related online matches are marked for review.
- Online lookups download the public [x360db index](https://github.com/xenia-manager/x360db) during scans. The collection and FTP credentials are not sent, though the host can see your IP address.

Scanning does not move, rename, or modify your game files.

## FTP transfers

Enter the console's FTP host, port, username, password, and an existing destination directory, then select titles to upload. Before sending, the app calculates selected transfer size and local disk allocation. It can check destination free space on supported Xbox FTP servers and estimate projected free space; leave extra room because these are estimates.

Existing destination title folders are skipped, not overwritten. If a transfer fails or is cancelled, inspect and remove any partial destination folder before retrying. The app can also monitor matching files for transfers started elsewhere; this is an estimate, not verification of the transfer.

Save named FTP destinations for later use. Passwords are protected for the current Windows account. FTP itself is **unencrypted**, including passwords and game data, so use a trusted network.

Connecting can create and select `gamelist_xbox360.csv` from title-ID folders directly inside the configured destination. In the installed app it is normally stored in `%LOCALAPPDATA%\Programs\GrrrDog 360TM`. Later connections merge newly found titles without removing existing entries. Unknown names remain blank.

## Manage the destination

Use the Destination tab to list title folders, view their sizes and selected-size totals, copy them back to the PC, or permanently delete them after confirmation. A title-ID folder may also contain saves, DLC, and updates.

The configured Peer Pressure dashboard is marked **DO NOT DELETE MAIN DASHBOARD**. Deletion is blocked if the dashboard configuration cannot be verified or the selected folder contains or belongs to the dashboard directory. This protection currently requires the Peer Pressure configuration on `Hdd1`. Always review selections before deleting.

Copies are downloaded before replacing existing local folders; the previous folder is retained as a uniquely named `.grrrdog-backup` folder. Failed or cancelled downloads may leave a `.partial` folder. File sizes are checked, but contents are not verified.

## Settings and limitations

Settings and saved destinations are stored under `%APPDATA%\Xbox360TitleInventory`. Uninstalling leaves settings and game files untouched. Destination listing and monitoring require a server that provides Unix-style detailed FTP listings; free-space reporting requires `SITE STORAGEINFO` support and a destination starting with the drive name.

This installer was built with the non-commercial edition of Inno Setup; commercial use may require an Inno Setup license.
