<div align="center">
  <img src=".github/readme/banner.png" alt="Persian RTL UI" width="100%">
</div>

<p align="center"><a href="#demo">Demo</a> · <a href="#installation">Install</a> · <a href="#usage">Usage</a> · <a href="README.fa.md" lang="fa" dir="rtl">راهنمای فارسی</a></p>

# Persian Content & RTL UI

Install [one skill](persian-rtl-ui/SKILL.md) to edit Persian writing, fix right-to-left layouts, or do both. The existing name `$persian-rtl-ui` still works.

## Installation

Run this once in your project with Node.js installed.

```sh
npx skills add ardavanshamroshan/persian-rtl-ui --skill persian-rtl-ui --agent codex
```

Open a fresh Codex chat. Both guides are included. If you already installed the skill manually, update that copy instead of installing a second one.

<details>
<summary>Manual installation or update for Codex</summary>

Back up any local edits first. From a new directory, copy the complete skill folder, including its `references` directory.

```sh
git clone https://github.com/ardavanshamroshan/persian-rtl-ui.git
cd persian-rtl-ui
mkdir -p "$HOME/.codex/skills"
cp -R persian-rtl-ui "$HOME/.codex/skills/"
```

</details>

<details>
<summary>Cursor</summary>

For a project rule, copy [persian-rtl-ui.mdc](rules/persian-rtl-ui.mdc) into `.cursor/rules/`. It contains both guides. Mention `@persian-rtl-ui` with the same mode names. The rule sets `alwaysApply: false`.

</details>

## Usage

Type the mode after the skill name. The phrases are case-insensitive. You can also describe the work in English or Persian.

### Persian content

Use the [writing guide](persian-rtl-ui/references/persian-content.md) for grammar, spelling, half-spaces, punctuation, terminology and lesson structure. Layout stays unchanged.

```text
$persian-rtl-ui persian content
Proofread docs/fa/. Fix grammar and unnatural translations. Preserve code and links.
```

### Persian RTL UI

Use the [interface guide](persian-rtl-ui/references/rtl-ui.md) for layout, typography, navigation, search and mixed-direction text. Article wording stays unchanged.

```text
$persian-rtl-ui persian rtl ui
Center the mobile search icon and check list markers in both languages.
```

### Both

```text
$persian-rtl-ui both
Review the Persian lessons and their layout. Report writing and UI issues separately.
```

Ask for a review to get suggestions, or ask for fixes to edit the source. If you only name a mode, the skill reviews the current selection or asks what to check.

## Demo

### Persian writing

<p dir="rtl" lang="fa"><strong>پیش از ویرایش</strong> — در صورتی که درخواست ها معتبر نباشند، پیام خطا نمایش داده می شود.</p>
<p dir="rtl" lang="fa"><strong>پس از ویرایش</strong> — اگر درخواست‌ها معتبر نباشند، پیام خطا نمایش داده می‌شود.</p>

The revision simplifies the opening and corrects half-spaces in the plural noun and verb.

### Mobile layout

The same [System Design lesson](https://ardavanshamroshan.github.io/system-design/fa/fundamentals/big-o) at 375 px. The search icon sits in the center of its button, the quote border moves to the right, and Persian list numbers fit inside the page.

| Before | After |
| :---: | :---: |
| <img src="assets/before.png" width="300" alt="The quote border is on the left and list numbers touch the right edge."> | <img src="assets/after.png" width="300" alt="The quote border sits on the right and Persian list numbers have space in the margin."> |

### Mixed text

The paragraph reads right to left. The complete version constraint reads left to right, with the Persian comma outside it.

```html
<p lang="fa" dir="rtl">
  برای نصب <bdi dir="ltr">FastAPI &gt;= 0.100</bdi>، دستور زیر را اجرا کنید.
</p>
```

These files give the agent instructions. Your project supplies the fonts, build tools and browser tests. Ask the agent to distinguish verified results from checks it could not run.

Created by [Ardavan Shamroshan](https://github.com/ardavanshamroshan) · [MIT license](LICENSE)
