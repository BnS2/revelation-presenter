<p align="center">
  <img src="docs/icon.png" width="112" alt="Revelation app icon">
</p>

<h1 align="center">Revelation Presenter</h1>

<p align="center">
  Songs, Bible passages, and slides for church services on the Mac,<br>
  with a preview the congregation never sees.
</p>

<p align="center">
  <a href="https://github.com/BnS2/revelation-presenter/releases/latest"><b>Download for Mac</b></a>
  &nbsp;·&nbsp; Apple Silicon &nbsp;·&nbsp; macOS 13 or later
</p>

<p align="center">
  or with Homebrew: <code>brew install --cask bns2/tap/revelation</code> (see <a href="#install">Install</a>)
</p>

![The Present screen: service order on the left, the next slide in Preview, and what the audience sees in Live](docs/screenshots/present.jpg)

## Highlights

- **Preview first, show second.** Every slide waits in Preview until you press Enter. The audience only sees what you send live.
- **Offline Scripture.** King James Version and Ang Dating Biblia (1905) are bundled. Show two versions side by side, or import GetBible JSON or Zefania XML files to add more.
- **Fast verse lookup.** Type `gen 1 4` or speak "John 3:16" to preview a passage immediately without changing the prepared service.
- **One reusable songbook.** Save a song once, reuse it every week, and see which services used it. Search a free lyrics database online before adding words to your songbook.
- **Bring what you already have.** Turn a Sunday PowerPoint into editable songs and readings, or bring in PDFs (including Canva exports), photos, and typed lyrics.
- **Simple and Canvas slides.** Type lyrics for automatic layout, or arrange text boxes and pictures on a canvas slide with layers and resize handles.
- **Free backgrounds and fonts.** Search CC0 pictures from Wikimedia Commons with credits, and use open-license fonts offline.
- **Your logo, whole.** Show your church logo on the blank screen or behind words without cropping, at the size, position, and background color you choose.
- **Optional AI slide drafts.** Connect OpenRouter (free models), Gemini, Groq, OpenAI, a custom endpoint, or local Ollama in **Settings › AI**, then draft quizzes, outlines, stories, announcements, and service drafts in **Add › Generate**. Quoted Scripture slides come from your installed Bible text.
- **Phone and tablet remote.** Control the service, preview slides, run a touchpad pointer, and search the Bible from a browser or the Revelation Remote app (Android and iPad).
- **Files and exports.** Sort Files by Name, Kind, Size, or Date. Export a service to PowerPoint or PDF, or share individual songs, decks, and readings as `.revelation`, `.pptx`, `.pdf`, or a ZIP.
- **Built for live services.** The Mac stays awake while presenting. If the TV sleeps or a cable comes loose, slides move to a window instead of covering your controls, then return when the display comes back.
- **Keyboard and clicker ready.** Space or Right Arrow for next, B to blank the audience screen, and `/` to find a passage or song.
- **Local by default.** No account and no subscription. One backup ZIP moves your library to another Mac.
- **Updates itself.** When a new version is published, the app offers it and installs it only when you confirm.

## A closer look

### Plan the service

Name your own groups (opening songs, Scripture reading, announcements), fill them from the library, and drag items into order. Clicking a slide only previews it.

![The Service screen with groups of songs and readings, and Amazing Grace previewed over a mountain background](docs/screenshots/service.jpg)

### Read in two languages at once

A reading can show one or two translations on the same slide, verse by verse, so the reader and congregation can follow along.

![Psalm 23 live in King James and Ang Dating Biblia side by side](docs/screenshots/present-bible.jpg)

### Browse and save readings

Pick a book, chapter, and verse range, then save it as a reading for this service or a later one.

![The Bible screen showing Psalm 23 with a verse range and Save as reading](docs/screenshots/bible.jpg)

### Keep one songbook

View every slide of a song at once, store a songwriter credit line, and see which services used it.

![The Songs screen showing Blessed Assurance, its three slides and the services that used it](docs/screenshots/songs.jpg)

### Find lyrics online

Search a free lyrics database by title, artist, or a line you remember, and review the words before adding them to your songbook. Songs already in your library are marked.

![Find lyrics online with two public-domain hymns found for "grace", one already in the songbook](docs/screenshots/lyrics.jpg)

### Pick a background

Browse CC0 backgrounds from Wikimedia Commons, download the ones you want, and apply them to every song or a single item.

![The template library with mountain, ocean, night sky and Bible backgrounds](docs/screenshots/templates.jpg)

<sub>Screenshots use public-domain hymns and Bible text (KJV, Ang Dating Biblia 1905) and CC0 backgrounds.</sub>

## Install

Revelation runs on Apple Silicon Macs (M1 or later) with macOS 13 or later. It does not run on Intel Macs.

With [Homebrew](https://brew.sh):

```sh
brew tap bns2/tap
brew trust bns2/tap
brew install --cask bns2/tap/revelation
```

Homebrew loads casks from other taps only after `brew trust`. Revelation updates itself, so `brew upgrade` skips it unless you pass `--greedy`.

Or download the latest `.dmg` from [Releases](https://github.com/BnS2/revelation-presenter/releases/latest). Companion **Revelation Remote** builds for Android (`.apk`) and iPad/iPhone (`.ipa`) are attached to each release.

Because the app is not signed with an Apple Developer ID yet, macOS asks for permission the first time you open it:

1. Open the `.dmg` and drag Revelation into Applications (Homebrew does this for you).
2. Open Revelation. When macOS says it cannot verify the developer, click **Done**.
3. Open **System Settings › Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to Revelation. Enter your Mac password.

From then on it opens like any other app.

## Songs

A new install starts with an empty songbook. To use songs another church has shared, choose **Import a songbook** on the Songs screen or in **Settings › Library**.

This repository only hosts the downloads. The app also checks here for updates.
