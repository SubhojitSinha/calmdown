<p align="center"><img src="branding/Calmdown-branding.svg" width="220" alt="Calmdown logo"></p>

# Calmdown

Calm, focused reading for Markdown.

Calmdown is a Chrome extension (with a Safari version for the Mac) that shows `.md` files as a clean, easy to read page. It works with local files, whole folders and online links. You get themes, a table of contents, focus mode, your own notes, task lists, diagrams and math. It is made for reading long plans, specs and technical docs.

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Updating](#updating)
- [Safari version](#safari-version)
- [Usage](#usage)
- [Privacy and permissions](#privacy-and-permissions)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [License](#license)

## Features

Most features work in both Chrome and Safari. A few are Chrome only, see the [Safari feature table](#what-is-available).

**Reading**
- A table of contents on the side that follows you as you scroll. You can fold any section by its heading, and Calmdown remembers what you folded in each file.
- Eight themes: GitHub, Dracula and Monokai (each in light and dark), Sepia and System. Three page widths and adjustable text size.
- Text style: Google Fonts for text and headings, line, letter and paragraph spacing, and colours for headings, bold text, inline code and highlights.
- Your own themes: save a theme together with your text size, page width, text style and colours under a name. It then shows up in both theme lists, so you can switch your whole look in one click.
- Focus mode hides the top and bottom bars and fades everything except the section or paragraph you are reading.
- Read aloud reads the page to you, starting from where you are, and highlights the part being read. Code, math and diagrams are skipped. It uses the voices already on your computer, and you can pick the voice and speed in Settings.
- A bottom bar shows the number of headings, characters, reading time, task progress and how far you have read. Its quick buttons (focus mode, read aloud, theme, width, text size, table of contents) change only the current tab.

**Markdown support**
- Code colouring (the language is guessed if a block does not say), line numbers and a Copy button.
- GitHub style notes and warnings (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`).
- Math with `$...$` and `$$...$$` (KaTeX) and Mermaid diagrams. These load only for files that use them.
- Striped tables with a header row that stays at the top while you scroll. Wide tables scroll sideways in their own box.
- Footnotes that show their text when you hover over them.

**Notes and editing** (local files)
- Select some text, click **+ Footnote** and write a note. The text is highlighted and the footnote is added and numbered for you. You can remove it later from the same note.
- Tick a task checkbox and it is saved as `- [x]` in the file.
- An editor next to a live preview, with optional autosave. Before saving, Calmdown checks that the file has not changed on disk. If it has, it shows you both versions so nothing is lost. Line endings are kept as they were.

**Files**
- Open a single file or a whole folder. With a folder you get a file list, search across all files, and a quick file switcher that also shows recent files.
- Links to `.md` files open in Calmdown by themselves. This works for web addresses (including raw files on GitHub and GitLab) and local `file://` addresses. Files opened this way are read-only.
- Print or save as PDF with a clean, light layout.

## Requirements

- **Google Chrome**, a recent version. Other Chromium browsers such as Edge and Brave should work the same way, but they are not tested.
- **Safari 16.4 or newer on a Mac**, for the [Safari version](#safari-version).
- **[Node.js](https://nodejs.org/) 20.19 or newer** (22.12 or newer to run the tests), with npm. You only need this if you want to build Calmdown yourself.
- **Git**, if you want to clone the code.

## Installation

Calmdown is not on the Chrome Web Store yet, so you add it to Chrome yourself. It takes a couple of minutes.

### 1. Download Calmdown

Ready-made builds are published automatically on the **[Releases page](https://github.com/SubhojitSinha/calmdown/releases/latest)** every time the code is updated. You don't need Node or a build step.

1. Open the [Releases page](https://github.com/SubhojitSinha/calmdown/releases/latest) and scroll down to **Assets**.
2. Download the zip you need:

   | File | For |
   | --- | --- |
   | `Calmdown-chrome.zip` | Chrome (and other Chromium browsers) |
   | `Calmdown-safari.zip` | Safari on a Mac, see [Safari version](#safari-version) |

3. Unzip it. For Chrome, keep the unzipped folder in a place where it will stay, because Chrome loads the extension from it every time it starts.

The release named **Latest build** is replaced on every update, so it always holds the newest version. To build it yourself instead, see [Build from source](#build-from-source).

### 2. Add it to Chrome

1. Type `chrome://extensions` in the address bar and press Enter.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unzipped Calmdown folder, the one that directly contains `manifest.json`.
4. Optional: click the puzzle piece icon in the toolbar and pin **Calmdown** so it is always visible.

### 3. Allow local file links (optional, Chrome only)

To open `.md` files from `file://` links, or by dropping them onto a normal browser tab:

1. On `chrome://extensions`, click **Details** under Calmdown.
2. Turn on **Allow access to file URLs**.

You don't need this for files you open from the Calmdown menu.

### Build from source

The built files are not stored in the repository. To build them yourself:

```bash
git clone https://github.com/SubhojitSinha/calmdown.git
cd calmdown
npm install
npm run build
```

This creates a `dist` folder. In step 2 above, choose that `dist` folder. You can check your Node version with `node -v`.

## Updating

Download the newest `Calmdown-chrome.zip` from the [Releases page](https://github.com/SubhojitSinha/calmdown/releases/latest). Unzip it over your old folder (replace the files), then click the reload button on the Calmdown card in `chrome://extensions`. Your settings and recent files are kept. If you unzip it to a different folder instead, remove the old extension and load the new folder. Your settings will start fresh in that case.

If you build it yourself, run `git pull`, then `npm install` and `npm run build`, and click reload.

## Safari version

Calmdown also comes as a Safari extension for the Mac, built from the same code. Safari does not let extensions do some things Chrome can, so a few features are missing. They are listed below. The Safari version is new and has had less testing than the Chrome one.

### What is available

| Feature | Chrome | Safari |
| --- | :---: | :---: |
| Table of contents, folding sections | Yes | Yes |
| Themes, your own themes, text style | Yes | Yes |
| Focus mode, reading progress, bottom bar | Yes | Yes |
| Code colouring, math, diagrams, tables, footnote previews | Yes | Yes |
| Print or save as PDF | Yes | Yes |
| Read aloud | Yes | Yes (see note 1) |
| Open a single file (menu or drag and drop) | Yes, can be edited | Yes, **read-only** |
| Open a whole folder (file list, search, quick switcher) | Yes | **No** |
| Recent files list | Files and links | Links only |
| Edit a file, autosave, save | Yes | **No** |
| Add and remove footnotes | Yes | **No** |
| Tick task boxes (saved into the file) | Yes | **No** |
| Open an online `.md` address you type or paste | Yes | Yes (see note 2) |
| `.md` web links open in Calmdown by themselves | Yes | Limited (see note 2) |
| Local `file://` links open in Calmdown | Yes | **No** |

Features marked **No** are hidden in Safari, or show a short message saying they are available in the Chrome extension only. Safari does not let an extension save changes to a file you picked, and it has no folder picker, which is why editing, footnotes, task boxes and folders are missing.

1. Voices come from your Mac. If Safari turns speech off (for example in Lockdown Mode), the Read aloud button is hidden.
2. Safari asks you to allow Calmdown on each website. You can manage this in Safari Settings, under Extensions and Websites. Redirecting `.md` links automatically may need "Always Allow on Every Website".

### Install on a Mac

1. Download `Calmdown-safari.zip` from the [Releases page](https://github.com/SubhojitSinha/calmdown/releases/latest) and unzip it. You get `Calmdown.app`. Move it to your Applications folder.
2. The app is not signed with an Apple Developer certificate, so macOS blocks it the first time with "Apple could not verify Calmdown.app is free of malware". Allow it in one of two ways:
   - In Terminal: `xattr -dr com.apple.quarantine /Applications/Calmdown.app`
   - Or open **System Settings > Privacy & Security** and click **Open Anyway**.
3. Open `Calmdown.app` once. This registers the extension with Safari. You can close it afterwards.
4. In Safari, open **Settings > Advanced** and turn on **Show features for web developers**. Then choose **Develop > Allow Unsigned Extensions** and enter your password. Safari turns this off every time it quits, so repeat this step after you restart Safari.
5. Go to **Safari > Settings > Extensions**, tick **Calmdown**, and allow it on websites when asked.
6. Click the Calmdown button in the toolbar, then use **Open file** from the menu.

If the settings or buttons do not respond, try again with Lockdown Mode turned off for Safari, because it disables several web features.

To update, download the new zip and replace `Calmdown.app`.

## Usage

1. Click the Calmdown button in the toolbar to open it.
2. Open the menu (top left) and choose **Open file** or **Open folder**, or drop a `.md` file onto the page. `test/fixtures-sample.md` is a good file to start with.
3. Open **Settings** from the same menu to change the theme, fonts, spacing, colours, focus mode and read aloud voice. Picking a theme resets the text size, page width, fonts, spacing and colours to that theme's defaults. Changes you make after that stay until you pick a theme again.
4. To listen instead of read, click **Read aloud** in the bottom bar. The same button pauses and resumes, and **Stop** ends it.

**Your own themes**

1. In **Settings**, pick a theme and set the text size, page width, text style and colours the way you like.
2. Click **Save as theme** under the theme list and give it a name.
3. Your theme now appears under **My themes** in the theme list in Settings and in the bottom bar.

While one of your themes is selected in Settings, any change to its text size, width, text style or colours is saved to that theme. Use **Rename** or **Delete** under the theme list to manage it. To change which built-in theme it is based on, pick that theme, set things up again and save it under the same name.

To read an online Markdown file, just open its address, for example a raw file on GitHub. Calmdown opens it and asks for access to that site the first time.

**Keyboard shortcuts** (use Cmd instead of Ctrl, and Option instead of Alt, on a Mac)

| Shortcut | Action |
| --- | --- |
| Ctrl + K | Go to a file (folder files and recent files) |
| Alt + F | Turn focus mode on or off |
| Ctrl + P | Print or save as PDF |
| Ctrl + S | Save (while editing) |

## Privacy and permissions

Everything happens in your browser. Calmdown has no server and does not send your files anywhere. It only goes online when you ask it to:
- **Online Markdown links** are downloaded from their own website. Calmdown asks for access to each website the first time, using Chrome's normal prompt.
- **Google Fonts** are loaded only if you pick a font in Settings.
- **Read aloud** uses the voices on your computer by default. If you pick a voice marked "online" in Settings, the text is sent to that voice's provider to be spoken.

Permissions Calmdown asks for:
- `storage`: to save your settings.
- `webNavigation`: to notice when a tab opens a `.md` address and show it in Calmdown. Chrome describes this as "Read your browsing history". Calmdown does not read or keep any pages.
- Access to websites (optional): asked for one website at a time, only when you open a file from it.

## Troubleshooting

- **Chrome says the manifest file is missing**: you chose the wrong folder. Choose the unzipped Calmdown folder that directly contains `manifest.json` (or the `dist` folder if you built it yourself).
- **`npm install` or `npm run build` fails**: check `node -v`. You need Node 20.19 or newer. You can also skip building and download `Calmdown-chrome.zip` from the Releases page.
- **Local `.md` links or dropped files don't open in Calmdown**: turn on **Allow access to file URLs** (step 3 of Installation). This is Chrome only.
- **An online file doesn't load**: allow access when Chrome asks. If you said no before, open the link again to see the prompt again.
- **Changes don't show up after updating**: run `npm run build` again, reload the extension on `chrome://extensions`, then reload any open Calmdown tabs.
- **Safari says the app cannot be opened, or the extension is missing**: see [Install on a Mac](#install-on-a-mac). The app must be opened once, and **Allow Unsigned Extensions** must be on in the Develop menu (it resets when Safari quits).
- **Read aloud sounds robotic or there are few voices**: voices come from your computer. On a Mac you can add better ones in System Settings, under Accessibility, Spoken Content.
- **No Stop button in focus mode**: focus mode hides the bottom bar. Press Esc to leave focus mode, then use Pause or Stop.
- **Edit is greyed out**: you can edit local files opened from the Calmdown menu or dropped onto the Calmdown page. Online links and files opened from `file://` addresses are read-only. Hover over the **Read-only** label to see why. In Safari, editing is not available.

## Development

| Command | What it does |
| --- | --- |
| `npm run dev` | Rebuilds `dist` every time you save a change (reload the extension to see it) |
| `npm run build` | Checks the types and builds `dist` |
| `npm run typecheck` | Checks the types only |
| `npm test` | Runs the tests (Vitest) |

Built with Vite and TypeScript. Markdown is turned into HTML by markdown-it and cleaned by DOMPurify. The editor is CodeMirror. highlight.js, KaTeX and Mermaid handle code, math and diagrams.

**Project layout**

```
public/          manifest, background and content scripts, icons
src/viewer/      the main page: menu, settings, footnotes, folder mode
src/render/      turns Markdown into HTML
src/editor/      the editor and changes to the file
src/files/       opening files and recent files
src/state/       settings and saved view state
test/            tests and sample files
viewer.html      the main page layout
```

The `dist` folder is not stored in the repository. On every push to `main`, GitHub Actions runs the type check, the tests and the build (`.github/workflows/ci.yml`). If they pass, `safari.yml` builds the Safari app and publishes `Calmdown-chrome.zip` and `Calmdown-safari.zip` to the **Latest build** release.

Issues and pull requests are welcome. Please run `npm run typecheck` and `npm test` before you open a pull request.

## License

[MIT](LICENSE). Copyright 2026 Subhojit Sinha.
