# TorrentZ

A light torrent program for Windows with no ads, a clean glass window, and rules that help you stay on good terms with your sites. It has its own engine, built on libtorrent, and speaks Greek and English.

*Ελαφρύ πρόγραμμα torrent για Windows, χωρίς διαφημίσεις, με κανόνες για κάθε ιστότοπο, στα ελληνικά και στα αγγλικά.*

![A torrent downloading, with its pieces](pictures/pieces.png)

## Install

You need Windows 10 or 11 (64-bit).

1. Download **TorrentZ-Setup.exe** from [Releases](../../releases/latest).
2. Open it and press **Install**. It needs no administrator rights and makes a shortcut on the desktop and in the Start menu.
3. Windows may say "Windows protected your PC", because the program is not signed. Press **More info**, then **Run anyway**.

**Without installing:** download `TorrentZ-portable.zip`, unpack all of it, for example on a USB stick, and open `TorrentZ.exe`. Its settings stay in the same folder.

**First start:** Windows asks once which program opens torrent files and magnet links; choose TorrentZ. It can bring your list over from μTorrent.

**Update:** TorrentZ tells you when a new version is out and installs it when you press Update; your list and settings stay. A portable copy opens this page instead. **Remove:** Windows Settings > Apps > TorrentZ.

*Εγκατάσταση: κατέβασε το TorrentZ-Setup.exe από τα [Releases](../../releases/latest), άνοιξέ το και πάτησε «Εγκατάσταση». Αν τα Windows δείξουν προειδοποίηση, πάτησε «Περισσότερες πληροφορίες» και «Εκτέλεση ούτως ή άλλως». Τα Windows ρωτούν μία φορά ποιο πρόγραμμα ανοίγει τα torrent· διάλεξε το TorrentZ.*

## What it can do

### Download and share
- **Add** torrent files and magnet links with the Add button, by dropping them on the window, or by opening them from the browser.
- **Choose files** before you start, change your mind later, and give each file a low, normal or high priority.
- **Room on the disk** is checked before anything is written.
- **Files already there?** They are checked and kept, and only what is missing is downloaded.
- **Watched folder:** new torrent files placed there are added by themselves, or after asking you.
- **Watch while it downloads:** pieces can come in order.

| | |
|---|---|
| ![Choose what to download](pictures/add.png)<br>*Choose what to download* | ![Downloading, with every detail](pictures/downloading.png)<br>*Downloading, with every detail* |

### See what is happening
- A clear list with speed, ratio and a small sign for each state: running, waiting, stopped or in trouble.
- **Details in seven tabs:** information, files, people, sites, pieces, speed over the last half hour, and a log. At the bottom or on the right.
- **Preview** films, pictures, sound and text inside the window, even before the file is complete. Films can also open in VideoZ, VLC or mpv.
- **Sort in more than 20 ways,** such as name, size, ratio, popularity, last used or time seeding, and filter by state, site or folder.
- **Messages** when a download finishes and the window is closed.

| | |
|---|---|
| ![Ways to sort](pictures/sort-menu.png)<br>*Ways to sort* | ![Choosing files later](pictures/files.png)<br>*Choosing files later* |
| ![Preview before the file is complete](pictures/preview.png)<br>*Preview before the file is complete* | ![What you can do with a torrent](pictures/menu.png)<br>*What you can do with a torrent* |

### Rules for each site
- **Stop seeding by itself** at a ratio, after some days, or when nobody has taken anything for a while. Files are never deleted.
- **Protection:** set the site's minimum time, and TorrentZ warns you before you stop or remove a torrent too early.
- **Never the last seed:** go on while there are few other seeds.
- **A site that says no** is not asked again and again. Its torrents stop, and you see its own words.

| | |
|---|---|
| ![Rules for each site](pictures/rules.png)<br>*Rules for each site* | ![Setting a rule](pictures/rule.png)<br>*Setting a rule* |

### Fix problems
- Missing files, changed files, a full disk or a silent site each get a plain explanation and the buttons that solve it: look again, choose the folder, check the files, or download the damaged parts.
- An unplugged drive is noticed, and seeding goes on by itself when it returns.
- Check, move or rename the files; change the site addresses; save the torrent file; copy the magnet link.

### Come over from μTorrent
- Brings the list with its totals, dates, folders and renamed files. It only reads μTorrent's list, and nothing is downloaded again.
- You choose which sites to move, and whether those that were running go on here.

| | |
|---|---|
| ![A problem, explained](pictures/missing.png)<br>*A problem, explained* | ![Moving from μTorrent](pictures/move-from-utorrent.png)<br>*Moving from μTorrent* |

### Light and private
- **Near the clock** it closes its window parts and uses little memory.
- **Speed limits** for everything or for one torrent, and a slow mode with one click.
- **Private torrents** never look for people outside their site. Personal keys in site addresses are hidden.
- **Honest:** it always says its real name to the sites and never pretends to be another program.
- No ads, no account, and nothing is reported to its maker.

### Make it yours
Greek or English; light, dark or as Windows; tinted, clear or solid glass; roomy or small rows; start with Windows; your own folder for new torrents.

![Settings](pictures/settings.png)

The torrents in the pictures are test files.

## AI agents

`TorrentZ.exe --mcp` is an MCP server: agents such as Claude can use the program through it, with nothing else to install. In an agent's settings: `{"mcpServers": {"torrentz": {"command": "C:\\path\\TorrentZ.exe", "args": ["--mcp"]}}}`.

It passes the agent's wishes on to the TorrentZ that is running, through a private pipe of Windows that no web page or other PC can reach. Agents can see the list and details, look at a torrent before adding it, start, stop, limit, move and check. Removing first says what would go, and files only go to the Recycle Bin; files that were there before the torrent, or are not chosen in it, always stay. They never get the personal addresses of your sites, and cannot make TorrentZ ask a site more often.

## Good to know
- Not there yet: choosing one network, such as a VPN, for all traffic. If a VPN drops, TorrentZ goes on over the normal connection.
- Not there yet: download queues, a timetable for speed limits, and RSS.
- The installer works for one user, needs no administrator, and keeps your list when you update.

## Use it responsibly
Share only what you have the right to share. Some private sites accept only programs on their own list: check their rules before using a new program there.

## Licence and legal

Copyright (c) 2026 Nosfer82. TorrentZ is free to use, privately and at work; the source code is not published. The terms are in [LICENSE](LICENSE), the licences of the open-source parts inside it in [Licenses.txt](Licenses.txt).

- **No warranty.** As far as the law allows, TorrentZ is provided "as is", and its author is not liable for damage or lost data that comes from using it. Rights that the law gives you as a consumer stay as they are.
- **What you share is your responsibility.** Download and share only what you have the right to. TorrentZ contains no torrents, no search and no list of sites, and does not encourage breaking copyright or the rules of a site.
- **Privacy.** Torrents work by connecting to others: the sites and the people who share the same torrent see your internet address. TorrentZ has no account and reports nothing to its maker. Once a day it asks GitHub whether there is a new version, which Settings can turn off.
- **Names and trademarks.** Windows is a trademark of Microsoft; μTorrent, VLC, mpv, libtorrent, Claude and other names belong to their owners. They are named only to say what TorrentZ works with or can be used instead of. TorrentZ is not made by, connected with or approved by any of them, or by any torrent site.

*Το TorrentZ είναι δωρεάν και παρέχεται «ως έχει», χωρίς εγγύηση, στο μέτρο που το επιτρέπει ο νόμος. Κατέβαζε και μοιράζου μόνο όσα έχεις δικαίωμα· η ευθύνη είναι δική σου. Οι ιστότοποι και όσοι μοιράζονται το ίδιο torrent βλέπουν τη διεύθυνση IP σου. Τα ονόματα και τα σήματα ανήκουν στους κατόχους τους· δεν υπάρχει σχέση ή έγκριση από αυτούς.*
