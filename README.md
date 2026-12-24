# TorrentZ

A light torrent program for Windows with no ads, a clean glass window, and rules that help you stay on good terms with your sites. It has its own engine, built on libtorrent, and speaks Greek and English.

*Ελαφρύ πρόγραμμα torrent για Windows, χωρίς διαφημίσεις, με κανόνες για κάθε ιστότοπο, στα ελληνικά και στα αγγλικά.*

![A torrent downloading, with its pieces](pictures/pieces.png)

## Download

From [Releases](https://github.com/Nosfer82/TorrentZ-releases/releases/latest):

- `TorrentZ-Setup.exe` installs it for your user, without administrator rights.
- `TorrentZ-portable.zip` runs from any folder.

For Windows 10 and 11, 64-bit. This is an early version (0.1.0). The program is not signed with a paid certificate, so Windows may show "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**. The download page lists SHA-256 sums, so you can check your file.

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

## Good to know
- Not there yet: choosing one network, such as a VPN, for all traffic. If a VPN drops, TorrentZ goes on over the normal connection.
- Not there yet: download queues, a timetable for speed limits, and RSS.
- The installer works for one user, needs no administrator, and keeps your list when you update.

## Use it responsibly
Share only what you have the right to share. Some private sites accept only programs on their own list: check their rules before using a new program there.

## Licence

TorrentZ is free to use; the source code is not published. See [LICENSE](LICENSE), and [Licenses.txt](Licenses.txt) for the open-source parts inside it.
