<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/hero-night.svg"><img src="docs/readme/hero-day.svg" width="100%" alt="Zix. Folder in, one HTML file out. Pixel art: folders ride a belt into a red machine in a sorting room and come out as single stamped pages."></picture>

<h1 align="center">Post a whole folder as one HTML file</h1>

<p align="center">
  Zix packs notes, code and pictures into a page you can send.<br>
  The person who gets it needs a browser and nothing else.
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/fact-node-night.svg"><img src="docs/readme/fact-node-day.svg" height="26" alt="Node 20.6 or newer"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/fact-deps-night.svg"><img src="docs/readme/fact-deps-day.svg" height="26" alt="No packages to install"></picture>
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/fact-mit-night.svg"><img src="docs/readme/fact-mit-day.svg" height="26" alt="MIT license"></picture></a>
</p>

```sh
npx github:luffyxak/zix pack ./my-notes
```

```text
zix: wrote my-notes.zix.html (19.5 KB, 5 files)
```

Email that file, put it in a drive or host it as a static page. It opens with a folder tree, a search box and readable pages, and it asks the internet for nothing.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/viewer-dark.webp"><img src="docs/readme/viewer-light.webp" width="100%" alt="A packed folder open in a browser: the file tree and search box on the left, a rendered Markdown page with a colored code block on the right"></picture>

<p align="center"><sub>The real output for <a href="examples/notes">examples/notes</a>. It follows the reader's light or dark setting.</sub></p>

## What it can carry

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stamp-one-file-night.svg"><img src="docs/readme/stamp-one-file-day.svg" width="33%" alt="One file. CSS, code and images are all inside it."></picture><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stamp-search-night.svg"><img src="docs/readme/stamp-search-day.svg" width="33%" alt="Tree and search. Press / to find a file by name."></picture><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stamp-render-night.svg"><img src="docs/readme/stamp-render-day.svg" width="33%" alt="Reads well. Markdown is rendered and code is set in a clean monospace."></picture><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stamp-password-night.svg"><img src="docs/readme/stamp-password-day.svg" width="33%" alt="Sealed. A password is optional."></picture><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stamp-offline-night.svg"><img src="docs/readme/stamp-offline-day.svg" width="33%" alt="Works offline. The page sends no requests."></picture><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stamp-light-night.svg"><img src="docs/readme/stamp-light-day.svg" width="33%" alt="Zero packages. It needs only Node itself."></picture></p>

| In your folder | On the page |
| --- | --- |
| Markdown | Rendered, with tables, quotes and images. Fenced code blocks are colored. |
| Source code and text | Shown as plain monospace text |
| `png` `jpg` `gif` `webp` `svg` `ico` | Shown in place |
| Any other file | A download link inside the page |

Zix leaves out `node_modules`, `.git`, `dist`, `build`, `coverage`, `tmp`, `out` and `.DS_Store`, and skips any file over 5 MB. You can change both.

## Post something

Run it straight from GitHub, or install it once and call it `zix`:

```sh
npm install -g github:luffyxak/zix
zix pack ./my-notes
```

> [!IMPORTANT]
> Keep the `github:` part. The plain name `zix` on npm belongs to a different project, so `npx zix` runs someone else's code.

```sh
# seal it with a password and give it a title
zix pack ./design --password 'a long phrase you will remember' --title "Design v2"

# only Markdown and JavaScript, without the drafts folder
zix pack ./repo --include "**/*.md" --include "**/*.js" --exclude "drafts"

# quiet, for scripts
zix pack ./docs -q -o site.html
```

<details>
<summary><b>Every option</b></summary>

| Option | What it does | If you leave it out |
| --- | --- | --- |
| `-o`, `--out <file>` | Where to write the page | `<name>.zix.html` |
| `-p`, `--password <pass>` | Encrypt every file in the bundle | no encryption |
| `--title <text>` | Page title | the folder's name |
| `--theme <theme>` | `light`, `dark` or `auto` | `auto` |
| `--max-size <bytes>` | Skip files larger than this | 5 MB |
| `--include <glob>` | Keep only what matches. Repeatable. | everything |
| `--exclude <glob>` | Leave out what matches. Repeatable. | the list above |
| `-q`, `--quiet` | Print nothing on success | |

More recipes are in the [usage cookbook](docs/USAGE.md).

</details>

## The route it takes

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/route-night.svg"><img src="docs/readme/route-day.svg" width="100%" alt="Your folder goes through pack.js, which walks and sorts it, then crypto.js if you set a password, then render.js, which adds the viewer. One file comes out, ready to send."></picture>

| Stop | Work done there |
| --- | --- |
| [`src/pack.js`](src/pack.js) | Walks the folder, applies your filters, works out what each file is and renders the Markdown |
| [`src/crypto.js`](src/crypto.js) | Only with `--password`: encrypts each file on its own with WebCrypto |
| [`src/render.js`](src/render.js) | Places the styles, the files and a small viewer into one HTML page |

The page carries a strict Content Security Policy that blocks outside scripts, styles, fonts and connections, so a packed folder can't phone home.

## If you seal it

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/locked-dark.webp"><img src="docs/readme/locked-light.webp" width="100%" alt="The locked page asking for a password"></picture>

- The key comes from your password through PBKDF2-SHA-256, 210,000 rounds and a random salt.
- Each file is encrypted with AES-256-GCM under its own random IV, and tied to its path, so files can't be swapped around.
- Unlocking happens in the reader's browser, in memory. The password is never stored or sent.

**What the seal doesn't hide:** the title and the names of your files and folders stay readable in the HTML. Only the contents are encrypted.

**How strong it is:** as strong as the password. Someone who has the file can guess for as long as they like, and [OWASP now suggests 600,000 rounds](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#pbkdf2) for this method, so use a long passphrase. You can't take a file back once it's sent. The full threat model is in [SECURITY.md](SECURITY.md).

## Work on it

```sh
git clone https://github.com/luffyxak/zix
cd zix
npm test         # no install step
npm run smoke    # packs examples/notes into tmp/notes.zix.html
```

You can also call it from code: `src/index.js` exports `pack`, `renderHtml` and the Markdown and highlighting helpers. Ideas for later are in [docs/PLAN.md](docs/PLAN.md), and [CONTRIBUTING.md](CONTRIBUTING.md) says how to send a change.

[![CI](https://github.com/luffyxak/zix/actions/workflows/ci.yml/badge.svg)](https://github.com/luffyxak/zix/actions/workflows/ci.yml) · [MIT](LICENSE) © Zix contributors

<a href="https://github.com/luffyxak"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/back-night.svg"><img src="docs/readme/back-day.svg" width="100%" alt="The back of the envelope: if undelivered, return to sender. Floor 6 of the stepwell, Akshay's profile."></picture></a>
