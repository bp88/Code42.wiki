## Introduction
Welcome to the Code42 Global Exclusions wiki!

Code42 maintains a page where they [recommend Cod42 console settings](https://support.code42.com/Administrator/Cloud/Planning_and_installing/Recommended_Code42_console_settings) which happens to include global exclusions for backups. Global exclusions allow an admin to exclude folders and/or files from being backed up in Code42 using regular expressions (regex). As of July 15, 2020, the regex they've posted has been condensed to really long one-liners that make use of regex groups. They've done this because there are performance gains when the Code42 client needs to interpret the regex. However, unless you live and breathe regex, this greatly decreases its readability and can make it harder to modify in the future.

The original goal of this wiki is to have a place where Code42 admins can better understand the global exclusions that are recommended by Code42. If you don't know anything about regex then this will hopefully allow you to understand things a bit better. Each section should have a table that represents the different terms in the big regex group that is being evaluated in the regex one-liners that Code42 has posted.

In the first column, "Regex", you will see the regex as taken from the original line.

In the second column, "Regex Explanation", you will see that regex broken down in more technical terms. For example, you may see ".*" written as "Repeat any character zero or more times" since that's what the regex actually means.

In the third column, "Plain English", the regex is broken down into plain english so you know what the goal of the regex is meant to match. If you see "...", it's meant to represent a wild card of any characters.

In the forth column, "Description", a short description of the origins of the path being excluded is provided. This is particularly important because no one is expected to know what each potential path represents especially across multiple OS platforms. I started documenting what I know and tried to search for as much as I could find and referenced the links where possible.

Hopefully after going through this wiki, you will have a better understanding of what global exclusions are. You may find that you do not agree with some of the files being excluded from backups and decide that additional modifications are needed in what is being excluded.

## All Platforms
------
### Java Regex
`(?i)^.*(\.class|-journal|\.Win386\.SWP|PM_HIBER\.BIN|SAVE2DSK\.BIN|SYSTEM\.DAT|TOSHIBER\.DAT|Thumbs\.db|USER\.DAT|\.bck|\.bkf|\.cdt|\.hdd|\.hds|\.icloud|\.ini|\.lrprev|\.manifest|\.mum|\.nib|\.nvram|\.ost|\.part|\.pvm|\.pvs|\.rbf|\.tib|\.tmp|\.upd|\.vdi|\.vfd|\.vhd|\.vhdx|\.vmc|\.vmdk|\.vmem|\.vmsd|\.vmsn|\.vmss|\.vmtm|\.vmwarevm|\.vmx|\.vmxf|\.vsv|\.vud|\.xva|memory\.dmp|/Lightroom.*Previews\.lrdata|\.sparsebundle|\.sparseimage|/(cookies|permissions)\.sqlite(-.{3})?)$`

**Plain english translation:**
All files as denoted in **GROUP_1** ending with the following extensions (case-insensitive) are excluded from backups.


**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + End of Line



GROUP_1 includes:

| Regex                                  | Regex Explanation                                                                                | Plain English                                  | Description |
|----------------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------|-------------|
| \\.class                                | .class                                                                                           | .class                                         |             |
| -journal                               | -journal                                                                                         | -journal                                       |             |
| \\.Win386\\.SWP                          | .Win386.SWP                                                                                      | .Win386.SWP                                    |             |
| PM_HIBER\.BIN                          | PM_HIBER.BIN                                                                                     | PM_HIBER.BIN                                   |             |
| SAVE2DSK\\.BIN                          | SAVE2DSK.BIN                                                                                     | SAVE2DSK.BIN                                   |             |
| SYSTEM\\.DAT                            | SYSTEM.DAT                                                                                       | SYSTEM.DAT                                     |             |
| TOSHIBER\\.DAT                          | TOSHIBER.DAT                                                                                     | TOSHIBER.DAT                                   |             |
| Thumbs\\.db                             | Thumbs.db                                                                                        | Thumbs.db                                      |             |
| USER\\.DAT                              | USER.DAT                                                                                         | USER.DAT                                       |             |
| \\.bck                                  | .bck                                                                                             | .bck                                           |             |
| \\.bkf                                  | .bkf                                                                                             | .bkf                                           |             |
| \\.cdt                                  | .cdt                                                                                             | .cdt                                           |             |
| \\.hdd                                  | .hdd                                                                                             | .hdd                                           |             |
| \\.hds                                  | .hds                                                                                             | .hds                                           |             |
| \\.icloud                               | .icloud                                                                                          | .icloud                                        |             |
| \\.ini                                  | .ini                                                                                             | .ini                                           |             |
| \\.lrprev                               | .lrprev                                                                                          | .lrprev                                        |             |
| \\.manifest                             | .manifest                                                                                        | .manifest                                      |             |
| \\.mum                                  | .mum                                                                                             | .mum                                           |             |
| \\.nib                                  | .nib                                                                                             | .nib                                           |             |
| \\.nvram                                | .nvram                                                                                           | .nvram                                         |             |
| \\.ost                                  | .ost                                                                                             | .ost                                           |             |
| \\.part                                 | .part                                                                                            | .part                                          |             |
| \\.pvm                                  | .pvm                                                                                             | .pvm                                           |             |
| \\.pvs                                  | .pvs                                                                                             | .pvs                                           |             |
| \\.rbf                                  | .rbf                                                                                             | .rbf                                           |             |
| \\.tib                                  | .tib                                                                                             | .tib                                           |             |
| \\.tmp                                  | .tmp                                                                                             | .tmp                                           |             |
| \\.upd                                  | .upd                                                                                             | .upd                                           |             |
| \\.vdi                                  | .vdi                                                                                             | .vdi                                           |             |
| \\.vfd                                  | .vfd                                                                                             | .vfd                                           |             |
| \\.vhd                                  | .vhd                                                                                             | .vhd                                           |             |
| \\.vhdx                                 | .vhdx                                                                                            | .vhdx                                          |             |
| \\.vmc                                  | .vmc                                                                                             | .vmc                                           |             |
| \\.vmdk                                 | .vmdk                                                                                            | .vmdk                                          |             |
| \\.vmem                                 | .vmem                                                                                            | .vmem                                          |             |
| \\.vmsd                                 | .vmsd                                                                                            | .vmsd                                          |             |
| \\.vmsn                                 | .vmsn                                                                                            | .vmsn                                          |             |
| \\.vmss                                 | .vmss                                                                                            | .vmss                                          |             |
| \\.vmtm                                 | .vmtm                                                                                            | .vmtm                                          |             |
| \\.vmwarevm                             | .vmwarevm                                                                                        | .vmwarevm                                      |             |
| \\.vmx                                  | .vmx                                                                                             | .vmx                                           |             |
| \\.vmxf                                 | .vmxf                                                                                            | .vmxf                                          |             |
| \\.vsv                                  | .vsv                                                                                             | .vsv                                           |             |
| \\.vud                                  | .vud                                                                                             | .vud                                           |             |
| \\.xva                                  | .xva                                                                                             | .xva                                           |             |
| memory\.dmp                            | memory.dmp                                                                                       | memory.dmp                                     |             |
| /Lightroom.*Previews\.lrdata           | "/Lightroom" + Repeat any character zero or more times + "Previews.lrdata"                       | /Lightroom...Previews.lrdata                   |             |
| \\.sparsebundle                         | .sparsebundle                                                                                    | .sparsebundle                                  |             |
| \\.sparseimage                          | .sparseimage                                                                                     | .sparseimage                                   |             |
| /(cookies\|permissions)\\.sqlite(-.{3})? | "/" + Any string in ("cookies" or "permissions") + ".sqlite" + Optionally ("-" + Any 3 characters) | /cookies.sqlite-... or /permissions.sqlite-... |             |

------
### Java Regex
`(?i)^.*(/Apple.*/Installer Cache/|/Cache/|/Cookies/|/Music/Subscription/|/Plex Media Server/|/Steam/|/Temp/|/\.dropbox\.cache/|/\.git/|/iPod Photo Cache/|/node_modules/|/tmp/|/tsm_images/|\.Trash|\.hdd/|\.pvm/|\.cprestoretmp|\.nvm|\.npm|\.gradle).*`

**Plain english translation:**

Exclude any folders/files with the following names in **GROUP_1**.

**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + Repeat any character zero or more times

GROUP_1 includes:

| Regex                     | Regex Explanation    | Plain English             | Description |
|---------------------------|----------------------|---------------------------|-------------|
| /Apple.*/Installer Cache/ |                      | /Apple...Installer Cache/ |             |
| /Cache/                   | /Cache/              | /Cache/                   |             |
| /Cookies/                 | /Cookies/            | /Cookies/                 |             |
| /Music/Subscription/      | /Music/Subscription/ | /Music/Subscription/      |             |
| /Plex Media Server/       | /Plex Media Server/  | /Plex Media Server/       |             |
| /Steam/                   | /Steam/              | /Steam/                   |             |
| /Temp/                    | /Temp/               | /Temp/                    |             |
| /\\.dropbox\.cache/        | /.dropbox.cache/     | /.dropbox.cache/          |             |
| /\\.git/                   | /.git/               | /.git/                    |             |
| /iPod Photo Cache/        | /iPod Photo Cache/   | /iPod Photo Cache/        |             |
| /node_modules/            | /node_modules/       | /node_modules/            |             |
| /tmp/                     | /tmp/                | /tmp/                     |             |
| /tsm_images/              | /tsm_images/         | /tsm_images/              |             |
| \\.Trash                   | .Trash               | .Trash                    |             |
| \\.hdd/                    | .hdd/                | .hdd/                     |             |
| \\.pvm/                    | .pvm/                | .pvm/                     |             |
| \\.cprestoretmp            | .cprestoretmp        | .cprestoretmp             |             |
| \\.nvm                     | .nvm                 | .nvm                      |             |
| \\.npm                     | .npm                 | .npm                      |             |
| \\.gradle                  | .gradle              | .gradle                   |             |

## macOS Exclusions

### Java Regex
`mac:^/Library/.*\\.(db|dat|dat.*|log|itdb.*|ldb|sqlite|tmp|store|crash|lock|ics|trn|temp|sbstore|.*-wal|.*-shm|.*-index|~tmp|.*-lock|.*-new)$`

**Plain English:**
Under /Library, recursively exclude any file ending with any of the extension names in **GROUP_1** (see table below).

**Slightly more technical terms:**

The beginning of the line matches "/Library/" + Repeat any character zero or more times + "." + **GROUP_1** + End Of Line

GROUP_1 includes:


| Regex    | Regex Explanation                                  | Plain English | Description                                                                                                                                                                                                           |
|----------|----------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| db       | db                                                 | Any .db file under /Library.           |  A generic file extension used to represent databases where application and/or user specific data may be stored.                                                                                                      |
| dat      | dat                                                | Any .dat file under /Library.          |  A generic file extension that is used to represent stored data which could be text, graphics, video, binary, etc.                                                                                                    |
| dat.*    | dat + Repeat any character zero or more times      | Any .dat... file under /Library.       |  Same as a .dat file but with appended numbers which are usually created when the original file has gotten too big and a new one needs to be created.                                                                 |
| log      | log                                                | Any .log file under /Library.          |  A file extension used typically used by applications to store a record of events which can be used to see what an application or service has done.                                                                   |
| itdb.*   | itdb + Repeat any character zero or more times     | Any .itdb... file under /Library.      |  An iTunes database file containing information about audio files.                                                                                                                                                    |
| ldb      | ldb                                                | Any .ldb file under /Library.          |  A Microsoft Access lock information file which is created when an Access database is opened/accessed by a user. The file is used to keep track of all users that are currently accessing the database. See more here |
| sqlite   | sqlite                                             | Any .sqlite file under /Library.       |  A file which contains an SQLite database.                                                                                                                                                                            |
| tmp      | tmp                                                | Any .tmp file under /Library.          |  A file extension typically used to denote a temporary file which is created by an app for caching or backup purposes and deleted once the app has been closed.                                                       |
| store    | store                                              | Any .store file under /Library.        |                                                                                                                                                                                                                       |
| crash    | crash                                              | Any .crash file under /Library.        |  A log file created by macOS built-in Crash Reporter that stores information on the state of the computer at the time of a crash.                                                                                     |
| lock     | lock                                               | Any .lock file under /Library.         |  A file typically used to denote that a file or resource is locked and should not be used until this file is removed.                                                                                                 |
| ics      | ics                                                | Any .ics file under /Library.          |  A calendar file used by several calendar programs like macOS Calendar, Microsoft Outlook, and Google Calendar.                                                                                                       |
| trn      | trn                                                | Any .trn file under /Library.          |  A SQL Server Transaction Log backup file created by Microsoft SQL Server which saves a history of changes in a database. These are usually used to restore a database in SQL Server.                                 |
| temp     | temp                                               | Any .temp file under /Library.         |  Same as a .tmp file.                                                                                                                                                                                                 |
| sbstore  | sbstore                                            | Any .sbstore file under /Library.      |  A file extension used by Mozilla Firefox and other Gecko web rendering engines to store Safe Browsing data.                                                                                                          |
| .*-wal   | Repeat any character zero or more times + "-wal"   | Any ...-wal file under /Library.       |  A SQLite database write-ahead log file which is used to temporarily store changes before they are committed to the database.                                                                                         |
| .*-shm   | Repeat any character zero or more times + "-shm"   | Any ...-shm file under /Library.       |  A SQLite database shared memory file typically created along with ...-wal files.                                                                                                                                     |
| .*-index | Repeat any character zero or more times + "-index" | Any ...-index file under /Library.     |  ???                                                                                                                                                                                                                  |
| ~tmp     | ~tmp                                               | Any .~tmp file under /Library.         |  Same as a .tmp file.                                                                                                                                                                                                 |
| .*-lock  | Repeat any character zero or more times + "-lock"  | Any ...-lock file under /Library.     |  Same as a .lock file.                                                                                                                                                                                                |
| .*-new   | Repeat any character zero or more times + "-new"   | Any ...-new file under /Library.      |  ???                                                                                                                                                                                                                  |

------
### Java Regex
`mac:(?i)^.*(/iTunes/Album Artwork/Cache/|/Network Trash Folder/|/Photos Library.*/Thumbnails/|/backups\.backupdb/|/iP.* Software Updates/|/iPhoto Library.*/Thumbnails/|/iPhoto Library/iPod Photo Cache|/migratedphotolibrary/Thumbnails/|\.imovielibrary/.*/Analysis Files/|\.imovielibrary/.*/Render Files/).*`

**Plain english translation:**

Any folder/file that matches any of the names in **GROUP_1** (see table below) are excluded from backups.
On a Mac, these folders tend to represent folders that store a cache that gets recreated by the application when a device (iOS device) gets reconnected.

**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + Repeat any character zero or more times

GROUP_1 includes:

| Regex                              | Regex Explanation                                                              | Plain English                      | Description                                                                                                                                         |
|------------------------------------|--------------------------------------------------------------------------------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| /iTunes/Album Artwork/Cache/       | /iTunes/Album Artwork/Cache/                                                   | /iTunes/Album Artwork/Cache/...       | This is an iTunes folder that is used speed up the display of album artwork.                                                                        |
| /Network Trash Folder/             | /Network Trash Folder/                                                         | /Network Trash Folder/...             | A folder that was used by AFP 2.2 clients to keep track of what files were in the Trash. See more here: [https://discussions.apple.com/thread/130365](https://discussions.apple.com/thread/130365) |
| /Photos Library.*/Thumbnails/      | /Photos Library + Repeat any character zero or more times + "/Thumbnails/"     | /Photos Library.../Thumbnails/ ...    | A folder where the thumbnails for a Photos library are stored.                                                                                      |
| /backups\.backupdb/                | /backups.backupdb/                                                             | /backups.backupdb/...                 | A folder where Time Machine backups are stored.                                                                                                     |
| /iP.* Software Updates/            | /iP + Repeat any character zero or more times + " Software Updates/"           | /iP... Software Updates/...           | A folder where software updates for iPod, iPhone, iPad are stored.                                                                                  |
| /iPhoto Library.*/Thumbnails/      | /iPhoto Library + Repeat any character zero or more times + "/Thumbnails/"     | /iPhoto Library.../Thumbnails/...    | An iPhoto folder where thumbnails are cached.                                                                                                       |
| /iPhoto Library/iPod Photo Cache   | /iPhoto Library/iPod Photo Cache                                               | /iPhoto Library/iPod Photo Cache...   | An iPhoto folder that gets created when you sync your photos from your iPhone, iPad, or iPod.                                                       |
| /migratedphotolibrary/Thumbnails   | /migratedphotolibrary/Thumbnails                                               | /migratedphotolibrary/Thumbnails...   | The folder where thumbnails are stored from a migrated iPhoto library.                                                                              |
| \\.imovielibrary/.*/Analysis Files/ | .imovielibrary/ + Repeat any character zero or more times + "/Analysis Files/" | .imovielibrary/.../Analysis Files/... | An iMovie library project folder used to store analysis files.                                                                                      |
| \\.imovielibrary/.*/Render Files/   | .imovielibrary/ + Repeat any character zero or more times + "/Render Files/"   | .imovielibrary/.../Render Files/...   | An iMovie library project folder used to store render files.                                                                                        |

------
### Java Regex
`mac:^.*(/Trash/|/\.fcpcache/|MobileBackups/|\.Spotlight-.*/|\.fseventsd|\.hotfiles\.btree|/bin/|/home/|/sbin/|/cores/|/private/|/var/).*`

**Plain english translation:**

Any folder/file that matches any of the names in **GROUP_1** (see table below) are excluded from backups.

On a Mac, these folders represent paths that are maintained by the operating system, contain temporary cached files that get re-created/cleaned regularly or unwanted files.

**Slightly more technical terms:**


------
### Java Regex
`mac:(?i)^.*(\.imovielibrary/\.lock)$`

**Plain english translation:**

This ignores any path that ends in `.imovielibrary/.lock`. My guess is this represent a lock file that is created while iMovie is actively modifying the contents of a library.


**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + End of Line


GROUP_1 includes:

| Regex                  | Regex Explanation    | Plain English        | Description                                                                               |
|------------------------|----------------------|----------------------|-------------------------------------------------------------------------------------------|
| \\.imovielibrary/\\.lock | .imovielibrary/.lock | Any .imovielibrary/.lock on the system | A lock file that is created while iMovie is actively modifying the contents of a library. |

------
### Java Regex
`mac:^.*(\.DS_Store|\.plist|\.strings)$`

**Plain english translation:**

This will ignore any file ending with the extensions listed in **GROUP_1**.


**Slightly more technical terms:**

The beginning of the line matches:
Repeat any character zero or more times + **GROUP_1** + End of Line

GROUP_1 includes:

| Regex      | Regex Explanation | Plain English | Description                                                                                                                                   |
|------------|-------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| \\.DS_Store | .DS_Store         | Any .DS_Store file     | Desktop Services files that let Finder determine how to display folders when you open them.                                                   |
| \\.plist    | .plist            | Any .plist file        | Property list files are where applications store their preferences, settings, or configurations for different apps. Every application bundle  |
| \\.strings  | .strings          | Any .strings file      |  ???                                                                                                                                          |

------
### Java Regex
`mac:(?i)^/(usr/|opt/|etc/|var/|Users/((?!XCode).)*/Applications/|Users/Shared/|dev/|Library/(?!($|Application Support/$|Application Support/CrashPlan/$|Application Support/CrashPlan/print_job_data/.*))|proc/|/Library/InstallerSandboxes/|/Users/.*/Library/Application Support/Google/DriveFS/|/Applications/.*\.app/Contents/|/Users/.*/.vscode/extensions/).*`


**Plain english translation:**

This excludes many of the directories that are included in the root of the OS volume by default.

**Slightly more technical terms:**

The following regex is explicitly case insensitive.
The beginning of the line matches:
/ + **GROUP_1** + End of Line


GROUP_1 includes:

| Regex                                                                                                                 | Regex Explanation                                                                                  | Plain English                                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                   |
|-----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| /usr/                                                                                                                 | /usr/                                                                                              | /usr/                                                  | Contains the majority of user utilities and applications                                                                                                                                                                                                                                                                                                                                                                      |
| /opt/                                                                                                                 | /opt/                                                                                              | /opt/                                                  | This is an optional add-on folder that is largely used in Linux. Sometimes used by macOS applications similar to /usr                                                                                                                                                                                                                                                                                                         |
| /etc/                                                                                                                 | /etc/                                                                                              | /etc/                                                  | system configuration files and scripts                                                                                                                                                                                                                                                                                                                                                                                        |
| /var/                                                                                                                 | /var/                                                                                              | /var/                                                  | multi-purpose log, temporary, transient, and spool files                                                                                                                                                                                                                                                                                                                                                                      |
| Users/((?!XCode).)*/Applications/                                                                                     | "Users/" + Repeat any character zero or more times (except if "Xcode") + "/Applications/"                    | /Users/.../Applications/ (except if ... is "Xcode...")                               | This is where user-installed applications live that are only accessible to specific user account vs those living in /Applications.                                                                                                                                                                                                                                                                                            |
| /Users/Shared/                                                                                                        | /Users/Shared/                                                                                     | /Users/Shared/                                         | A folder where content can be placed to be shared between different user accounts that are fully accessible by all user accounts.                                                                                                                                                                                                                                                                                             |
| /dev/                                                                                                                 | /dev/                                                                                              | /dev/                                                  | block and character device files (device specific and constantly changes based on hardware and opened applications)                                                                                                                                                                                                                                                                                                           |
| Library/(?!($\|Application Support/$\|Application Support/CrashPlan/$\|Application Support/CrashPlan/print\_job\_data/.*)) | "Library/" (except if "/Library/Application Support", "/Library/Application Support/CrashPlan/", or "/Library/Application Support/CrashPlan/print\_job\_data/" + Repeat any character zero or more times)                                                                               | /Library/ except a few folders that we do want to not exclude from backup.                                             | Apps that share resources between users store those resources in the root Library rather than the user's home directory. Sandboxed apps which includes all App Store apps are not permitted to use this directory. See more: [https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2) |
| /proc/                                                                                                                | /proc/                                                                                             | /proc/                                                 | The "process" file system is common on Unix and Unix-like systems and is meant to be a file system representation of the process table. See more: [http://web.archive.org/web/20200103161748/http://osxbook.com/book/bonus/ancient/procfs/](http://web.archive.org/web/20200103161748/http://osxbook.com/book/bonus/ancient/procfs/)                                                                                                                                                                                                                                                                              |
| /Library/InstallerSandboxes/                                                                                          | /Library/InstallerSandboxes/                                                                       | /Library/InstallerSandboxes/                           | This is one place where macOS creates a temporary sandboxed environment where it extracts content from pkg installers.                                                                                                                                                                                                                                                                                                        |
| /Users/.*/Library/Application Support/Google/DriveFS/                                                                 | /Users/ + Repeat any character zero or more times + "/Library/Application Support/Google/DriveFS/" | /Users/.../Library/Application Support/Google/DriveFS/ | This is where Google Drive File Stream caches its content.                                                                                                                                                                                                                                                                                                                                                                    |
| /Applications/.*\.app/Contents/                                                                                       | "/Applications/" + Repeat any character zero or more times + ".app/Contents/"                      | /Applications/...app/Contents                          | These are application bundles (folders ending with .app that contain a folder called "Contents" where the application's resources and compiled code lives).                                                                                                                                                                                                                                                                   |
| /Users/.*/.vscode/extensions/                                                                                         | "/Users/" + Repeat any character zero or more times + "/.vscode/extensions/"                       | /Users/.../.vscode/extensions/                         | This is where Visual Studio Code extensions are stored for the specific user account.                                                                                                                                                                                                                                                                                                                                                                             |

------
### Java Regex
`mac:^/(Applications/|Desktop DB|Desktop DF|Network/|Previous Systems|System/|Users/.*/\.cisco/vpn/log/|Users/.*/\.dropbox/|Users/[^/]+/Library/|\.DocumentRevisions-V100/|\.PKInstallSandboxManager-SystemSoftware|\.adobeTemp/|\.vol/|afs/|automount/|lost\+found/|net/).*`


**Plain english translation:**

This excludes many of the directories that would be found in the root of the OS volume.


**Slightly more technical terms:**

The beginning of the line matches:
/ + **GROUP_1** + End of Line

GROUP_1 includes:

| Regex                                    | Regex Explanation                                                       | Plain English                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                         |
|------------------------------------------|-------------------------------------------------------------------------|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Applications/                            | Applications/                                                           | /Applications/                           | This directory is where you install apps intended for use by all users of a computer. The App Store installs apps purchased by the user in this directory automatically. See more here: [https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2)                                            |
| Desktop DB                               | Desktop DB                                                              | /Desktop DB                              | The Desktop DB/Desktop DF files were originally created by the Desktop Manager of AppleShare 2.0 running under System 6.0.x to maintain information in addition to the Finder's Desktop file at that time. See more here: [https://support.apple.com/kb/TA46427?locale=en_US](https://support.apple.com/kb/TA46427?locale=en_US)                                                                                                                                                         |
| Desktop DF                               | Desktop DF                                                              | /Desktop DF                              | The Desktop DB/Desktop DF files were originally created by the Desktop Manager of AppleShare 2.0 running under System 6.0.x to maintain information in addition to the Finder's Desktop file at that time. See more here: [https://support.apple.com/kb/TA46427?locale=en_US](https://support.apple.com/kb/TA46427?locale=en_US)                                                                                                                                                         |
| Network/                                 | Network/                                                                | /Network/                                | This directory contains the list of computers in the local area network. See more here: [https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2)                                                                                                                                            |
| Previous Systems                         | Previous Systems                                                        | /Previous Systems                        | The Previous Systems folder is created at the root level of your hard drive when you perform an "Archive and Install" operation. No longer applicable as of Mac OS X 10.6 Snow Leopard.                                                                                                                                                                                                                                             |
| System/                                  | System/                                                                 | /System/                                 | This directory contains the system resources required by macOS to run. See more here: [https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2)                                                                                                                                              |
| Users/.*/\\.cisco/vpn/log/                | "Users/" + Repeat any character zero or more times + "/.cisco/vpn/log/" | /Users/.../.cisco/vpn/log/               | A path used by Cisco AnyConnect to store logs.                                                                                                                                                                                                                                                                                                                                                                                      |
| Users/.*/\\.dropbox/                      | "Users/" + Repeat any character zero or more times + "/.dropbox/"       | /Users/.../.dropbox/                     | A path used by Dropbox to store information about your Dropbox application. See more here: https://help.dropbox.com/installs-integrations/desktop/hidden-folder                                                                                                                                                                                                                                                                     |
| Users/[^/]+/Library/                     | "Users/" + "One or more characters not matching /" + "/Library/"        | /Users/.../Library/                      | On macOS, user home directories by default are created in /Users. Within their home directory, each user has their own Library folder which contains user-specific app files (settings, cache, applications, etc.). See more here: [https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW2) |
| \\.DocumentRevisions-V100/                | .DocumentRevisions-V100/                                                | /.DocumentRevisions-V100/                | This is where the OS will automatically save old version of files for active documents and is a version control system for many apps that was introduced by Apple in OS X Lion. See more here: [https://eclecticlight.co/2018/02/19/document-versioning/](https://eclecticlight.co/2018/02/19/document-versioning/)                                                                                                                                                                              |
| \\.PKInstallSandboxManager-SystemSoftware | .PKInstallSandboxManager-SystemSoftware                                 | /.PKInstallSandboxManager-SystemSoftware | This is used for staging system software updates. See more here: https://eclecticlight.co/2018/03/01/what-are-all-those-hidden-folders-then/                                                                                                                                                                                                                                                                                        |
| \\.adobeTemp/                             | .adobeTemp/                                                             | /.adobeTemp/                             | This is a temporary caching directory for Adobe apps.                                                                                                                                                                                                                                                                                                                                                                               |
| \\.vol/                                   | .vol/                                                                   | /.vol/                                   | A pseudo-directory used to access files by their ID or inode number. See more here: https://eclecticlight.co/2018/03/01/what-are-all-those-hidden-folders-then/                                                                                                                                                                                                                                                                     |
| afs/                                     | afs/                                                                    | /afs/                                    | ???                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| automount/                               | automount/                                                              | /automount/                              | ???                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| lost\+found                              | lost+found/                                                             | /lost+found/                             | This is where orphaned or corrupted files are placed by the file system. See more here: https://www.howtogeek.com/282374/what-is-the-lostfound-folder-on-linux-and-macos/                                                                                                                                                                                                                                                           |
| net/                                     | net/                                                                    | /net/                                    | ???                                                                                                                                                                                                                                                                                                                                                                                                                                 |


## Windows Exclusions

------
### Java Regex
`win:(?i)^.*(/I386|/System Volume Information/|/Temporary Internet Files/|/Windows Update Setup Files/|\$RECYCLE\.BIN/|/NTUSER|/Safari/Library/Caches/|/Windows Defender/|/cygwin(64)?/(bin|dev|etc|lib|sbin|tmp|var|usr)/|UsrClass\.dat).*`

**Plain english translation:**

Excludes any of the following folders or files in **GROUP_1**.

**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + Repeat any character zero or more times

GROUP_1 includes:

| Regex                                            | Regex Explanation                                                                                                      | Plain English                  | Description                                                                                                                                                                                      |
|--------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| /I386                                            | /I386                                                                                                                  | /I386                          |  The i386 folder holds the files used to install, repair, modify, update and rebuild Windows.                                                                                                    |
| /System Volume Information/                      | /System Volume Information/                                                                                            | /System Volume Information/    | A folder used by Windows to store System Restore points, Volume Shadow Copy service, content indexing service databases, and Distributed Link Tracking Service databases. See more here         |
| /Temporary Internet Files/                       | /Temporary Internet Files/                                                                                             | /Temporary Internet Files/     | This is where Internet Explorer stores its browser cache.                                                                                                                                       |
| /Windows Update Setup Files/                     | /Windows Update Setup Files/                                                                                           | /Windows Update Setup Files/   | Installers for Windows and Office Update are stored here but can be discarded after updates have been installed.                                                                                |
| \\$RECYCLE\\.BIN/                                  | $RECYCLE.BIN/                                                                                                          | $RECYCLE.BIN/                  | This is the master recycle bin in Windows.                                                                                                                                                      |
| /NTUSER                                          | /NTUSER                                                                                                                | /NTUSER                        | This contains the user's personalized settings and individual activity. This also where the registry for the user is saved and loaded into memory from every time a user logs in. See more here |
| /Safari/Library/Caches/                          | /Safari/Library/Caches/                                                                                                | /Safari/Library/Caches/        |  This is where Safari saves its cache on Windows.                                                                                                                                                |
| /Windows Defender/                               | /Windows Defender/                                                                                                     | /Windows Defender/             | This is where the Windows Defender antivirus service is installed.                                                                                                                              |
| /cygwin(64)?/(bin\|dev\|etc\|lib\|sbin\|tmp\|var\|usr)/ | "/cygwin" + Optionally ("64") + "/" + Any string in ("bin", "dev", "etc", "lib", "sbin", "tmp", "var", or "usr") + "/" | /cygwin/.../ or /cygwin64/.../ |  Anything under /cygwin/ provides the tools for the for the Cygwin Bash Shell.                                                                                                                   |
| UsrClass\\.dat                                    | UsrClass.dat                                                                                                           | UsrClass.dat                   | This file is contains another useful piece user personalized settings that are stored in the registry and loaded into memory at login.                                                          |


------
### Java Regex
`win:^.*(/Local Settings/Temp|/Local.*/History/|/LocalService/|/MSOCache|/NetHood/|/NetworkService/).*`

**Plain english translation:**

Excludes any of the following folders in **GROUP_1**.

**Slightly more technical terms:**

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + Repeat any character zero or more times

GROUP_1 includes:

| Regex                | Regex Explanation                                                | Plain English        | Description                                                                                                                                                                 |
|----------------------|------------------------------------------------------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| /Local Settings/Temp | /Local Settings/Temp                                             | /Local Settings/Temp |  This is a folder where temporary files are stored during program installations/uninstallations. It may also be used by some active programs during their normal operation. |
| /Local.*/History/    | "/Local" + Repeat any character zero or more times + "/History/" | /Local.../History/   | This is the folder where web browsing history from Internet Explorer is saved.                                                                                              |
| /LocalService/       | /LocalService/                                                   | /LocalService/       |  A system folder which is typically used when the LocalService account needs to temporarily store files.                                                                    |
| /MSOCache            | /MSOCache                                                        | /MSOCache            |  A folder that contains the Microsoft Office source installation files that would allow you to add and repair Office installations.                                         |
| /NetHood/            | /NetHood/                                                        | /NetHood/            |  A folder containing all the computers the user has accessed using My Network Places (formerly Network Neighborhood).                                                       |
| /NetworkService/     | /NetworkService/                                                 | /NetworkService/     |  A system folder which is typically used when the NetworkService account needs to temporarily store files.                                                                  |

------
### Java Regex
`win:(?i)^.*(/pagefile\.sys|\.etl|\.mui)$`

**Plain english translation:**

Excludes any of the following folders in **GROUP_1**.


**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + **GROUP_1** + End of Line


GROUP_1 includes:

| Regex         | Regex Explanation | Plain English | Description                                                                                                       |
|---------------|-------------------|---------------|-------------------------------------------------------------------------------------------------------------------|
| /pagefile\\.sys | /pagefile.sys     | /pagefile.sys | This is a Windows system file that acts as swap file for virtual memory on the drive.                             |
| \\.etl         | .etl              | .etl          | A log file created by Microsoft Tracelog.                                                                         |
| \\.mui         | .mui              | .mui          | Multilingual User Interface files that can be used to allow the Windows interface to display different languages. |


------
### Java Regex
`win:(?i)^.:/(Recovery/|boot/|ESD/|Recycler/|Dell/|Intel/|Oracle/|PerfLogs/|Program Files( \(x86\))?/|ProgramData/|Users/All Users/|Users/[^/]+/AppData/|Windows(\.old)?/|\$WINDOWS.~(BT|WS)/|_RESTORE/|_SMSTaskSequence/|safeboot/|swsetup/).*`

**Plain english translation:**

Excludes any of the following folders in **GROUP_1**.


**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + ":/" + **GROUP_1** + Repeat any character zero or more times


GROUP_1 includes:

| Regex                                 | Regex Explanation                                                          | Plain English                            | Description                                                                                                                               |
|---------------------------------------|----------------------------------------------------------------------------|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Recovery/                             | Recovery/                                                                  | Recovery/                                |                                                                                                                                           |
| boot/                                 | boot/                                                                      | boot/                                    |                                                                                                                                           |
| ESD/                                  | ESD/                                                                       | ESD/                                     |                                                                                                                                           |
| Recycler/                             | Recycler/                                                                  | Recycler/                                |                                                                                                                                           |
| Dell/                                 | Dell/                                                                      | Dell/                                    |                                                                                                                                           |
| Intel/                                | Intel/                                                                     | Intel/                                   |                                                                                                                                           |
| Oracle/                               | Oracle/                                                                    | Oracle/                                  |                                                                                                                                           |
| PerfLogs/                             | PerfLogs/                                                                  | PerfLogs/                                |                                                                                                                                           |
| Program Files( \(x86\))?/             | "Program Files" + Optionally " (x86)" + "/"                                | Program Files/ or "Program Files (x86)/" |                                                                                                                                           |
| ProgramData/                          | ProgramData/                                                               | ProgramData/                             |                                                                                                                                           |
| Users/All Users/                      | Users/All Users/                                                           | Users/All Users/                         |                                                                                                                                           |
| Users/[^/]+/AppData/                  | "Users/" + Repeat any character one or more times except "/" + "/AppData/" | Users/.../AppData/                       |                                                                                                                                           |
| Windows(\.old)?/                      | Windows + Optionally "(.old)" + "/"                                        | Windows/ or Windows.old/                 | This is the folder that contains the Windows operating system. If you see Windows.old then there was a previous instsallation of Windows. |
| \\$WINDOWS.~(BT\|WS)/                   | $WINDOWS + Any 1 character + "~" + Any string in ("BT" or "WS") + "/"      | $WINDOWS...~BT/ or $WINDOWS...~WS/     |                                                                                                                                           |
| _RESTORE/                             | _RESTORE/                                                                  | _RESTORE/                                |                                                                                                                                           |
| _SMSTaskSequence/                     | _SMSTaskSequence/                                                          | _SMSTaskSequence/                        |                                                                                                                                           |
| safeboot/                             | safeboot/                                                                  | safeboot/                                |                                                                                                                                           |
| swsetup/                              | swsetup/                                                                   | swsetup/                                 |                                                                                                                                           |

------
### Java Regex
`win:(?i)^.:/(Config\.Msi|HIBERFIL\.SYS|HIBRN8\.DAT|autoexec\.bat|boot\.ini|bootmgr|bootnxt|bootsect\.bak|config\.sys|io\.sys|msdos\.sys|ntdetect\.com|ntldr|swapfile\.sys)$`

**Plain english translation:**

Excludes any of the following files in **GROUP_1**.

**Slightly more technical terms:**

The following regex is explicitly case insensitive.

The beginning of the line matches: Repeat any character zero or more times + ":/" + **GROUP_1** + End of Line

GROUP_1 includes:

| Regex         | Regex Explanation | Plain English | Description |
|---------------|-------------------|---------------|-------------|
| Config\\.Msi   | Config.Msi        | Config.Msi    |             |
| HIBERFIL\\.SYS  | HIBERFIL.SYS      | HIBERFIL.SYS  |             |
| HIBRN8\\.DAT   | HIBRN8.DAT        | HIBRN8.DAT    |             |
| autoexec\\.bat | autoexec.bat      | autoexec.bat  |             |
| boot\\.ini     | boot.ini          | boot.ini      |             |
| bootmgr       | bootmgr           | bootmgr       |             |
| bootnxt       | bootnxt           | bootnxt       |             |
| bootsect\\.bak | bootsect.bak      | bootsect.bak  |             |
| config\\.sys   | config.sys        | config.sys    |             |
| io\\.sys       | io.sys            | io.sys        |             |
| msdos\\.sys    | msdos.sys         | msdos.sys     |             |
| ntdetect\\.com | ntdetect.com      | ntdetect.com  |             |
| ntldr         | ntldr             | ntldr         |             |
| swapfile\\.sys | swapfile.sys      | swapfile.sys  |             |


## Linux Exclusions
Work In Progress
