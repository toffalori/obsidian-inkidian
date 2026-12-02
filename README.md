# Inkidian for Obsidian

**Write in your Obsidian vault with Apple Pencil.**

![A handwritten lecture note in Inkidian on iPad, with a highlight, arrows and a sketched chart](https://raw.githubusercontent.com/toffalori/obsidian-inkidian/main/images/hero.jpg)

[Inkidian](https://inkidian.com) is a native iPad app for handwritten notes and PDF annotation. It saves everything as plain files in your vault, right next to your Markdown. This free plugin shows your handwritten notes in Obsidian on iPad, Mac, Windows and Linux. On the iPad, one tap opens a note in Inkidian so you can keep writing.

**[Get Inkidian for iPad →](https://inkidian.com)** Free for 14 days, then a one-time purchase.

## See it in action

![A handwritten note open in Obsidian; one tap opens it in Inkidian, Apple Pencil adds a line, and back in Obsidian the note is already updated](https://raw.githubusercontent.com/toffalori/obsidian-inkidian/main/images/demo.gif)

## Why Inkidian

- **Ink right under the tip.** Drawing plugins for Obsidian draw inside a web view. Inkidian is a native app built on PencilKit, the engine Apple uses in Notes and Markup, so the line stays right under Apple Pencil.
- **Your notes stay files in your vault.** Nothing to import, export or sign up for. Every note is an `.inkd` file next to your Markdown, and it syncs wherever your vault already syncs: iCloud, Obsidian Sync or anything else.
- **PDFs and images, annotated in place.** The ink goes into the PDF as standard annotations, so Obsidian, Preview and Acrobat show it too. For images, replace the original or keep a copy.
- **An open format.** `.inkd` is plain JSON with a public spec, so your notes stay readable, with or without Inkidian.
- **Private.** No account, no server. The plugin collects no data and never connects to the internet. Only the optional live preview talks to your paired iPad, over your local network.

![An annotated wireframe image in Obsidian, with red circles and notes written in Inkidian](https://raw.githubusercontent.com/toffalori/obsidian-inkidian/main/images/annotate.jpg)

![A meeting note in Obsidian that embeds the annotated wireframe](https://raw.githubusercontent.com/toffalori/obsidian-inkidian/main/images/embed.jpg)

## What the plugin does

- **Opens `.inkd` notes** in their own view, page by page, on the paper they were written on: blank, lined, grid or dots. Zoom with − and + in the bottom right corner, by pinching, or with Ctrl/Cmd and scrolling; drag with the mouse to move around.
- **Embeds notes** in Markdown with `![[Lecture 4.inkd]]`. The embed shows every page, one below the other; a note with one page is cropped to its handwriting.
- **Links in handwriting**: handwriting linked in Inkidian on the iPad (version 1.3 or later) is marked in purple; click it to open the linked note or web page, in a note and in embeds.
- **Search handwritten notes**: the command or its ribbon button (a magnifier over lines of text) finds the words written in your notes and opens the note at that line. Inkidian on the iPad (version 1.2 or later) reads the handwriting and saves the text in each note, so the search works on every device. Obsidian's own search only looks at Markdown, so handwriting shows up in this search, not there.
- **Edit in Inkidian** (iPad): the round nib button in the top right corner of a note, and of every embedded note, opens it in the app. Back in Obsidian, the note updates on its own.
- **Annotate in Inkidian** (iPad): the same button on PDFs and images, the file menu or a command opens them in the app. Every note that embeds the file shows the ink.
- **New note** command (iPad): starts a new note in Inkidian: in the open note's folder, a default folder, or where Obsidian puts attachments (setting **Location for new notes**). **New note at cursor** also embeds it where the cursor is.
- **Live preview from iPad** (Mac, experimental, off by default): what you write on the iPad shows up in Obsidian as soon as you lift the Pencil, before Sync brings the note. Turn it on in the plugin's settings and scan the QR code with your iPad. While it's on, the plugin listens on your local network and announces itself to your iPad with macOS's `dns-sd` command. Notes arrive encrypted with the pairing key and are only shown, never written to your vault.
- **Dark mode**: dark paper with light ink, or white paper, when Obsidian uses a dark theme.

## Get started

1. In Obsidian, open **Settings › Community plugins › Browse**, search for **Inkidian**, then install and enable it.
2. Get Inkidian for iPad at [inkidian.com](https://inkidian.com). It needs an iPad with Apple Pencil and iPadOS 18 or later.
3. In Inkidian, pick your vault folder once. From then on both apps work on the same files.

**Using Obsidian Sync?** Turn on **Sync all other types** in Settings › Sync so your `.inkd` notes reach your other devices. Obsidian uploads changes while it's open, so open it once after writing.

## The `.inkd` format

An `.inkd` file is plain JSON. The open specification is in [`format/SPEC.md`](https://github.com/toffalori/obsidian-inkidian/blob/main/format/SPEC.md), with a JSON Schema and sample files, so any program can read your notes, with or without Inkidian.

## Development

```sh
npm install
npm run dev     # rebuilds main.js on every change
npm test
npm run build   # type-checks and writes a minified main.js
```

To try it in a vault, copy `main.js`, `manifest.json` and `styles.css` to `<vault>/.obsidian/plugins/inkidian/`.

Releases are built by GitHub Actions: pushing a tag that matches the version in `manifest.json` publishes `main.js`, `manifest.json` and `styles.css`.

## License

[MIT](https://github.com/toffalori/obsidian-inkidian/blob/main/LICENSE)
