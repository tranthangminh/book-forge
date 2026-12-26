# Book Forge by Max

A Windows app that turns a book PDF into clean Markdown for editing or translating, then typesets the Markdown back into a print-ready PDF.

**[Download the latest version](https://github.com/tranthangminh/book-forge/releases/latest)** · [All versions](https://github.com/tranthangminh/book-forge/releases) · [Product page](https://tranthangminh.github.io/products/book-forge.html) · [Changelog](CHANGELOG.md)

![Markdown to PDF](https://tranthangminh.github.io/products/Windows%20Apps/Book%20Forge%20by%20Max%20-%20Markdown%20to%20PDF.png)

## Features

- **PDF to Markdown:** finds chapters and headings, splits long chapters, extracts images, rebuilds footnotes and removes page numbers and running headers.
- **Markdown to PDF:** nine book sizes, wider margins on the binding side, a table of contents with real page numbers, PDF bookmarks and running headers. Text is set in Lora, which covers Vietnamese.
- **Front matter editor:** edit the running header and the translator's note with a live preview.
- **Translation project files:** starts a glossary, style guide, character voices and context notes for each book.
- **QA Audit:** reports missing images and unclosed formatting, and compares the translation with the original.

## Install

1. Install [Node.js](https://nodejs.org/) 22.12 or later.
2. Download the `.zip` from the [latest release](https://github.com/tranthangminh/book-forge/releases/latest) and extract it.
3. Open `Book Forge by Max.exe`.

The app is not code signed, so Windows SmartScreen may show "Unknown Publisher". Choose **More info > Run anyway** to open it. Each release lists the SHA-256 of its file so you can check your download.

The full user guide, in Vietnamese, is in [for_zip/README.md](for_zip/README.md) and comes with the app.

## Requirements

- Windows 10 (1809 or later) or Windows 11, 64-bit
- .NET Framework 4.8, already included in current Windows 10 and 11
- Node.js 22.12 or later
- Microsoft Edge

## Build from source

```
cd for_zip\script
npm ci
cd ..\..
build.bat
```

`build.bat` compiles the app with the C# compiler that comes with Windows and packs the release `.zip`. Run the tests with `node --test "tests/*.test.js"`.

| Folder | What is in it |
| :--- | :--- |
| `src_Book Forge by Max/` | The Windows app (C#). `Common/` is shared with Auto Clicker by Max |
| `for_zip/` | Everything that ships next to the `.exe`: the PDF and Markdown engine (`script/`), templates and the user guide |
| `tests/` | Automated tests, not part of the release |

## Author

Made by [Trần Thắng Minh](https://tranthangminh.github.io).
