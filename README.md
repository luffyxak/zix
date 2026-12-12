<div align="center">

# Zix

Pack any folder into one self-contained HTML file you can open in a browser, with optional password protection.

[![CI](https://github.com/luffyxak/zix/actions/workflows/ci.yml/badge.svg)](https://github.com/luffyxak/zix/actions/workflows/ci.yml)
[![node](https://img.shields.io/badge/node-%E2%89%A520.6-339933?logo=node.js&logoColor=white)](#requirements)
[![runtime deps](https://img.shields.io/badge/runtime%20deps-0-brightgreen)](package.json)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

```bash
zix pack ./my-notes
# zix: wrote my-notes.zix.html (… KB, N files)

zix pack ./design --password 'hunter2' --title "Design v2"
# zix 🔒: wrote design.zix.html (… KB, N files)
```

The output is a single `.html` file that is its own viewer, with a file tree, search, rendered markdown, highlighted code and inline images. Email it, attach it, or put it on any static host. The person you send it to only needs a browser. There is no server, no tracking and no outbound request.

## Why

Sharing a folder of notes, code or design docs usually means spinning up a server, sending a zip the other person has to unpack and browse, or pasting everything into Drive, Notion or Confluence. With Zix the file you send is the site.

## Features

- One file out. Markdown, code and images are inlined into the HTML, and fonts come from the system stack, so nothing loads from a CDN.
- A folder tree with search as you type. Press `/` to jump to the search box.
- Markdown rendering for headings, lists, fenced code, tables, links, images, blockquotes, rules, and inline bold, italic and code.
- Syntax highlighting for JS, TS, JSX, TSX, Python, JSON, YAML, TOML, CSS, HTML and shell.
- Optional encryption with `--password`: AES-GCM-256 per file, key derived with PBKDF2-SHA-256 (210,000 iterations), decrypted in the browser.
- Light, dark or auto theme, set with `--theme` and switchable from the page.
- The generated page carries a Content-Security-Policy that blocks network requests (`connect-src 'none'`, images only from `data:`).
- No runtime dependencies, only Node's standard library.

## Install

> [!WARNING]
> Zix is not published on npm. The `zix` name on the npm registry belongs to an unrelated package, so don't run `npx zix` or `npm install -g zix`. Install from GitHub instead.

```bash
# run once, straight from GitHub
npx github:luffyxak/zix pack ./folder

# or install the CLI globally from GitHub
npm install -g github:luffyxak/zix
zix pack ./folder

# or clone and link it
git clone https://github.com/luffyxak/zix
cd zix
npm link
```

You can also run the entry file without installing anything: `node src/cli.js pack ./folder`.

## Usage

```
zix pack <path> [options]

Options:
  -o, --out <file>          output path (default: <name>.zix.html)
  -p, --password <pass>     encrypt the bundle with AES-GCM
      --title <text>        page title (default: input name)
      --theme <theme>       light | dark | auto (default: auto)
      --max-size <bytes>    skip files larger than this (default 5MB)
      --include <glob>      include patterns (repeatable)
      --exclude <glob>      exclude patterns (repeatable)
  -q, --quiet               suppress success line
  -h, --help                show this help
  -V, --version             print version
```

`<path>` can be a folder or a single file. Flags also accept the `--flag=value` form.

### Examples

```bash
# pack a notes folder into ./my-notes.zix.html
zix pack ./my-notes

# pack one file into ./README.zix.html
zix pack ./README.md

# encrypted, custom title
zix pack ./design --password 'hunter2' --title "Design v2"

# only markdown and js, skip anything under dist/
zix pack ./repo --include "**/*.md" --include "**/*.js" --exclude "**/dist/**"

# skip files over 1 MB
zix pack ./big-folder --max-size 1048576

# quiet, with an explicit output path
zix pack ./folder -q -o out.html
```

These names are always excluded: `node_modules`, `.git`, `.DS_Store`, `dist`, `build`, `coverage`, `tmp`, `out`. Files over the size limit are skipped and counted in the summary line.

More recipes are in [docs/USAGE.md](docs/USAGE.md).

## What gets rendered

| Type | How it shows up |
|---|---|
| `.md`, `.markdown` | Rendered to HTML |
| `.js .mjs .cjs .ts .jsx .tsx .py .json .yml .yaml .toml .css .html .htm .sh .bash .zsh` | Syntax highlighted |
| Images (`.png .jpg .jpeg .gif .webp .svg .ico`) | Inlined and displayed |
| Other text files (`.txt`, `.go`, `.rs`, `.java` and more) | Plain monospace |
| Anything else | Download link inside the page |

## Password mode and its limits

With `--password`, the HTML file holds only ciphertext.

- Key derivation is PBKDF2-SHA-256 with 210,000 iterations and a 16-byte random salt per bundle.
- Each file is encrypted with AES-GCM-256 and its own 12-byte random IV.
- The file's path is the additional authenticated data, so files can't be swapped between paths without breaking the tag.
- A small check token is decrypted first, so a wrong password fails fast with a clear message.
- Decryption runs in the browser, in memory, with WebCrypto.

This keeps a bundle private from anyone who doesn't have the password, in transit and at rest. It won't replace server-side auth, it can't revoke access once a file is shared, and a weak password can still be brute-forced offline, slowly. Use a long passphrase for anything sensitive. [SECURITY.md](SECURITY.md) has the full threat model and how to report a problem.

## How it works

```mermaid
flowchart LR
    A[Folder or file] --> B["pack.js<br/>walk, filter, classify,<br/>render markdown, encrypt"]
    B --> C["render.js<br/>inline the template"]
    C --> D[name.zix.html]
```

The output HTML contains:

1. A `<style>` block with the theme CSS.
2. A `<script type="application/json" id="zix-bundle">` block with the file manifest, plain or encrypted per file.
3. A small runtime script that builds the tree, opens files, handles search and theme, and asks for the password when the bundle is encrypted.

## Requirements

- Node.js 20.6 or newer, for the built-in WebCrypto API and `node --test`.
- Any modern browser to open the output.

## Development

```bash
git clone https://github.com/luffyxak/zix
cd zix
npm test        # node --test suite
npm run smoke   # packs examples/notes into tmp/notes.zix.html
```

| Script | What it does |
|---|---|
| `npm test` | Runs the test suite with `node --test` |
| `npm run smoke` | Packs `examples/notes` to `tmp/notes.zix.html` so you can open it |
| `npm run lint` | Placeholder, no linter is configured |

The tests cover argument parsing, the markdown subset, the highlighter, the file walker, crypto round-trips, HTML rendering, security checks on the output, end-to-end CLI runs, and an encrypted round-trip that decrypts the way the browser does. CI runs them on Ubuntu and macOS with Node 20 and 22, then packs the example folder with and without a password.

## Project layout

```
src/
  cli.js            CLI entry point
  args.js           argv parser
  pack.js           walk, classify, build the manifest, encrypt
  render.js         inline the template into one HTML file
  markdown.js       small, safe markdown renderer
  highlight.js      tokenizer-based code highlighting
  crypto.js         WebCrypto helpers (PBKDF2 + AES-GCM)
  index.js          package export
  template/
    page.html       HTML shell
    runtime.js      browser runtime
    styles.css      theme
test/               node --test suite
docs/
  USAGE.md          usage cookbook
  PLAN.md           planning notes
examples/notes/     sample input to try it on
```

## Planned

Not built yet:

- Drag a folder onto the page to repack it in the browser
- Diff mode: pack two folders and view them side by side
- Print stylesheet and PDF export
- Plugin hooks for custom renderers
- More languages in the highlighter

## Contributing

Issues and PRs are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) has the details. In short: no new runtime dependencies without a discussion first, keep the output a single file, and add a test for new behavior. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
