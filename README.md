<div align="center">
  <img src=".github/readme/banner.png" alt="Persian RTL UI" width="100%">
</div>

<p align="center"><a href="#demo">Demo</a> · <a href="#installation">Install</a> · <a href="#usage">Usage</a> · <a href="README.fa.md" lang="fa" dir="rtl">راهنمای فارسی</a></p>

# Persian RTL UI

A [Codex skill](persian-rtl-ui/SKILL.md) and optional [Cursor rule](rules/persian-rtl-ui.mdc) for Persian interfaces and bilingual documentation. It guides your coding agent through RTL layout, Persian typography and mixed text so commands, file paths and version numbers stay readable and copy correctly.

## Demo

The same [System Design lesson](https://ardavanshamroshan.github.io/system-design/fa/fundamentals/big-o) at 375 px. The quote border moves to the right, Persian list numbers fit inside the page, and the text has more room between lines.

| Before | After |
| :---: | :---: |
| <img src="assets/before.png" width="300" alt="The quote border is on the left and list numbers touch the right edge."> | <img src="assets/after.png" width="300" alt="The quote border sits on the right and Persian list numbers have space in the margin."> |

## Installation

Clone the repository once.

```sh
git clone https://github.com/ardavanshamroshan/persian-rtl-ui.git
cd persian-rtl-ui
```

### Codex

Copy the skill and its display metadata into your personal skills directory. Back up any local edits to an existing copy first.

```sh
mkdir -p "$HOME/.codex/skills"
cp -R persian-rtl-ui "$HOME/.codex/skills/"
```

Start a new Codex chat in the project you want to review.

### Cursor

From the clone, replace the example path with your project directory.

```sh
project="/path/to/your/project"
mkdir -p "$project/.cursor/rules"
cp rules/persian-rtl-ui.mdc "$project/.cursor/rules/"
```

The rule sets `alwaysApply: false`. Mention `@persian-rtl-ui` in Cursor when you want to use it.

## Usage

Start with a review to see which pages and shared templates need work.

```text
$persian-rtl-ui Audit the Persian docs at 320 px, 375 px and desktop.
Check the menu, search, numbered lists and inline commands.
Report the affected routes and shared causes without editing files.
```

Then ask for a fix and specify what to preserve.

```text
$persian-rtl-ui Fix the shared layout and Markdown renderer.
Preserve English pages, URLs and copyable code. Rebuild the docs,
test both languages and list any pages you could not verify.
```

### Mixed text

The paragraph reads right to left. The complete version constraint reads left to right, with the Persian comma outside it.

```html
<p lang="fa" dir="rtl">
  برای نصب <bdi dir="ltr">FastAPI &gt;= 0.100</bdi>، دستور زیر را اجرا کنید.
</p>
```

These files give the agent instructions. Your project supplies the fonts, build tools and browser tests. Ask the agent to distinguish verified results from checks it could not run.

Inspired by [Maryeus’s Arabic RTL skill](https://github.com/Maryeus/rtl-skill).

Created by [Ardavan Shamroshan](https://github.com/ardavanshamroshan) · [MIT license](LICENSE)
