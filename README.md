<h1 align="center">
  <img src="images/sdm-logo.png" width="96" alt=""><br>
  Smart Download Manager
</h1>

<h3 align="center">The download manager you know, free, with no ads and no tracking. Now rewritten in Rust.</h3>

<p align="center">
  <a href="https://github.com/hmir992/sdm/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows-SDM%201.90.242-0078d4?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
</p>

<p align="center">Windows 10 and 11, 64-bit · Chrome, Edge, Brave, Opera, Vivaldi and Firefox</p>

**Smart Download Manager is an independent program, written from scratch in Rust.** It uses none of Internet Download Manager's code. It was built only from public information and from how download managers behave.

<table align="center">
  <tr>
    <td align="center" width="25%"><h2>256</h2><b>connections</b><br>for one download</td>
    <td align="center" width="25%"><h2>-35%</h2><b>memory</b><br>with 5,000 downloads, since the rewrite</td>
    <td align="center" width="25%"><h2>2.2x</h2><b>quicker start</b><br>with 5,000 downloads, since the rewrite</td>
    <td align="center" width="25%"><h2>0</h2><b>price, ads, tracking</b><br>and no paid version</td>
  </tr>
</table>

![SDM's main window with the Preview pane](images/sdm-main.png)

<p align="center">
  <img src="https://img.shields.io/badge/version-1.90.242-blue" alt="Version 1.90.242">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0078d4" alt="Windows 10 and 11, 64-bit">
  <img src="https://img.shields.io/badge/written%20in-Rust-b7410e" alt="Written in Rust">
  <img src="https://img.shields.io/badge/price-free-success" alt="Free">
  <img src="https://img.shields.io/badge/ads-none-success" alt="No ads">
</p>

<p align="center">

| [Why SDM?](#why-sdm) | [Download](#download) | [Looks](#make-it-look-the-way-you-like) | [What it does](#what-it-does) | [Rewritten in Rust](#rewritten-in-rust) |
|:---:|:---:|:---:|:---:|:---:|

</p>

## Why SDM?

**The same windows, menus and Options you are used to, and much more in them.** SDM was checked window by window against Internet Download Manager (IDM) while it was built.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chart-idm-dark.svg">
  <img alt="Bars: connections for one download and window colours, in SDM and IDM" src="images/chart-idm-light.svg">
</picture>

| | IDM | SDM |
|---|:---:|:---:|
| Price | paid, after a 30-day trial | **free** |
| Torrents (magnet links, .torrent files, RSS feeds, seeding rules) | ✗ | **✓** |
| Unpack zip, 7z and rar files when they finish | ✗ | **✓** |
| Save every picture of a gallery page at once | ✗ | **✓** |
| Download only through your VPN (stops if it drops) | ✗ | **✓** |
| Password lock | ✗ | **✓** |
| Low memory mode | ✗ | **✓** |
| 12 window colours in four shades, plus Windows, Mac, Linux and rainbow styles | ✗ | **✓** |
| Change the window colour automatically | ✗ | **✓** |
| A Rename box in the download window | ✗ | **✓** |
| Updates itself, checked weekly (Help › Check for … updates) | ✓ | **✓** (signed updates) |
| Signed checksums to check your download | ✗ | **✓** |

The comparison is about features only. SDM uses none of IDM's code.

## Download

**Current version: 1.90.242**

**[Get SDM from the Releases page](https://github.com/hmir992/sdm/releases/latest)** (Windows 10 or 11, 64-bit).

| File | For whom |
|---|---|
| **SDM-Setup-1.90.242.exe** | Most people: SDM (Rust) with everything it needs for downloads, video and torrents. |
| **SDM-Setup-Complete-1.90.242.exe** | The same with gallery-dl already in it (saving all the pictures of a gallery page). The normal setup can get it later with Help › External image tools. |
| **SDM-Update-1.90.242.exe** | To update an installed SDM. SDM also gets it by itself: Help › Check for updates. |
| SDM-Setup-Go-1.90.233-OLD-VERSION.exe, SDM-Setup-Go-Complete-1.90.233-OLD-VERSION.exe, SDM-Update-Go-1.90.233-OLD-VERSION.exe | **Old version, no longer updated. Most people should not use these.** The last version of the old program, written in Go. It gets no more versions of its own; Check for SDM updates in it brings you the Rust version. |

> **Note:** the setup isn't digitally signed, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**. See [Check your download](#check-your-download) for its signed checksums.

### Rust or Go?

Both look and work the same and use the same settings and download list, so you can install one over the other. The **Rust** version is the one that goes on: it needs less memory, starts quicker and gets all future updates. The **Go** version is **old and no longer updated**: it is there only for those who want the old program back; 1.90.233 is its last version.

## Install and set up

1. Run `SDM-Setup-<version>.exe`. Because the setup isn't digitally signed, Windows may show "Windows protected your PC"; click **More info › Run anyway**.
2. Choose the install folder (any folder works) and the options: a desktop shortcut, and starting SDM with Windows.
3. On the last page, tick **Show how to add the browser extensions** for the steps below.

To update, use **Help › Check for updates** in SDM (from 1.90.220), or run the newer `SDM-Update-<version>.exe` or `SDM-Setup-<version>.exe`. It updates SDM in place and keeps your settings, download list and shortcuts.
To uninstall, go to **Windows Settings › Apps › Smart Download Manager**. Your settings and download list are kept unless you choose to remove them.

### Check your download

Each release has `SHA256SUMS-PUBLIC-<version>.txt` (the SHA-256 of each file) and `SHA256SUMS-PUBLIC-<version>.txt.minisig`, a signature that proves the checksum file comes from SDM's author. To check both:

1. Get [minisign](https://jedisct1.github.io/minisign/) and run, in the folder with the files:
   `minisign -Vm SHA256SUMS-PUBLIC-<version>.txt -P RWSXi7aWw3OhbsOCDE296FIR5M9svUIYE8peGyZbiXnAy62kNMqtbAHM`
   It must say **Signature and comment signature verified**.
2. Then check the file you downloaded, in PowerShell: `Get-FileHash .\SDM-Setup-<version>.exe`, and compare the hash with its line in the checksum file.

SDM's public key (the same for every release): `RWSXi7aWw3OhbsOCDE296FIR5M9svUIYE8peGyZbiXnAy62kNMqtbAHM`

### Browser extensions

- **Chrome / Edge:**
  1. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
  2. Click **Load unpacked** and choose `<SDM folder>\Chrome-Edge-Extension`.
- **Firefox Developer Edition:**
  1. In `about:config`, set `xpinstall.signatures.required` to `false`.
  2. Drag `<SDM folder>\SDM-Firefox-<version>.xpi` onto the Firefox window.
- **Firefox:** `about:debugging` › **This Firefox** › **Load Temporary Add-on…** › choose the `.xpi`. Firefox removes it when it closes.

## Make it look the way you like

Pick a colour in the **View** menu, or let SDM change it by itself (off by default).

**Window colours** (View › Window colour): 12 colours in four shades, 15 styles and 18 rainbows, light and dark

![Four window colours](images/sdm-colours.png)

## Screenshots

| | |
|:---:|:---:|
| ![Dark mode](images/sdm-dark.png)<br>**Dark mode** | ![Dark mode in purple](images/sdm-dark-purple.png)<br>**Dark mode in your colour** |
| ![A rainbow style](images/sdm-rainbow.png)<br>**A rainbow style** | ![XP blue style](images/sdm-xp.png)<br>**XP blue** |
| ![The Window colour menu](images/sdm-colour-menu.png)<br>**A picture of every colour before you pick it** | ![The Dark Mode support menu](images/sdm-dark-menu.png)<br>**Your colour in dark, light, or both** |
| ![The Torrents menu](images/sdm-torrents-menu.png)<br>**Torrents in the Tasks menu** | ![Torrent options](images/sdm-torrent-options.png)<br>**Torrent options** |

## What it does

- **Faster downloads:** files are split into parts and fetched over several connections at once. The progress window shows every connection, with a bar marking where each part starts.
- **Pause and resume:** stop a download and carry on later from where it stopped, even after a restart.
- **Browser integration:** extensions for Chrome, Edge (and other Chromium browsers) and Firefox send downloads to SDM, and add a "Download this video" button to video pages.
- **Video and audio:** download videos from YouTube and many other sites in the quality you choose, or as MP3. Separate video and audio streams are joined automatically.
- **Live streams:** record Twitch, Kick and YouTube streams, either from now or from the start of the broadcast (catching up with several connections). A stopped recording can be resumed or continued later.
- **Image galleries:** Tasks › Download images from a page saves all the pictures of a gallery or album page at once, into a folder named after it (with the optional image tools).
- **Torrents (optional, off until you choose):** magnet links and .torrent files in SDM's own list, with its own torrent window (files, peers, trackers, web seeds).
  - choose the files, first and last pieces first (to preview a video early), rename, force recheck, tags
  - torrent-only speed limits, alternative limits on a schedule, seeding rules (keep sharing, share until a ratio, or never upload)
  - watch folder, and **RSS feeds** with rules (each episode only once, from an episode on)
  - **Create torrent…**, and torrents to and from qBittorrent
  - **SDM's own tracker** for torrents you make and share, for example between your own PCs
  - privacy: a proxy, encryption, an IP filter, and "only through my VPN"
  - statistics and a log; the torrent engine runs only while a torrent does, and can be turned off completely
- **Queues and scheduler:** run downloads in queues, at set times, with limits on how many run at once. A queue can re-check its finished files on a schedule and download them again when they change, and can wake the computer from sleep to start.
- **Site grabber:** a step-by-step wizard finds files linked from a website (including links that don't show a file type), lists them by folder or by link, with picture thumbnails, and can run on a schedule.
- **Download list tools:**
  - categories and link packages (downloads saved together in one folder)
  - duplicate detection
  - checksum verification
  - ZIP preview, and unpacking zip, 7z and rar files (also automatically when they finish)
  - copy or move finished files
  - Redownload
  - "when done" actions (sleep, shut down, exit)
- **Your look:** light, dark (or follow Windows), 12 window colours in four shades each, Windows, Mac and Linux styles, and rainbow styles. View › Window colour shows a small picture of each one before you pick it, and View › Dark Mode support shows your colour in dark, light, or half of each for Follow Windows. The colour goes on every SDM window: the main ones always, and the rest (Help, Quick Update, the torrents' smaller windows…) with "Also colour more of SDM's windows". Windows' High contrast themes are followed too. SDM can also change the colour by itself each time it starts or every so often (off by default).
- **Behaves like a Windows program:** closes cleanly when Windows shuts down or restarts, can keep the PC awake while downloads run (off by default), a low memory mode, and an optional password lock.
- **Self-maintaining:** the bundled video tools (yt-dlp, FFmpeg) update themselves daily from their official releases. Every update is checked against its published checksum.
- **Shows you how to add its extension:** like IDM after its setup, each browser you open (Chrome, Edge, Brave, Opera, Vivaldi, Firefox) gets a window with a picture and the steps, and a short box once the extension is added (Options › General › Browser extension popups: once for each browser, after every install and update, every time the browser starts (developer mode), or never).
- **Updates itself:** Help › Check for updates (and About) finds a new SDM on GitHub, shows what is new, downloads it in SDM's download window and starts the update after checking its signature. SDM also looks by itself when it starts and once a week (Options › General › SDM updates: at the start or not; never, daily, weekly or monthly).
- **Play while downloading:** Play now plays a video or music file while it downloads (web downloads and torrents), in VLC, MPC-HC, PotPlayer, mpv or the browser.
- **Small download window and statistics:** an optional small window on top of other programs with your downloads, and Downloads › Download statistics… (per day, month, year, top sites).
- **Per-site rules and mirrors:** a proxy, speed limit or extra header for one server (Exceptions), and optional automatic mirrors when a site lists them with the file's fingerprint.
- **Diagnostics:**
  - **app.log:** an app log you can open from the Start menu, including a line for each action you take.
  - **Crash records:** a record is written if SDM ever crashes, and SDM tells you at the next start.
  - **Copy diagnostics:** Help › About › Copy diagnostics, for reporting problems.
- **Import and export:** download lists to and from `.ef2` and text files.

## Not a copy of anyone's code

SDM is written from scratch in Rust. It looks and works like the download managers people already know, but it uses none of their code: everything was built from how those programs behave and from public information.

## Rewritten in Rust

SDM's main program was written in Go until 1.90.231. It is now written in Rust, the same in everything it does: all of the old program's 2,200 tests were taken over, and the windows of both were compared picture by picture. What changed is what it costs your PC:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chart-rust-dark.svg">
  <img alt="Bars: start, memory, processor time and answers of SDM before and after the rewrite" src="images/chart-rust-light.svg">
</picture>

<details>
<summary><b>How it was measured</b></summary>

Both programs ran on the same computer (two processors) with a copy of the same settings and the same 5,000 downloads, one after the other, three times; the middle result counts. Memory is what the program keeps for itself ("private"). Downloads from a test server on the same computer: about as fast over plain HTTP, and 25 to 29% faster over HTTPS, with 9 to 17% less memory.

</details>

## Where SDM keeps things

| What | Where |
|---|---|
| Program | the install folder (default `C:\Program Files\Smart Download Manager`) |
| yt-dlp, FFmpeg, FFprobe, Deno, gallery-dl | `<install folder>\tools` |
| Settings, download list, app.log, crash logs | `%APPDATA%\SmartDownloadManager` |
| Video-tool update log | `%LOCALAPPDATA%\SmartDownloadManager\tool-updates` |

### SDM's log files

If something goes wrong, **app.log** is the one to send. The Start menu's **Smart Download Manager logs** opens the folder it is in.

| File | What it's for |
|---|---|
| `app.log` | Everything SDM does: downloads, your actions, errors. Torrent lines are marked `torrent:`, and Torrents › Log… shows only those. |
| `torrent-engine.log` | The torrent engine's own technical details, for when torrents fail to start or keep stopping (called torrent.log before 1.90.207). |
| `torrent-activity.log` | Only if you tick Torrent options › Other › "Also save torrent activity to torrent-activity.log": the torrent lines of app.log in a file of their own. |
| `site-problems.log` | Video sites that failed, used by the site-problems report. |
| `updates.log` | What the video and image tools updater did. |

All but `updates.log` are in `%APPDATA%\SmartDownloadManager`; `updates.log` is in `%LOCALAPPDATA%\SmartDownloadManager\tool-updates`. Each one keeps itself small (a size limit and one or two older copies).

## Third-party software

SDM includes separate programs, each under its own licence:
- [yt-dlp](https://github.com/yt-dlp/yt-dlp): public domain (The Unlicense)
- [Deno](https://github.com/denoland/deno): MIT (the JavaScript runtime yt-dlp needs to read YouTube's formats)
- [FFmpeg](https://ffmpeg.org/legal.html) (ffmpeg and ffprobe, [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)'s build): GNU GPL version 3. Its source code is **SDM-FFmpeg-Source**, next to the Setup on this page.
- [gallery-dl](https://codeberg.org/mikf/gallery-dl): GNU GPL version 2 (downloaded when you install the image tools)
- SDM's torrent engine (based on [rqbit](https://github.com/ikatson/rqbit)): Apache 2.0

SDM's own code also builds in some open-source parts:
- [go-opus](https://github.com/tphakala/go-opus): BSD 3-Clause (the Opus decoder, for MP3 conversion)
- [simd](https://github.com/tphakala/simd): MIT (used by the Opus decoder)
- [go-mp3](https://github.com/hajimehoshi/go-mp3): Apache 2.0 (MP3 tables)
- [vorbis](https://github.com/jfreymuth/vorbis): MIT (Vorbis sound decoder)
- [yt-dlp EJS](https://github.com/yt-dlp/ejs): public domain (solving YouTube's player puzzles)
- [goja](https://github.com/dop251/goja): MIT (the JavaScript engine SDM runs that solver in), with [regexp2](https://github.com/dlclark/regexp2) (MIT), [sourcemap](https://github.com/go-sourcemap/sourcemap) (BSD 2-Clause), [pprof](https://github.com/google/pprof) (Apache 2.0) and [x/text](https://pkg.go.dev/golang.org/x/text) (BSD 3-Clause)
- [ip-location-db](https://github.com/sapics/ip-location-db) (server-country): [PDDL 1.0](https://opendatacommons.org/licenses/pddl/1-0/) (public domain); made from public data of the five Regional Internet Registries and the [NRO](https://www.nro.net/), [RouteViews](https://www.routeviews.org/) and [RIPE RIS](https://www.ripe.net/ris) routing data and network operators' geofeeds; converted by SDM to its own compact table (the country of a download's server)
- [flag-icons](https://github.com/lipis/flag-icons): MIT (the country flags shown with it)

Their licence texts are installed in `<install folder>\Third-Party-Licenses` and `LICENSES.txt`.

## Support SDM

Smart Download Manager is a passion project: built in spare time, free to use, with no ads and no tracking. If SDM saves you time and you'd like to help it keep growing, your support goes a long way. It helps pay for testing, tools and the hours that go into each new version. Think of it as buying me a coffee. Thank you, it really is appreciated!

[![Support SDM with PayPal](https://img.shields.io/badge/Support%20SDM-PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=DF3RQDTVHZ6QJ&no_recurring=0&item_name=I%27m+an+engineer+building+SDM+in+my+spare+time%2C+free+with+no+ads.+If+it+saved+you+a+download%2C+a+coffee+keeps+it+going.+Thank+you&currency_code=GBP)

## Changelog

### 1.90.242
- The text in the SDM updates and IDM updates windows is on white, as in IDM. The dark look stays as it was.
- Options › General › SDM updates: "At: Any time" now shows the time of the last check, such as "6:00 PM, as last time". The next check comes after that time. You can still choose any hour, and SDM checks as often as before.

<details>
<summary><b>Older versions</b> (click to show)</summary>

### 1.90.241
- The Help menu is shorter: "Check for updates" holds Check for SDM updates and Check for IDM updates. If you hide one of them, the other is a normal line.
- The external video tools and the external image tools are in submenus of Help by default. Untick them in Options › General to have the lines in Help itself.

### 1.90.240
- New: Options › General › "Use SDM for". Untick "Files from the browser" and your browser or another download manager keeps the files, while SDM goes on with videos, MP3 and recording. The other two ticks turn the video panel and torrents off. All three are on by default.
- New: "Use SDM for torrents" at the top of Torrent options. It is the same switch.
- A site that refuses SDM right after the browser asked for the file: SDM waits and asks again for 8 seconds. Options › Downloads › "If a site refuses SDM, keep trying for" changes that, from 0 to 30 seconds. It starts with one connection and uses more only if the site allows it. This is remembered after a restart.
- When a site refuses SDM's downloads 3 times, SDM asks whether your browser should download from that site from now on. After No it asks again after 6 more, then after every 12 more. Options › Downloads turns the question off.
- When the browser downloads a file instead, SDM's windows for it close at once: they stood in front of the browser's "Save As". Options › Downloads › "When your browser takes over" can minimise them instead.
- Fixed: when the browser took a download over, SDM's download window could stay open with "not found" in red.

### 1.90.239
- The frame of the Windows 98, 2000, XP and 8.1 looks is solid on Windows 11: what was behind the window could be seen through it, with a thin line round it.
- A menu opens beside the open menus and covers none of them while the screen has room.
- The colour lists of the title bars and progress bars (View) are one narrow list with small pictures.
- Progress bar style: the Windows 8.1 bar has its own colours too.
- When a site refuses a download the browser handed to SDM, SDM asks once more the way the browser asks, before the browser takes it.
- Download File Info: a long error stands below the buttons, not in a narrow column, and there is only a short line when the browser downloads the file instead.

### 1.90.238
- A file the browser hands to SDM is downloaded once, by SDM or by the browser: when SDM was slow to answer (a busy PC), both downloaded it.
- "This page has been blocked by an extension" no longer stays in the browser until SDM answers: the page you came from is back at once.
- When a site never answers SDM, the browser takes the file, however long SDM tried.
- "Match the title bar to the window colour" and "Match the progress bar to the window colour" (new names, in View › Window colour and Options › General): the title bar goes with your colour; a system's style (XP, Windows 8.1, Mac…) also brings its own progress bar, and a plain colour leaves the progress bar as it is.
- Progress bar style: 51 colours for the Windows 10 and 11 bars, each with its picture: your window colour, or one of Windows' own (Gold, Red, Teal…).
- The bars in the download list stay SDM's own; "Also change the progress bars in the download list" changes them too (off by default).
- Reset to default: the colours (View, Options › General), the torrent options (Torrent options), or all settings (Options › General, with the colours and the torrent options as ticks). Downloads, files, queues, logins and Dark mode stay.
- app.log says what a slow moment was spent on, for problem reports.

### 1.90.237
- SDM capture for review: Edge gets up to 3 minutes to start again between the light and the dark pictures (it had 30 seconds), and a second try.
- New option, off by default: Options › Downloads › "Tell me when the browser downloads a file that SDM couldn't". On: one message with the reason.
- Torrent download window, General: the folder and the info hash are shown whole. Speed Limiter: the window is high enough at once.
- "Max. connections number for a server": its box no longer touches the window's edges. The "Web" label in the list is easier to read.

### 1.90.236
- Copy text from the download window: select it with the mouse, then Ctrl+C or right-click › Copy or Copy all. On by default; Options › Downloads › "Let me copy text from the download window" turns it off.
- SDM capture for review finishes: Edge no longer slows it down while another window covers SDM, and if one part stops, SDM takes it again and goes on with the others.
- The capture also takes the small download window, Download statistics, Send to a device, Add magnet link and every title bar look.
- Torrent download window: the Speed tab's numbers no longer have a long row of decimals.
- When SDM can't get a file from its site (an antivirus blocks it, for example) and the browser downloads it instead, SDM no longer shows "Cannot download this file" over the browser, as IDM.
- Starting SDM from the browser (Download this video while SDM is closed) no longer ties SDM to the browser.

### 1.90.235
- Help › About and this page say that SDM is written from scratch in Rust and uses none of Internet Download Manager's code.
- About counts the libraries built into SDM.

### 1.90.234
- Title bars of Windows 98, 2000, XP and 8.1 have their thick frame at the sides and the bottom too.
- A smaller setup, and the version number in the properties of every program in SDM's folder.
- The old program (Go) stays at 1.90.233; its Check for SDM updates brings you this version.

### 1.90.233
- Title bars of real systems (View › Title bar): Windows 98, 2000, XP, Vista, 7, 8.1, 10 and 11, Mac, Ubuntu, Ubuntu Unity and Linux Mint, in the colours each one really had.
- Progress bar styles of the same systems (View › Progress bar style), for every bar SDM draws.
- "Match the title bar to the window colour" and "Match the progress bar to the window colour" (their names now), and "Change everything automatically".
- Preview pane: the file's own picture, details you can select and copy, and as wide as you like. Finished files that were moved or deleted are grey in the list.
- Updates: SDM looks when it starts (or at the hour you choose), and the update installs by itself after you press Update now.
- Torrents: choose how often their progress is saved to disk (every 30 seconds at first).
- Options: Dial Up / VPN waits for its tick, and Sounds for a line, as in IDM.

### 1.90.231
- Title bar pictures: View › Title bar shows a small picture of each title bar look next to its name, like the Window colour pictures; Options › General › Title bar shows the chosen look's picture beside the list.
- Fixed: the restore button (shown while a window is maximized) looked like one solid block in the XP styles; in every look it now shows two windows, as Windows draws it.
- Fixed: in the XP styles the minimize line sits low in its button, as in Windows XP.

### 1.90.230
- New: View › Title bar (also Options › General › Title bar): SDM can draw its title bars in the look of a window style: Windows 98, 2000, XP (blue, olive green, silver), Vista, 7, 10, 11, Mac, Ubuntu, Ubuntu Unity or Linux Mint style, light and dark. Off by default (Windows' own).
- Match the title bar to the window colour: the title bar takes the look of your Window colour's style, and follows it when the colour changes by itself.
- Every look keeps minimize, maximize, close and the download window's green arrow; the title bar stays as tall as Windows' own, so no window moves.
- Two new window colour styles: Windows Vista style and Ubuntu Unity style.

### 1.90.229
- SDM's main program is rewritten in Rust: the same windows, options and files, with less memory and quicker starts (5,000 downloads: 56 to 36 MB, start 99 to 49 ms on the test computer).
- Video panel on YouTube's previews (home page, search): it stays on the video, lists that video's qualities, and leaves out YouTube's own little sounds.
- Video panel: no longer cut off by a site's top bar.
- Proxy and VPN rules also count for SDM's own requests and the video tools.
- Capture windows for review: optional memory report and YouTube test.

### 1.90.228
- Video panel: TS and .m4s pieces of a video are listed like IDM (TS file, 728.86 KB), with no limit on how many.
- New option, on by default: Show sizes with two decimals (as IDM: 728.86 KB) for videos, MP3 rows and live streams (Customize download panels, More SDM options).
- New option, on by default: Use the faster video and unpacking tools (Rust) (Options, Downloads). Recordings convert to MP4 about 9-25% faster, zip about 28% and 7z about 40% faster, with the same results. If the tools are missing or fail, SDM's own tools do the job.
- Faster: the Site Grabber reads pages more quickly, saving a long download list takes about 29% less time, and the update check's file check is faster.
- After big jobs (conversions, joins, unpacking) SDM gives memory back to Windows sooner when "Give memory back when SDM is minimised, in the tray or idle" is on.

### 1.90.227
- Setup's licence agreement: Smart Download Manager's own terms first (free to use, as is, no warranty), then every program that comes with it (yt-dlp, Deno, FFmpeg, the torrent engine, gallery-dl when ticked) with each licence in full.
- FFmpeg's source code is on the same download page as the Setup, next to it.
- Help's licence line updated the same way.

### 1.90.226
- Preview button at the right end of the toolbar: opens a pane beside the list with the chosen download's picture and details, and whether its file is still there.
- Delete Missing (toolbar and right-click): removes from the list the finished downloads whose files are gone. No file is deleted.
- Filter buttons on the column titles: click a column's funnel and type to show only the rows that contain it.
- Counts in Categories (All Downloads, Unfinished, Finished, Torrents); View › Show counts in Categories turns them off.
- Right-click: Test archive, Remove with files (Shift+Del), Send to › For a device… (a QR code for your phone on the same Wi-Fi) and Export unfinished download….
- Download complete: Snooze (off by default; Options › Downloads).
- Tray messages for low disk space and VPN problems (on), finished and failed downloads (off).
- A hidden column comes back where it was. SDM uses less memory and CPU with long lists.
- Update messages show the version in brackets.
- Torrents: All Downloads, Unfinished and Finished show torrents too, each with a Torrents folder; Torrents is also its own folder (All first). The Source column comes first when torrent support is turned on.
- Torrents: Add Torrent opens the box for a .torrent file; Add magnet link… starts at once with a copied link; the Add torrent window opens at once and waits inside it.
- Torrents: SDM asks once to let other computers connect (Windows Firewall); Torrent options › Connection can allow or remove it, and uninstalling removes it.
- Torrents: when a torrent finishes SDM can ask "Keep sharing it?"; while sharing it uses at most half of your upload speed and pauses on mobile data and hotspots (Torrent options › Seeding).
- Torrent download window: file icons, Name / Size / Done / Priority, an Encrypted column in Peers, and "N connected, M known" peers. One right-click menu with a Torrent submenu.
- Fixed: the category folders did nothing in the main window; Add Torrent did nothing; the torrent menus under Tasks; a Save to folder that isn't there is now made only after asking.

### 1.90.225
- Options › General (page 2): the note under Windows: now changes with what you pick there.
- Fixed: Options › Connection's VPN line now shows what SDM found (it kept its first words).

### 1.90.224
- Help › Capture for review also takes the small download window and Download statistics (with made-up downloads and figures, in each colour).

### 1.90.223
- Play while downloading (on by default): Play now in the download window, or right-click › Play while downloading, plays a video or music file while it downloads (web downloads and torrents). SDM gets the start and the end first and, when you jump ahead, that part next. It opens in VLC, MPC-HC, PotPlayer or mpv, else in the browser. Not for videos joined from separate picture and sound (YouTube and most video sites).
- Small download window on top of other programs (off by default): your downloads, torrents too, the total speed and the time left; right-click for Pause all, Resume all, Open SDM. Options › General or the tray menu.
- Downloads › Download statistics…: what you downloaded today, this month, this year or in all, the files, the average speed, the failures, a bar per day and your top sites.
- Options › Connection › Exceptions › New / Edit: also a proxy, a speed limit and an extra header for that server.
- Options › Connection › Use other servers the site offers for the same file (off by default): parts from several servers at once when a site lists them with the file's fingerprint; the finished file is checked against it.
- A minimised SDM stays minimised: a window SDM or the browser opens by itself (browser popups, SDM updates, Download limits, Choose videos, Download a part, Download images) shows on its own with its own taskbar button. The Site Grabber's wizard and the torrent windows leave the main window usable, as in IDM. New option: Options › General › Lock the main window while any dialog is open (off by default).
- The VPN options say you can pick any network there (Wi-Fi, Ethernet or a VPN).

### 1.90.222
- Tip of the Day: the grey frame is even at the bottom again. The tip's text box stuck out under the white panel at 125 % and larger, so the panel looked shorter under the bulb.
- Closing a window no longer brings back a minimised SDM. In Native windows mode, minimising SDM while Tip of the Day (or another window) was open and then closing that window restored SDM's main window; now it stays minimised, as in SDM's own and Edge windows.
- Options › General › Browser extension popups has a new choice, Every time the browser starts (developer mode): the window with the steps shows each time a browser starts, and the short box when its extension checks in. Once for each browser stays the default.

### 1.90.221
- Browser extension popups, as IDM's after its setup: each browser you open (Chrome, Edge, Brave, Opera, Vivaldi, Firefox) gets a window with a picture of its extensions page and the steps to add SDM's extension; when the extension is added, IDM's short "browser integration" box says so. Options › General › Browser extension popups: Once for each browser (default, as IDM), After every install and update, or Never.
- The windows most people see now take the window colour without "Also colour more": Quick Update (in native windows it had no colour at all), SDM updates, Check for IDM updates, Update supported sites, Duplicate link, New / Edit category, Move to queue, New queue, the small input boxes and the new browser popups.

### 1.90.220
- Check for SDM updates: in Help (above Check for IDM updates) and in About, beside Check for IDM updates. One Quick Update box while SDM looks on GitHub (the newest Release first, then the files on SDM's page). When there is a new version, SDM updates shows what is new: Update now downloads the update in SDM's download window (as IDM's QuickUpdate; it is not added to your list), checks its signature and starts it; your settings and downloads are kept and the downloaded file is deleted afterwards. Cancel asks, as IDM does, whether you are sure. When there is none, Quick Update says you are using the latest version.
- SDM checks for updates by itself once a week, as IDM does, and shows the window only when there is a new version. Options › General › SDM updates: Never, Every day, Every week (default) or Every month, and Hide "Check for SDM updates" / "Check for IDM updates" in Help and About (off by default). When one of About's two buttons is hidden, the other is in the middle.
- Fixed: Options › General › Set password... fits its button.

### 1.90.219
- A Rename box in the download window (off by default; one option for web downloads in Options › Downloads, one for torrents in Torrent options › Other): type a new name and press Confirm to rename the file, or the torrent and its folder. The old extension is kept when you type none.
- Change the window colour automatically (off by default): View › Window colour › Change colour automatically, or Options › General. Each time SDM starts, every 10 or 30 minutes, hour, 6 hours, day, or a custom time; from the colours, styles and rainbow styles you tick. A colour keeps your shade unless you tick Mix shades. Light and dark stay as you set them.
- The source code of the FFmpeg in SDM's setup is now a download of its own next to the Setup on SDM's GitHub page (SDM-FFmpeg-Source), as FFmpeg's GPL licence asks. The setup's licence page and Help › External tools say where it is, and the Third-party software list in this README now names every bundled program.

### 1.90.218
- Clearer settings. In Torrent options, a box greys while its tick is off (what you typed stays), and the share ratio, its minutes and "When the share limit is reached" grey unless you choose to share until a ratio. While torrent support is off, a line above Torrent support… says your settings apply when you turn it on. The Speed Limiter and Options › Connection say that "Limit all downloads together" and "Full speed while I'm away" work only while the Speed Limiter is on. In Options, a tick whose line holds a number box no longer looks greyed while unticked.

### 1.90.217
- Speed Limiter settings and Options: "Full speed while I'm away from the PC" is no longer greyed while the Speed Limiter is off, the same as "Limit all downloads together" (it simply does nothing until the limiter is on). Torrent RSS feeds: "Also add what is in the feed now" says on its line that it only works when adding a feed.

### 1.90.216
- View › Dark Mode support shows a small picture of SDM's window in the colour you've chosen: On in dark, Off in light, Follow Windows half of each. They change as soon as you pick another colour, in every window mode. The README has new pictures of SDM and an updated feature list. Every window now takes your window colour: Choose videos, Download a part of the video, Torrent options, Add torrent and Torrent speed limits always, and all the others (Quick Update, the tools and torrent windows…) with "Also colour more of SDM's windows", which now works in SDM's own and Edge windows too. Help's external tools can go in two submenus, video and image, each with its own option (off by default).

### 1.90.215
- View › Window colour shows a small picture of SDM's window next to every colour, shade and style (the dark pictures while SDM is dark); all choices kept. Menus can go down over the taskbar, so Help and Downloads no longer get scroll arrows on smaller screens. Help has a line before the external tools. Fixed: in SDM's own and Edge windows the menus showed your saved choices only after Options was opened, and Help named the video Install / Remove lines "video and image".

### 1.90.214
- In Native windows mode every menu now opens straight under its title (a tall Help menu sometimes opened beside it). Help is shorter, with nothing removed: Capture for review › and Supported sites › are submenus, and the external tools' lines are always shown, greyed when they don't apply (video tools, then image tools under a line). New option: Options › General › Put the external tools in a submenu (Help menu), off by default.

### 1.90.213
- SDM closes cleanly when Windows shuts down or restarts. New option: Options › Downloads › Keep the PC awake while downloads run (torrents too), off by default. With Windows' High contrast on, SDM shows its own windows in your contrast colours, and switches back to native windows when it's turned off. Torrent statistics are saved on Exit. New option: Options › General › Stop SDM's animations when Windows' "Animation effects" is off (off by default).

### 1.90.212
- Fixed: minimizing SDM minimizes only its main window; Torrent options, Add URL, Tip of the Day and other floating windows stay on screen and come back in front of SDM when you return to it.

### 1.90.211
- New: SDM's own torrent tracker (Torrent options › Connection › Run SDM's own tracker on port, off by default), for sharing torrents you make with Create torrent…. Fixed: in Native windows mode, Torrent options and other windows come back in front of SDM after switching programs, and closing one no longer restores a minimized SDM.

### 1.90.210
- Setup: unticking Turn on torrent support on an installed SDM asks whether to turn torrents off completely or to Ask. Either way torrents stop running and nothing is deleted. The Help's torrent pages name the real menus (Tasks › Torrents).

### 1.90.209
- New: Help › Remove external video tools… and Help › Remove external image tools… remove only their own tools; Options › Downloads › Remove external tools… has a tick for each. Setup: unticking External video tools on an installed SDM removes them (it asks first); the options page says when SDM is already installed. Tip of the Day's border is even. The Help now covers torrents, the external tools, Download images, unpacking, packages, the password lock, the Help menu tools and checking your download.

### 1.90.208
- Fixed: Check for IDM updates showed Quick Update three times before its window; Quick Update's bar now goes to the end and back until the answer comes. Fixed: Help › Install external image tools… re-downloaded every tool and left gallery-dl out; it now installs only what is missing. The tools window names the tools it updates. Options: the Keys... button is beside its text again, and File types, Sounds and Sites Logins are one page each.

### 1.90.207
- New: Tasks › Download images from a page (and a browser right-click item) saves a page's pictures in a folder named after the gallery, using gallery-dl. New: Options › Connection › "Download only through my VPN", with a kill switch and optional encrypted DNS. New: RSS download rules for torrents (From episode, Add them stopped, Test…). Low memory mode gives memory back at once and can make torrents use less memory too. New: unpack zip, 7z and rar files (right-click › Unpack, or automatically when they finish, off by default), with an unpacking window. New: link packages (a Package box in Add URL and Batch download; Categories › Packages). New: a password lock (Options › General, and Lock SDM in the tray). New: "Full speed while I'm away from the PC" in Speed Limiter settings (off by default). Torrents: rename files and folders, an HTTP Sources (web seeds) tab, Torrents › Log…, and a smaller engine (11.6 MB). The public checksums are signed with minisign. The download window's N. column can be hidden. The Game colours styles were removed. Fixed: RSS feeds were checked while torrents were off, some text was hard to read on some window colours and styles, and some windows went blank for a moment when switching tabs.

### 1.90.206
- New option: Options › General › Appearance › "Give the other windows the main window's look" (off by default). Fixed: with a Rainbow or Game colours style, the main window kept a little memory each time it closed. Speed Limiter settings shows whether the limiter is on and no longer turns it on by itself; greyed-out options keep their tick.

### 1.90.205
- Fixed: after a VPN change in Torrent options, torrents could stay stopped until the next torrent action. An automatic test system now checks every release before it is built.

### 1.90.204
- 23 new window styles in View › Window colour: Rainbow (16, and 2 dark ones) and Game colours (5), each with a dark version, in every window mode, with easy-to-read text. Options › General › Windows says which window types use more memory and which are for developers.

### 1.90.203
- Torrents: tags, a connection dot and session totals in the status bar, a Statistics window, Run a program when a torrent is added or finishes, excluded file names, and a choice for the Add Torrent and Torrent Options buttons.

### 1.90.202
- Torrents: encryption (off / prefer / only encrypted), SOCKS4 and HTTP proxies, Quick preview (the start and end of each file first); Torrent options fit the window again.

### 1.90.201
- Torrents: super seeding, pre-allocated disk space, a ".!sdm" ending on unfinished files, a connection limit for all torrents, upload slots, PEX on/off, anonymous mode (all off until chosen).

### 1.90.200
- Torrents: file priority like qBittorrent's (all files at once, the first ones get most of the speed); Edit trackers and Block this peer take effect at once.
- Setup greys out "Open magnet links…" until torrent support is ticked; Add Torrent shows only while torrent support is on.
- Fixed: Stop Queue's ▾ menu greys out idle queues when "Grey out unavailable commands" is on.

### 1.90.199
- Torrents: file priority, Force start / Force recheck beside Resume and Stop, queue order, Edit trackers…, Block this peer, folders by status and by tracker, DHT nodes in the status bar, RSS "each episode only once", queued torrents in the Scheduler, the watch folder deletes added .torrent files.
- Toolbar buttons keep their spacing (extra ones go in the » menu); Add Torrent appears once you use torrents.
- Fixed: unticking a file on a finished torrent stopped it; the radio recording time limit in Options was drawn over itself.

### 1.90.198
- Torrents: RSS feeds, watch folder, Create torrent…, queues and a running limit, alternative speed limits on a schedule, sharing time limit, SOCKS5 proxy, IP lists, DHT / local peers / uTP switches, extra trackers, category folders, a folder for unfinished torrents, Add peers….

### 1.90.197
- Torrent options in tabs, the same size as Options, with no scrolling.
- The same torrent menu in every mode (adding a torrent while off asks to turn torrents on); IDM's split highlight on the arrow buttons.
- Fixed: hidden toolbar buttons still showed in SDM's own windows.
- Optional Torrent Options toolbar button and optional full toolbar button names (both off by default).
- Opening Speed Limiter settings from the status bar no longer ticks "Turn the Speed Limiter on now".

### 1.90.196
- Click the status bar's speeds to change the speed limits (web downloads and torrents).
- Every torrent item in Add Torrent ▾ and Tasks › Torrents ›; Add Torrent always on the toolbar (can be hidden).
- Torrent options › Connection: maximum connections per torrent, UPnP / NAT-PMP, turn off uploading, random port.

### 1.90.195
- Fixed: after turning torrent support off, every column in the main window showed the file name.

### 1.90.194
- Torrents can always be turned back on (Tasks › Torrent support… stays after "Never"); Add Torrent asks instead of doing nothing; "Never" is now "Never (turn off)".

### 1.90.193
- Window colour: the first choice is now "Default SDM look (IDM)"; the Windows 11 style looks more like Windows 11.

### 1.90.192
- Window styles take each system's own window colours: XP blue is blue; new XP olive green and Windows 11 styles (11 styles).

### 1.90.191
- Right-clicking the column titles in the main window opens the column menu (show or hide columns, Columns…) instead of the download menu.

### 1.90.190
- Fixed: a click on a download window's tab could switch SDM's native windows off for the rest of the run (it looked like a freeze). A freeze watch now writes any freeze of SDM's windows, and its cause, to app.log.
- Faster: far less memory with many connections; big lists stay smooth; memory given back after YouTube work.
- Torrents remember their peers and reconnect faster after a restart.
- YouTube downloads no longer fail when SDM runs from Program Files (yt-dlp's temporary files); app.log no longer fills up with "mp3 next" lines.
- Window colours: 58 choices (Pale and Deep shades, Gold, Silver, and nine styles: XP blue, XP silver, Windows 98, 2000, 7, 10, Mac, Linux Mint, Ubuntu).
- Tray menu: Support SDM….

### 1.90.189
- The browser right-click menu always shows all five SDM items (Download with SDM, Download with browser, Download all links, Download selected links, Download playlist), wherever you right-click. Selected text no longer shows only "Download selected links".
- Code cleanup: unused code removed, one copy of the browser extension, tests that need missing sample videos skip.

### 1.90.188
- Torrent engine tuned as qBittorrent's: 5 s for peers to answer, at most 100 peers per torrent, 2 torrents checked at a time.
- Torrent support Off completely also hides the torrent columns; the native download window hides Cancel while seeding; a torrent's native Speed Limiter tab fits at high scales. Native torrent windows checked at every scale, light and dark.

### 1.90.187
- Fixes from a full test run and a check of every torrent window at every scale, light and dark: Stop seeding no longer wraps, a torrent's Speed Limiter and Options on completion tabs fit, Add torrent shows the whole folder on hover, torrent dates follow your date format, and the list redraws when only a download's server kind changes. No memory leaks found.

### 1.90.186
- Torrent right-click menu: Stop seeding, Recheck files, Force reannounce, Move files to…, Copy magnet link / name / info hash, Save .torrent file…, Speed Limiter…, Share ratio limit…, Options on completion…, Delete with its files….
- Torrent columns: Seeds / Peers, Upload speed, Share ratio and Uploaded.
- A torrent's own Speed Limiter (with an upload limit) and Options on completion (with "When it finishes": as in Torrent options, keep sharing, until a ratio, or stop).

### 1.90.185
- VPN for torrents: Torrent options › VPN keeps torrents on your VPN only (SDM picks it when it finds one), with a kill switch: if the VPN drops, torrents pause at once and carry on when it is back.
- Default app: Torrent options › Opening torrents, and one question after your first torrent: "Open .torrent files and magnet links with SDM?"
- Import from qBittorrent: Tasks › Import › Torrents from qBittorrent… adds its torrents (stopped), files where they are.
- Fixed: the status bar's torrent words now update by themselves.

### 1.90.184
- Torrents keep sharing (seeding) after they finish, shown in blue, with a Stop seeding button. A new Torrent options window (Tasks menu and Add Torrent's arrow) chooses: until you stop it, until a share ratio, or stop at once; plus torrent speed limits, saving and the listening port. The status bar shows torrent limits and how many are seeding. The torrent engine has SDM's icon.

### 1.90.183
- Torrents in SDM's own download window (as MDM): Download status, the bar and Pause / Cancel, with Files, Peers, Trackers, Pieces, General and Speed tabs underneath, and Download complete at the end. Follows Window colour and dark mode.

### 1.90.182
- Torrents: optional torrent support (asks first; On / Off completely). Add Torrent button and menu, Add magnet link, an Add torrent window with a file tree and search, a coloured Source column (Web / Torrent), a Torrents category, torrent-only speed limits, setup and uninstall boxes, and export to SDM list files, text and a folder for qBittorrent.
- Uninstaller: the .ef2 copy is skipped when its box is unticked.

### 1.90.181
- Window colour on the extra windows (Options' pages, Scheduler tabs, Site Grabber, Help, small windows) is now an option, Also colour more of SDM's windows, off by default, so windows look as in 1.90.179.

### 1.90.180
- Window colour now also colours Options' tab pages and small windows, the Scheduler's tabs, the Site Grabber's strips, Tip of the Day, message boxes, Help, Download panels, the Basket, Duplicate link, the links windows, Columns, Font, input boxes and the category window. Lists, text boxes and Help's pages stay white.

### 1.90.179
- Help › Support SDM… and a Support SDM… button in About.
- Low memory mode: in SDM's own windows, a download window hidden in the tray is closed after 2 minutes and opens again when needed.
- The capture pictures the new Server lines, the column menu and two window colours.

### 1.90.178
- Window colour (View and Options › General): 10 colours and their lighter versions for the main window, the download windows and the main dialogs; dark tints in dark mode.
- Download window: right-click the column titles to show or hide each column (can be turned off, as IDM).
- A new globe for "Unknown country", with a lighter globe in Options.

### 1.90.177
- Server line as Mister Download Manager: SDM's own icons for This computer, Local network and Unknown country; a Server line in Download File Info (on by default, can be turned off) and Properties; "Through a proxy (country)"; a CDN note and how the time was measured in the tooltip; near / far distances can be changed (80 / 200 ms by default).
- Up to 256 connections per download (was 128).

### 1.90.176
- Options › Downloads: new "Customize Start download dialog" Edit... window (as IDM); the start download dialog's four settings moved into it, nothing removed.
- New setting: Use "Details" view for "Save As" dialog (off by default).
- IDM capture: the Site Grabber's own window and tabs, the paused download window's tabs, each Scheduler queue and a small main window.

### 1.90.175
- Confirmed on a real PC: no memory leaks in any window mode (all 75 memory checks pass).
- Edge windows: "Workflow saved" and "Delete workflow?" are no longer too short and cut.
- IDM capture: each of several buttons with the same name is pressed (IDM's second "Edit..." in Options › Downloads).

### 1.90.174
- Memory check: a window that grows is checked again 12 times and fails only if it grows again; more windows checked; every SDM window checked here for leaks (none).
- New option (off by default): View › Grey out unavailable commands (as IDM; never greyed by doubt).
- Downloads: names taken from the part of a link that is a file name (e.g. ".../Game (Europe).7z/1792313906/"); failure lines keep only an error page's visible text.
- Edge windows: message boxes that came up blank are woken.

### 1.90.173
- Browser right-click menu: the same items as IDM's: "Download with SDM" on a picture or video, and "Download with SDM" / "Download all links with SDM" in a text box.

### 1.90.172
- IDM capture: Start no longer refuses after the close-IDM warning; SDM closes IDM and captures.
- SDM's own windows: windows a page opened close with Close / Cancel / ✕ (asked of SDM by their title token).
- Video menu: English subtitles are offered too when the site has them.

### 1.90.171
- IDM capture: SDM now really closes IDM before the capture (it did not recognise IDM's running process on some PCs).

### 1.90.170
- SDM's own windows: windows a page opened (Download complete, ZIP preview, Download all links, the basket, progress) close again with Close / Cancel / ✕; their WebView2 handlers are released; the memory check names the process that grew.
- IDM capture: SDM closes IDM itself after a warning, also while IDM is downloading.
- app.log: much less noise at start and from window fading.

### 1.90.169
- IDM capture: answers No to "Save the grabber project?", right-clicks IDM's notification-area icon (also under the hidden icons) instead of its taskbar button, and no longer repeats Site Grabber Step 4.

### 1.90.168
- IDM capture: no longer gets stuck when a sample download's "Download complete" box comes up over another window; the tray icon's menu is also asked for with the menu key.

### 1.90.167
- IDM capture: the Site Grabber's steps are pictured (the address went into the wrong box), the windows behind right-click menus' items are pictured, and the Options Edit buttons and the tray menu are reached.

### 1.90.166
- IDM capture: closes IDM's Tip of the Day, opens the tray icon's menu, pictures the Options windows behind greyed Edit / Browse buttons, and skips buttons that would change IDM's toolbar.

### 1.90.165
- Browser extension: the old plain mini panel for selected links no longer appears; only SDM's panel is shown.
- IDM capture: IDM's menu bar menus are now pictured (IDM is brought to the front first, or its menu is clicked), menus are pictured after fading in, and the paused / no-resume windows are reached.

### 1.90.164
- IDM capture hotfix: the backup needs about 125 MB instead of 33 GB and takes seconds; IDM is closed and started fresh for the capture and put back as it was; a failure box says how to restore by hand; the Help item is greyed when IDM is not installed.
- New: Help › Capture for review › Restore IDM from a backup…
- No memory leaks: opening and closing windows no longer grows memory in native, own or Edge windows, and the check is part of the window audit.
- Faster: long download lists are saved with much less writing; lists and windows in SDM's own and Edge modes sort, search and restyle faster.
- Fixes: Edge windows give the focus back to SDM when a dialog closes.

### 1.90.163
- Faster: SDM's own and Edge windows open sooner; Select all and Shift+click in long native lists about twice as fast; WebM/MKV videos with details are written to disk once; the progress bar's shine costs about half the CPU in SDM's own and Edge windows.
- New: a "Progress bar shine" slider (Off to IDM's); a » button for toolbar buttons that don't fit; Help › Capture for review › IDM capture for review (pictures of IDM's windows for a side-by-side review, with IDM's settings and download list kept safe).
- Fixes: the progress window's title bar buttons, windows that didn't close, focus after Edge dialogs, the dark Help scroll bar, "More SDM options" styling, and a blank Edge main window.
- Server country: rebuilt from ip-location-db's corrected server-country data.

### 1.90.162
- Faster everywhere: SDM starts sooner; long download lists (1,000–5,000) sort, search, scroll and refresh several times faster in every window; deleting many downloads writes the list once.
- Downloads: queues of small files no longer wait between files; a slow connection no longer holds up the end of a download; native progress windows use less CPU.
- Video: TS streams and "Save as MP4" are written to disk once (less free space needed); an HLS stream with a separate sound track is now named .mp4, not .ts.
- Windows and API: File Info opens at once; a memory leak in SDM's own windows is fixed; Export's OK button works in SDM's own and Edge windows.

### 1.90.161
- Duplicate downloads as IDM: a link that leads to the same file shows "Duplicate download link", duplicates are numbered name_2, nothing asks twice, and the "Save as..." box is now an option (off by default).
- More IDM features: no "Download complete" for queue downloads, clipboard catches ftp:// links, the "Parent web page" column, Windows-login (NTLM) proxies, an FTP proxy and SOCKS4/4a.
- Recording embedded videos with the recording bar at the video, as on other pages.
- Setup and uninstaller: "Start with Windows" unticked on a new install; the uninstaller can save your download list as an IDM .ef2 file too.
- Fixes and checks: the dark "Save as..." box, window sizes after a scale change, safer local API, and a capture that finishes and checks the video panel in every browser.

### 1.90.160
- Native windows everywhere: in native mode every action now opens a native window, Site Grabber included; native and SDM's own windows no longer need Edge.
- Green arrow in the title bar of the download window (native and SDM's own windows), drawn like IDM's; new option to keep it next to the tabs.
- Tasks › Export / Import: SDM download list, SDM settings and logs (zip) files; IDM and text imports only add, never overwrite.
- Setup and uninstaller: the familiar look of 1.90.159 with step circles and Show / Hide details, "Are you sure?" on Cancel, stopped pages, and the uninstaller can save your list, settings and logs to the Desktop first.
- Server country and distance in the download window, with the country's flag (on by default; colours can be changed).
- No disk space boxes as in IDM, for the temporary folder's drive and the drive you save to.
- Download File Info shows the size and time left at once; videos and MP3s are numbered name_2, name_3 instead of asking about duplicates.
- File type icons everywhere, a video address option with "Copy direct link", and About SDM's lines-of-code box.
- Browser extension: GitHub and GitLab file links download the file, links that need your login download correctly, "Download with browser" on the page menu, and the video panel placed correctly on more pages.
- Safety: saved passwords are masked, a full audit of SDM's local API, and backups of the download list and settings.
- Audits: every button in every window clicked in all three window kinds, light and dark, at every scale; contrast fixes; Options pages tidied.

### 1.90.159
- Options: no more stray lines from groups cut at page breaks; IDM's options first on page 1 of every tab; "&lt;&lt; Back" off the edge; new Time format (12-hour by default); window-kind options under their own headings; the Edge off-screen option removed.
- Date and time everywhere: shown dates, log lines and file names all follow Date format and Time format.
- Fixes from the 1.90.158 capture: the capture no longer stops at Edge's restart; menus fit; dark drop target and tree; error box icons; new Q column icons; a log line per picture.
- Capture checks: the same pictures in every window kind, plus automatic checks for edges, cut text, cut frames, colours and contrast.

### 1.90.158
- Capture windows for review: choose the window kinds and colours, the folder and the zip name. Native windows get the same pictures as the other kinds, the progress box counts only what you chose and stays on top, and every capture writes its own log.
- Fixes from the 1.90.157 capture: native window details, dark dialogs the same size as light ones, menus that no longer scroll, readable progress text, and a dark drop target.
- New options: date format (dd/mm/yyyy by default), and Edge windows opened off-screen until drawn. "Give memory back…" is off for new installs, and app.log grows to 2 MB.

### 1.90.157
- The rest of IDM's features: move several downloads to another folder; the User-Agent setting only for downloads you add; a silent /n command line; virus scanner presets; "*" and subtitle files in download panels; extension on/off per tab; Grabber file Properties and a Grabber Statistics window; Dial Up / VPN logins per connection (saved in SDM; optionally in the Windows phone book); connection timeout; Ctrl+click forces a download.
- Fixes: Capture windows for review works with native windows; the native Help menu has Capture; Options › General page 1 order; the real panel pictures.

### 1.90.156
- Native windows are the default for new installs (updates keep your choice); the tray's Windows › submenu; Options without the helper page; every native window checked and fixed in light and dark; Capture windows for review takes every native window.

### 1.90.155
- Every SDM window can be native (Options, Scheduler, Site Grabber, Help and all the small windows); Add URL opens without a helper page.
- Scheduler as in IDM: failed files go to the end of the queue and are retried; no "when done" action after you stop a queue; finished files only in synchronization queues; IDM's queue icons with the clock; drag and drop onto queues and within a queue.

### 1.90.154
- Fix: native windows: SDM closed while opening its main window (wrong values given to the Categories tree on 64-bit Windows).

### 1.90.153
- Fix: SDM no longer fails to open when Native windows is chosen (it falls back to its own windows; app.log records each step of the native start). More native windows; a switch for the memory savings (Options › General).

### 1.90.152
- Native windows (experimental): Options › General › Windows (and the tray menu) has SDM's own windows / Edge windows / Native windows; the first native windows use far less memory. Memory: SDM gives memory back when minimised or in the tray, and app.log shows memory per process.

### 1.90.151
- Options: &lt;&lt; Back fixed, page numbers. Video panel: IDM's size at any zoom, Panel size and Move freely options, 5 px snap. Dark progress colours, quieter app.log, Edge dark in captures.

### 1.90.150
- Capture windows for review: no longer closes SDM when an old setup is in Downloads; app.log records each capture step and the memory in use with every action.

### 1.90.149
- Sort arrow: always visible at the right edge of the sorted column's header (it was hidden in narrow columns), a green curved arrow with a darker head, as IDM's.

### 1.90.148
- Download progress window: optional Transfer rate, Time left and percentage columns for each connection (all off by default), with a choice of window width.

### 1.90.147
- Default button: every window's default button has Windows' blue ring (light and dark), Tab moves it; Options › General or View can switch back to IDM's look.

### 1.90.146
- Full audit: no crash, freeze, memory or speed problem found; fixes for dark mode (greyed-out buttons, Download complete), Add URL's More, a faster Font window, and a safeguard for Low memory mode's memory limit.

### 1.90.145
- Low memory mode: SDM's Edge windows get the same memory-saving browser settings as SDM's own windows, minimised progress windows close (the download goes on), the main window refreshes about half as often, and app.log records SDM's memory use once a minute.

### 1.90.144
- Duplicate download link: the window opens before SDM would give the same link a numbered name, also when the first one is still in Download File Info, and when File Info is off or the link is added with Download Later.
- Dark mode: every text checked for contrast; menu shortcuts, greyed buttons, selected rows, blue hints, small grey texts and the extension popup's record row are readable now.
- Capture windows for review: the counter uses the last capture's real number of pictures.

### 1.90.143
- Capture windows for review: a progress box with a green bar (as the Quick Update box), the windows closed as it goes, a window that takes over 60 s skipped, a frozen capture ended after 2 minutes with Try again, and the setup preview no longer stops at Install.
- Dark mode: About, Font, greyed fields and buttons in Options, the Grabber wizard, Add URL and the extension popup's IDM look (RELEASE-v1.90.143.md).

### 1.90.142
- Low memory mode (tray menu and Options › General, off by default, or on by itself above a memory level you choose): fewer and lighter browser windows, one video job at a time and a smaller engine when the PC is low on memory.
- Fixes after installing 1.90.141: the main window reloads itself if its page stops ("Out of Memory"), no second main window when Edge is slow, SDM's icon at once in Edge windows, dark mode in the main window and 10 dialogs, the drop target as IDM's, Download all links' size in Edge mode, Start in a File Info window left open over a restart, SDM's own windows right after a restart, error boxes as sentences, symbol fonts in the Font window, and the extension panel's site name on IP addresses (RELEASE-v1.90.142.md).
- New installs start with SDM's own windows and switch to Edge windows by themselves if those cannot open; the "could not open its window" error comes only when no browser can show SDM either.
- Capture windows for review: the browser extension's popup and video panel, a running download, and the setup's pages (the setup's new preview mode installs nothing).

### 1.90.141
- Faster: less work while idle; with many downloads the main window gets only what changed.
- Fixes from a line-by-line review of the whole code: a merge that could delete the files, AVI files over 1 GB, crashes on damaged media and pages, settings lost on restart, a clipboard that could stay locked, a Windows handle leak, live recordings that did not stop, and many smaller ones (RELEASE-v1.90.141.md).
- Progress window (SDM's own windows): its full height, and no dark line above the title bar buttons.
- Capture windows for review: many more windows, Windows' menus, both colours, both kinds of windows and a report.

### 1.90.140
- Progress window from Download File Info (SDM's own windows): Start Download now gives the window the progress title bar with the hide-to-tray arrow beside minimize, as IDM's; Download complete has no arrow.
- IDM download mode: a part file deleted or cut short between runs is downloaded again instead of stopping the join with an error.
- Settings: SDM keeps its own copy of the settings it is given (thread safety).
- Ogg Vorbis audio: the rarely used "floor 0" curve is decoded as the Vorbis specification says.

### 1.90.139
- Progress window (SDM's own windows): no longer 30 px too short; the connections list and the buttons are shown whole.
- Options pages: a label or small heading moves to the next page with its setting (Save to's "SDM temporary directory:" was left alone at the bottom of page 1).
- Site Grabber wizard as IDM's: no Help button (Help stays in its menu); in step 2 the "All files to the following folder" box is empty until that option is chosen.
- Help: Options › Save to explains IDM download mode.
- app.log: windows opened from inside SDM are no longer reported "BLANK" when they were drawn.

### 1.90.138
- IDM download mode (Options › Save to, off by default): each connection's part is kept as a separate file and the parts are joined when the download completes, as IDM does, in its own temporary directory. Off is SDM's own way (recommended): the file is finished as soon as the last part arrives, with no joining.
- Options folder boxes: the folder boxes in Options are grey with black text, and an empty box shows the folder it stands for instead of a hint.

### 1.90.137
- SDM's own windows: dialogs (Options, Add URL, File Info and the rest) again have only ✕, no taskbar button of their own, and give the focus back to the main window when closed; progress windows always have their buttons and a minimize button.
- Menus: a submenu (for example Speed Limiter, or On Double click in a download's right-click menu) opens right beside its line, also when the menu is too tall for the window and scrolls.
- Tasks › Fix MP3 covers for Windows… moved here from the Downloads menu.
- Help › Capture all windows: windows are captured at their real sizes, so Download All Links shows its Cancel button.

### 1.90.136
- Options: a tab's last page now starts where the page before it ended (like IDM) instead of repeating settings already shown (Downloads, General and Connection).
- Sites: CHZZK asks for its playlist the way yt-dlp does; Help › Supported sites › Test supported sites counts videos blocked for your country as Region-locked instead of Failed; new sample links for Al Jazeera, CBS News, IBM Video, STV Player, Red Bull TV and Česká televize.

### 1.90.135
- Sizes after converting: an MP3 made from a download or a sound recording, and a file saved as MP4, now show their own size in the list (they kept the size of the file they were made from). 1.90.135 also has everything in 1.90.134, which was not released on its own.

### 1.90.134
- Downloads › Fix MP3 covers for Windows… rewrites the tags of MP3s saved before 1.90.127 so File Explorer and Windows Media Player show their covers and titles (the sound is not changed).
- Covers for sound recordings: "Record only the sound" recordings and recorded radio / live sound get the page's picture (or a picture of the tab) as their cover; option in Options › Downloads, on by default.
- Site fixes: Dailymotion, CNBC, ITV, Olympics, DFB-TV and 9News readers; YouTube titles no longer come out as "(no title)".
- Add URL: the end of a long address no longer runs under the ˅ arrow.

### 1.90.133
- Add URL: a long address no longer shows a scrollbar inside the Address box or gets cut off at the top; several addresses (one per line) make the box grow again, up to 6 lines.

### 1.90.132
- Minimize, maximize and close show on the progress window's new title bar (in 1.90.131 SDM's own drawing covered them), and Edge mode makes sure IDM's windows have minimize and maximize (and every window with the new option).

### 1.90.131
- IDM's title bar on the progress window (SDM's own windows): a green arrow to hide it to the tray, then minimize, maximize and close. Minimize and maximize on the windows that have them in IDM (download complete, Download File Info and others), in both window kinds, and an option to give every window these buttons (off by default).

### 1.90.130
- The last four differences from the audit of 1.90.128: More >> greyed out on the last page of an Options tab, the Grabber settings at IDM's height, Close focused in the tools window, and 8 pt lists in windows of their own.

### 1.90.129
- Question boxes always show their buttons ("Save as..." over Download File Info had no Yes / No / Cancel).

### 1.90.128
- The external video tools window as previewed (in 1.90.127 it opened without its bars, table and colours as its own window).

### 1.90.127
- A new window for updating the video tools (progress bars, a row per tool, no "already in progress" error), MP3 covers that show in Windows (ID3v2.3), a site test that also tries yt-dlp, fewer pointless tries on pages without video, a clear message for Google Drive folders, "Download with SDM" on the selected-links panel, and the audit fixes (wider basket, Options pages, Help's size, panel samples).

### 1.90.126
- Switching windows reopens SDM only in the kind chosen (Edge or SDM's own; also "Reopen now" after a theme change), with downloads running on and their progress windows opened again; an automatic window failsafe; "Full uninstall" in the uninstaller; dialogs drawn as in 1.90.124 again.

### 1.90.125
- Fixes from the Windows tests of 1.90.124: menus switch on hover, a shorter File menu (copy and move items in a submenu, or in File with ▲ / ▼ if you prefer) that never covers the menu bar, dialogs appear only once drawn (no pop), the tray and basket menus follow the theme, the Reopen box also with SDM's own windows (no longer experimental), and Capture windows for review comes to the front and stops when its window is closed.

### 1.90.124
- Fixes from the first Windows tests: windows open smoothly at their final size (fade in/out), closing a dialog never sends SDM to the back, menus switch on hover, dark title bars stay dark (with a Reopen now / Later box), IDM's Download File Info and "Duplicate download link" box, the video panel list keeps its scroll, deleting retries files in use (and an optional Recycle Bin), SDM's own windows fixed and marked experimental, and Help › Capture windows for review.

### 1.90.123
- Every window copied from IDM (sizes, 8 pt fonts, spacing, buttons, wording) with SDM's extras on "More SDM options", Windows' own menus, no cut text or scroll bars, one Download complete window, dialogs that stay put, and options to remember where windows were. The video panel fades, stays above the video's corner, shows "Record this meeting" on calls and can record only the sound as MP3. Faster engine (instant Stop/Cancel, slow connections taken over, 32 connections for streams), dark title bars that work after a restart, and a new option for SDM's own windows with IDM's title bar.

### 1.90.122
- Windows open in place with their real name (no jump, no odd title for a few seconds), dialogs have only ✕ and SDM stays in front when they close, copy to clipboard always works, opened folders come to the front, the drop target is IDM's small box again, and title bars are dark in dark mode. Only one video panel after a reload, YouTube qualities show at once, video sites fall back to other ways before showing an error (and update the tools by themselves), and playlists and channels get every single-video option (quality up to 8K, MP4 or MKV, MP3 quality, subtitles and thumbnail).

### 1.90.121
- Every window matched to IDM's measurements (Options, dialogs, Site Grabber, About, Properties, Scheduler, main window, Choose videos), with SDM's own words and options kept. The Font dialog gets a Script box and "Show more fonts". Every download now grows its size and % as it goes, including "Download a part…", and the steps at the end show their own progress.

### 1.90.120
- Every window looks like IDM's: dialogs open as their own windows on top of the one that opened them, with one taskbar icon, no scroll bars and nothing cut off. The video panel is IDM's size on the player's top-right corner, with only one panel. "Download playlist…" and "Download all videos from this channel…" sit at the top of the menu and open the picker at once. Windows open in place at a fixed size, and blurry windows are sharp. New: stop the recording when the page opens another video, Help › Supported sites › Test supported sites…, YouTube's "confirm you're not a bot" check handled, and Intel graphics conversion fixed.

### 1.90.119
- Every popular and well-known site now has its own reader (about 230 more: sport, news, European, US, Canadian and Asian TV, music and podcasts, learning sites, video platforms and embedded players). A faster engine opens a separate connection for each part (Options › Connection). Recordings are converted with the graphics card, internet radio can be recorded, finished files get cover art, tags and chapters, "Download a part…" saves just part of a video, and MP3s can be made as VBR.

### 1.90.118
- About 95 more sites without extra tools (Google Drive, Dropbox, PeerTube, iHeartRadio, TuneIn, ESPN, NFL, Formula 1, The Guardian, Al Jazeera, Comedy Central, MTV, ITV, France.tv, Rai, RTVE, SVT, NRK, DR TV, ORF and more). YouTube's top-quality MKV rows download with all your connections when the external tools are used. A new option hides the recording bar from the page, and Stop in the download list now stops a tab recording. Recordings get AAC sound, and MP3s can be made from AC-3, E-AC-3, FLAC, ALAC and WAV without FFmpeg.

### 1.90.117
- About 90 more sites without extra tools (Arte, ZDF, ARD, Patreon, Apple Podcasts, NPR, Youku, TVer, Viu, and Pakistan and India news and TV sites among them), channel lists for X and Facebook, and subtitles on 20 more sites. Help › Supported sites › Update supported sites… lists the sites that failed and yt-dlp's fixes to copy. Live recordings with MP3 or AC-3 sound need no FFmpeg, MP3 conversion and YouTube puzzles are faster, and video and sound download at the same time.

### 1.90.116
- About 40 more sites without extra tools (Rutube, Telegram, Pinterest, TED, Internet Archive, Niconico, Bluesky, JioSaavn, MX Player, BBC, Sky News, RTÉ, CNN, CBC, ABC Australia and more), and "Download playlist…" / "Download all videos of this channel…" in the video panel, also on embedded players. YouTube no longer needs a browser open, HE-AAC sound is decoded by SDM, and Help › Check for IDM updates shows IDM's latest release notes to copy.

### 1.90.115
- More sites without extra tools: Bandcamp, Mixcloud, Streamable, Rumble, Odysee, VK and OK.ru, with albums, channels and user lists. MP3s from Vorbis sound without FFmpeg.

### 1.90.114
- More sites without extra tools: TikTok (videos and profiles), Instagram, X, Facebook, Reddit, Bilibili (videos, parts and uploads) and SoundCloud (tracks, sets and profiles).

### 1.90.113
- The external video tools are your choice: a "(recommended)" box in the setup, and Remove / Download / Repair in Options › Downloads. Without them SDM uses its own code only.

### 1.90.112
- Quality choice on DASH sites: a site that streams with DASH is saved in the quality you choose, and the video list shows each quality.

### 1.90.111
- Sites and lists without extra tools: YouTube playlists and channels, Twitch (videos, clips, live, from the start), Kick, Vimeo, Dailymotion and any page's own video, without playing it first.

### 1.90.110
- MP3s without the browser: SDM decodes AAC and Opus sound itself, and WebM tab recordings are saved as MP4.

### 1.90.109
- Fewer things need extra tools: videos and sound of different kinds are joined into one MP4, live streams with separate sound are recorded, ended streams are recognised, and MP3s keep the song's details. Dropped near the video's top-right corner, SDM's video bar clicks into place.

### 1.90.108
- Recordings and live streams without extra tools, everywhere: Firefox tab recordings are saved as MP4, a continued recording shows when nothing was recorded, and HEVC live streams are saved too.

### 1.90.107
- Every site without extra tools: with the new video engine options (testing), videos on other sites are downloaded from the stream the page plays, in the quality you choose.

### 1.90.106
- YouTube without extra tools: with the new video engine options (testing), YouTube videos, qualities, subtitles, MP3 and live streams work without any extra program; your browser helps with YouTube's player.

### 1.90.105
- Dialogs as real windows: Options and the other dialogs open as their own windows that can be moved anywhere on the screen (Options › General to switch back).

### 1.90.104
- MP3 without extra tools: SDM has its own MP3 encoder; with the new engine options (testing), or when FFmpeg is missing, MP3s are made by SDM with the help of your browser.

### 1.90.103
- Live streams without extra tools: with the new video engine options (testing), live streams on any site are recorded from what the page plays, saved as MP4 and continued by SDM itself.

### 1.90.102
- Recordings without extra tools: with the new video engine options (Options › Downloads, for testing), tab recordings are made as MP4 directly and finished and joined by SDM itself, with nothing re-encoded.

### 1.90.101
- Own file checker: the length, start time, codec and picture size of video files can be read by SDM itself (first step of a mode that needs no external video tools; not switched on yet).

### 1.90.100
- Video panel on top: in Chrome, Edge and Brave on Windows, SDM's video panel can show as its own small window on top of another program's panel that covers it, looking and working exactly the same (an option in Options › Download panels turns it off). In Firefox it moves beside the other panel instead.

### 1.90.99
- Starts by itself: the browser extension starts SDM when you use it (video formats, downloads, Record this tab) - no "Start Smart Download Manager" messages.
- Record this tab: record live calls (Google Meet, Teams, Zoom…) from the page panel or the toolbar icon, as MP4, with your microphone; nothing is lost if the tab closes, and "Continue recording" joins the parts.
- Panel tip: says how many files the list has ("(5 files)").
- Setup: installing while SDM is still closing no longer stops with "Error opening file for writing".
- Export: every export opens the Save As window to choose where it goes (Tasks › Export could silently do nothing).
- Menus: a long menu opens under its title instead of covering it.
- Basket: always opens at its own small size, not the size Edge remembered.
- Tasks menu: both baskets show a tick while open.
- Browser panel: no "not supported for video download" error on pages like Google Meet; just their files.
- Drop target: smaller, with a little title bar and ✕.
- Queues: "Main download queue" in full in every queue list.
- Options tabs restyled (flat, lighter); the window fits a 1080p screen at 150%, and each tab's extra SDM settings are at the end of the tab.
- Columns window redone; greyed-out buttons in Options look greyed out.
- Dialogs: compact standard sizes and a consistent Windows look for Add address, Batch, Customise Toolbar, Download panels, Progress dialog, Scheduler (SDM extras at the end of the Schedule tab), File Properties (a failed download shows the full Result and Details), the Site Grabber wizard, window and settings, and the other small dialogs. No setting was removed.

### 1.90.98
- Customize download panels fits without scrolling and shows the same panel pictures on both tabs.
- Options: the General category's Edit button is greyed.
- Browse opens Windows' "Select a Folder" window.

### 1.90.97
- Download complete: the standard dialog font, flat read-only boxes and the full path of the saved file.
- Progress window: Save To is shown from your user folder.

### 1.90.96
- Progress window: every tab the same height (Options on completion no longer pushes the connection list out), a short Save To, a greyed speed box while the limiter is off, the standard dialog font, three-decimal sizes and speeds, slimmer bars and a solid connection list.
- Checkboxes use Windows' own blue.
- Download panel tooltip shows the file type and length, or how many files were found.

### 1.90.95
- Cancelling a download you asked for no longer offers to add its address to the exceptions.
- Menus: the video menu and the toolbar popup use a smaller, standard menu font with compact rows.

### 1.90.94
- Download panels: smaller mini panel, smaller ? and ✕ on the full panel, a pressed look on every button, and an option to use the mini panel for sound or video a page plays in the background.
- Message boxes: "Cancelling an automatically started download" fits its contents.

### 1.90.93
- Download bar on pages that play sound: always the full bar; its menu opens upwards from the bottom-left corner; "Download audio from this page" for audio files, "Download video from this page" for streams; appears on WhatsApp Web without moving the mouse. The toolbar popup follows the chosen panel look.

### 1.90.92
- Paused downloads: the progress window shows "Pause", keeps the last speed and time left, and keeps its green bar and moving light.
- Progress bar: dark green with a soft moving light.
- Download bar: appears on WhatsApp Web and other pages that play sound, A quick drag moves it again.

### 1.90.91
- First start: after a fresh install, the main window opens medium-sized, right of the screen centre, instead of full screen.
- Download complete: the box keeps its compact size, with no empty space under the buttons.

### 1.90.90
- Video panel: clicking "Download this video" (or ▶ in mini mode) opens the menu again.

### 1.90.89
- Video download bar: sits on the video's top edge, fades when idle, can be dragged (remembered per site) and is always in front. The menu lists every quality from 144p to 4320p, subtitles, MP3 and M4A, with length, bitrate and size on other sites. Two looks (SDM or classic) or Off.
- Audio pages: audio is found without playing it; one file downloads straight away, several show a list. Captured streams are named after the track.
- Download all: opens the links window with everything unticked; OK starts the ticked files.
- Toolbar button: click a row to download it; the icon shows how many media files the tab has.
- WhatsApp Web, Telegram, Mega: files the page builds itself are left to the browser, so nothing is saved twice.
- Delete: a tick box also deletes partly downloaded files (.sdmpart, .part and stream pieces); SDM waits for yt-dlp to stop first.
- Categories: right-click for Browse, Properties, Add category and Delete; built-in categories can be deleted.
- Download File Info: offers to create a missing folder; Download Later asks which queue; a page that can't be downloaded says why.
- Keys: combinations of special keys, plus two new options.
- Download limits: a warning box with a countdown before downloads are stopped, and when they'll resume.
- Temporary directory: Browse works when the box is empty, and the box shows where the parts go.
- Site Grabber: Add Filter opens a list of named filters (name and mask) you can add to, edit and delete; Grabber Settings is in the wizard's Options menu.
- Only one SDM: clicking the icon quickly several times no longer opens a second window; the first start opens a medium-sized window.
- Command line: /d URL with /p folder, /f file name, /n (no questions), /a (add only), /q (exit when done), /h (hang up when done), and /s to start the main queue.
- Site Grabber offline browsing: links in downloaded web pages can be changed to open the downloaded files, when the downloads finish (even after the window is closed), on Stop, from Options, or after a scheduled run.
- Site Grabber manual login: log in to a site in your browser and the Grabber uses that login for the site; logout pages are never opened.
- Options: a new layout with an icon on each tab and the extra settings grouped at the end of each tab; up to 128 connections; proxy per protocol and an Advanced box; Windows dial-up and VPN connections listed; speed limit per file (or for all downloads together).
- Add URL, Add batch download, Category, Scheduler: simpler boxes, with the extra choices under More SDM options; several "when done" actions can be ticked.
- Browser right-click menu: all items in one submenu.
- Faster start: no pause when Download File Info opens or Start Download is pressed.
- Site Grabber: new toolbar and tree icons, a resizable window, a new picture, and several wording fixes.
- Live streams: record the whole stream from the start or from now, at best quality or any quality the stream has down to 144p; catch-up is capped at 16 connections by default.
- Windows: dialogs open at compact, consistent sizes with matching title bars; the progress bar shines while downloading; the connections table lists every possible connection; "No" resume capability is shown in red.
- Download complete: drag the picture at the bottom right to drop the file anywhere.
- Download panels: "Show download panel for protected content" now hides the panel on DRM-protected videos when unticked.
- Download complete boxes stack, one per download.
- Icon: fills the whole square at every size.
- Wording: menus and options use shorter, consistent names; the browser menu says "Download with SDM".

### 1.90.88
- Open: never greyed out; a finished file opens, any other download shows its progress window.
- List progress bar: every download has a bar with its percentage or state in the Status column, as in its progress window.
- Drop target and floating basket: no longer open full-screen; the drop target is a small picture you drag to move, double-click to open SDM, right-click for more.
- One main window: clicking the icon quickly several times, or Open from the tray while downloading, opens only one window.
- Move/Rename: opens the Windows Save As box and works on unfinished downloads too; the partly downloaded file moves along and the download carries on.
- Browser menu: right-clicking a page shows a Smart Download Manager submenu with Download (the page) and Download all links; Download all links now also works in tabs opened before an extension update.
- Download All Links window: Download from, Save to and Link Text columns, a warning when nothing is ticked, and a choice of queue (with Start queue processing) after OK.
- Site Grabber: Run site grabber is in the Tasks menu next to the batch items; step 2 shows the category folder and can keep the site's subfolders; step 3 explores the whole main domain by default.
- Batch download: OK shows the list of files, checked against the server (missing ones are unticked), with a file-name pattern and a choice of queue.
- Icon: slightly bigger, using all the room in the square.
- Video-tool check: Refresh status runs the check again.

### 1.90.87
- No lag while merging, converting or saving: these steps now run at low priority, so the computer stays responsive; they still run at full speed when it's otherwise idle. A switch in Options › Downloads turns this off.
- Faster video joining: the built-in MP4 joiner reads in large blocks.
- A percentage for every step: stopping, merging, converting and copying all show how far they've got, in the list, the progress window and the taskbar button.
- Open while busy: Open shows the download's progress window while it's stopping, merging, converting or downloading.
- Lighter app: the download list only updates when something changed, and checks less often when nothing is downloading or the window is minimized.

### 1.90.86
- Look › Dark mode: View › Dark mode › On / Off / Follow Windows, and in Options › General › Appearance. Every window follows it.
- Look › Icons: the desktop and tray icons are the right size for each display scale.
- Look › Tray menu: Help, About, Speed Limiter, Show drop target, Restore and Exit; the tray icon can be hidden.

- Download list › Columns: a new order, plus Referer and Parent web page columns (off at first).
- Download list › Queues in the tree with their own right-click menu: Start now, Stop, Edit, Schedule, Delete, Create new queue.
- Download list › Import / Export: to and from .ef2 and text files, for a queue, the selection or everything.
- Download list › Built-in categories can be edited: file types, folder and sites.

- Browser › Download all links from a page into a window where you choose which to download.
- Browser › Download with browser in the right-click menu, and a window to choose which SDM items the right-click menu shows.
- Browser › Keys: choose a key (Alt by default; Ctrl, Shift, Ins or Del) that stops SDM taking a link, and one that makes SDM take it.
- Browser › Selection panel: full or small, for any site or listed sites only.
- Browser › Video panel: a minimum file size and sites where it isn't shown.
- Browser › Protected videos: SDM says plainly when a video is protected and can't be downloaded.
- Browser › Other browsers: add another browser (Vivaldi, Yandex, Brave…) and set its extension up.
- Browser › Proxy: Get System fills in the Windows proxy settings.

- Progress window › Minimize to system tray: hide a progress window while the download carries on; a tray icon lists the hidden downloads and brings them back.
- Progress window › Taskbar progress: the taskbar button fills as the download progresses.
- Progress window › Start minimized option.

- Expired links › Refresh download address: opens the page the download came from and picks up the new address when you start the same file in the browser. SDM also tries to refresh an expired address by itself first.

- Scheduler › Periodic synchronization: a queue re-checks its finished files and downloads them again when they change.
- Scheduler › Wake the computer from sleep to start a queue (off by default).

- Site grabber › New wizard with templates, a results window with thumbnails, link and folder views, statistics and a right-click menu, saved projects you can schedule, rename and delete, and a hidden-browser mode for pages built by scripts.

- Other › Virus checking: known scanners fill in their settings by themselves.
- Other › Live recordings: menu items say whether they create a new file or use the existing one.
- Other › Twice cancelled: cancelling the same address twice offers to stop SDM taking it.
- Other › Help: new pages for everything above.

### 1.90.85
- Small windows › Menus: a menu taller than the window scrolls, with ▲ / ▼ arrows.
- Small windows › Toolbar: the toolbar shrinks in steps instead of cutting buttons off: tighter spacing, then icons only (names on hover), then smaller icons.
- Small windows › Dialogs: every dialog fits the window, with its OK / Cancel buttons always visible.

- Queues › Order: a queue starts its oldest download first; downloads started by hand go first.
- Queues › Move higher / lower is greyed out when there is nothing to swap with.

- Site grabber › New option: "Also check links without a file extension (slower)" finds files behind links such as download.php?id=12.

- Live recordings › YouTube catch-up: recording a YouTube live stream from the start uses up to 8 connections. If YouTube refuses connections, SDM steps down to 4, then 1, by itself. Turn it off in Options › Downloads to use at most 4.

- Speed and logs › Faster start: SDM opens much faster with a long download list.
- Speed and logs › Action log: app.log records each action you take (never passwords or cookies).
- Speed and logs › Bigger log: app.log grows to 5 MB and keeps two older copies.
- Speed and logs › Restored files: the log notes when settings or the download list were restored from a backup.

### 1.90.84
- Installer › New setup wizard: install to any folder, desktop shortcut and Start-with-Windows options, an uninstall entry in Windows Settings, and Start menu entries for SDM and its logs folder.
- Installer › Update setup: a small SDM-Update that updates an installed SDM in place.
- Installer › Running SDM: the setup closes it normally, so downloads are saved first, and can move an existing installation to a new folder.
- Installer › Tools folder: the video tools are kept in a tools folder that the daily updater can update without admin rights.

- Live recordings › Clearer status: the list says "Recording stopped by you" or "Stream ended".
- Live recordings › Ended streams: when a stream has ended, Continue recording says so plainly for YouTube, Twitch and Kick, and stops offering to continue.

- Downloads › Redownload in the list's right-click menu: downloads a file again from the beginning.
- Downloads › Per-connection amounts are shown in KB until a part reaches 1 MB, then in MB or GB with three decimals.

- Help and diagnostics › Help › Open logs folder.
- Help and diagnostics › Help › About: shows SDM's version, folders and video-tool versions, with Copy diagnostics.
- Help and diagnostics › Crash notice: SDM tells you at the next start if it crashed.
- Help and diagnostics › Startup error: a clear message if another program is using SDM's network port, naming that program.

- Video tools › Advice on failures: when a failed download was caused by an out-of-date or missing video tool, the error says so and offers Update video tools now or Repair video tools.
- Video tools › Busy tools: a tool update blocked by a running download is retried once downloads finish.

### 1.90.83
- Cookie-protected videos: videos from sites whose links need the site's cookies now download over several connections instead of one.

### 1.90.82
- Start menu shortcut: SDM keeps its own shortcut there, so a pinned taskbar button keeps working after SDM closes and after updates.

### 1.90.81
- Start lines: the progress window's parts bar shows a red line where each part starts.

</details>

---

Copyright © 2026-present Smart Download Manager. All rights reserved.  
This covers SDM's own code. The third-party programs and parts it includes keep their own licences (see Third-party software above).
