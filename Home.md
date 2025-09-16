**This Wiki is a work in progress**

**Contents:**
1. [What Is Print(Notes)?](#what-is-printnotes)
2. [Supported Devices](#supported-devices)
3. [Formatting Notes](#formatting-notes)
4. [Adding Metadata to Individual Notes](#adding-metadata-to-individual-notes)

---

# What Is Print(Notes)?

It is a note-taking app made with the inspiration for the layout from [Google Keep](https://www.google.com/keep) and with some of the functionality from [Obsidian](https://obsidian.md) with the goal of being an open source alternative that comes with cross-platform support, all built using [Flutter](https://flutter.dev).

# Supported Devices
Print(Notes) currently does or will soon support the following platforms:

**Android** - [latest releases](https://github.com/RoBoT095/printnotes/releases)

**iOS** - [Apple App Store](https://apps.apple.com/us/app/print-notes/id6740996365)

**macOS** - `coming later`

**Windows** - `coming later`

**Linux** - [latest releases](https://github.com/RoBoT095/printnotes/releases)

# Formatting Notes

Check out [Markdown Syntax](https://github.com/RoBoT095/printnotes/wiki/Markdown-Syntax) page for what formatting the app supports.

# Adding Metadata to Individual Notes

[Frontmatter Syntax](https://github.com/RoBoT095/printnotes/wiki/Frontmatter-Syntax) has all the supported tags and how to use them to further customize your notes.

# About Sketchpad

The sketchpad reads and writes data as JSON, but it is translated into BSON (binary version of JSON) to avoid making json files always default to sketchpad instead of text editor as `.bson` is a much more of an obscure file extension.