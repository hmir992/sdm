## Smart Download Manager 1.90.242

### What's new
- The update windows show their text on white, and Options › General › SDM updates says when SDM last checked instead of "Any time".
- A shorter Help menu: "Check for updates", "External video tools" and "External image tools" are submenus.
- Choose what SDM is used for: files from the browser, videos with MP3 and recording, and torrents each have a tick in Options › General. All are on by default. With files off, your browser or another download manager keeps them.
- Torrent options has the same switch for torrents at the top.
- SDM waits and asks again when a site refuses it right after the browser, starts with one connection there, and uses more only if the site allows it. Choose how many seconds it keeps trying in Options › Downloads (default: 8).
- When a site keeps refusing SDM, SDM asks whether your browser should download from it from now on.
- SDM's windows no longer stand in front of the browser's "Save As": they close, or go to the taskbar if you choose that in Options › Downloads.
- The Windows 98, 2000, XP and 8.1 looks have a solid frame on Windows 11.
- Menus open beside each other and don't cover one another while the screen has room.
- When a site refuses SDM, SDM asks once more the way your browser asks.
- A file the browser hands to SDM is downloaded once, by SDM or by the browser, also when the PC is busy or the site doesn't answer.
- The browser no longer stays on "This page has been blocked by an extension" until SDM answers.
- 51 colours to choose for the progress bars, each with its picture.
- Reset the colours, the torrent options or all settings to default. Your downloads always stay.
- Torrent download window: the folder and the info hash are shown whole.
- New option: Options › Downloads › "Tell me when the browser downloads a file that SDM couldn't" (off by default).
- Small look fixes in "Max. connections number for a server" and the download list.
- Copy text from the download window: select it with the mouse, then Ctrl+C or right-click › Copy or Copy all. Options › Downloads turns it off.
- No more "Cannot download this file" box when the browser downloads the file instead.
- Torrent download window: readable numbers in the Speed tab.
- SDM capture for review finishes even while other windows cover SDM.
- Smart Download Manager is an independent program, written from scratch in Rust. It uses none of Internet Download Manager's code.
- A smaller setup.
- SDM is written in Rust now: the same windows, options and files, with less memory and quicker starts.
- Colours: the window colour can change by itself.
- Preview pane: the file's own picture and details you can select and copy. Finished files that were moved or deleted are grey in the list.
- Updates: SDM looks when it starts, or at the hour you choose, and the update installs by itself after you press Update now.
- Torrents: choose how often their progress is saved to disk.
- Video panel on YouTube's previews: it stays on the video and lists that video's qualities.
- Proxy and VPN rules also count for SDM's own requests.

### Which file?
- SDM-Setup-1.90.242.exe: most people. SDM (Rust) with everything it needs for downloads, video and torrents.
- SDM-Setup-Complete-1.90.242.exe: the same with gallery-dl already in it (saves all the pictures of a gallery page).
- SDM-Update-1.90.242.exe: updates an SDM you already have. SDM also gets it by itself: Help › Check for SDM updates.
- SDM-Firefox-1.90.242.xpi: the Firefox extension on its own (it is also in every setup).
- SDM-Setup-Go-1.90.233-OLD-VERSION.exe, SDM-Setup-Go-Complete-1.90.233-OLD-VERSION.exe and SDM-Update-Go-1.90.233-OLD-VERSION.exe: old version, no longer updated. Most people should not use these. The last version of the old program, written in Go. It gets no more updates of its own: Check for SDM updates in it brings you the Rust version.

### Good to know
- Windows 10 and 11, 64-bit. The setups aren't digitally signed, so Windows may ask first: More info › Run anyway.
- FFmpeg's and gallery-dl's source code (their GPL licences ask for it) is on this page, next to the setups.
- SHA256SUMS-PUBLIC-1.90.242.txt has the checksum of every file here, and is signed.
