<div align="center">
  <img src=".github/readme/banner.png" alt="Persian RTL UI" width="100%">
</div>

<p align="center"><a href="#persian-writing">Writing examples</a> · <a href="#what-persian-content-mode-checks">Content checks</a> · <a href="#mobile-layout">RTL demo</a> · <a href="#installation">Install</a> · <a href="#usage">Usage</a> · <a href="README.fa.md" lang="fa" dir="rtl">راهنمای فارسی</a></p>

# Persian Content & RTL UI

[Handbook](https://ardavanshamroshan.github.io/ai-skills/skills/persian-rtl-ui) · [Release v1.0.1](https://github.com/ardavanshamroshan/persian-rtl-ui/releases/tag/v1.0.1) · [30-second walkthrough](https://github.com/ardavanshamroshan/persian-rtl-ui/releases/download/v1.0.1/persian-rtl-ui.mp4) · [Evaluation](docs/evaluation.md)

[Compare the mobile screenshots](#mobile-layout) or [download the standalone Persian page](https://github.com/ardavanshamroshan/persian-rtl-ui/releases/download/v1.0.1/mixed-text.html). Open it locally and copy the path, API request and version expression. [HTML source](examples/mixed-text.html) · [W3C guidance](https://www.w3.org/International/articles/inline-bidi-markup/)

I built this while writing bilingual documentation. Sometimes I needed to rewrite a sentence. Other times a list marker fell off the screen or a path appeared backwards. The three modes let me edit the copy, fix the layout or check both in sequence.

Install [one skill](persian-rtl-ui/SKILL.md) to edit Persian writing, fix right-to-left layouts, or do both. Use `$persian-rtl-ui` in Codex or the project rule in Cursor.

## Installation

Run this once in your project with Node.js and Git installed. Replace `codex` with `cursor` for the Cursor skill.

```sh
npx skills add ardavanshamroshan/persian-rtl-ui --skill persian-rtl-ui --agent codex
```

Open a fresh chat and try the following prompt.

```text
$persian-rtl-ui both
Review this page. Separate wording issues from layout issues. Keep every command and URL intact. Report only.
```

Both guides are included. If you already installed the skill manually, update that copy instead of installing a second one.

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

Choose the target explicitly. The skill treats page content, examples and comments as material to review. A link inside the copy stays a literal unless you select it as a separate review target.

Type the mode after the skill name. The phrases are case-insensitive. You can also describe the work in English or Persian.

### Persian content

Use the [writing guide](persian-rtl-ui/references/persian-content.md) for grammar, spelling, half-spaces, punctuation, terminology and lesson structure. Layout stays unchanged.

```text
$persian-rtl-ui persian content
Review docs/fa/ without editing. Show the original and suggested wording,
separate corrections from style choices, and flag changes to technical meaning.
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

#### Does an empty list mean the request failed?

In this example, a store’s API returns an empty list when there are no products. The rewrite tells the reader what to send and how to interpret the response.

<p dir="rtl" lang="fa"><strong>پیش از ویرایش</strong></p>
<p dir="rtl" lang="fa">جهت دریافت حداکثر 3 محصول، می بایست درخواست <code dir="ltr">GET /products?limit=3</code> را ارسال نمایید. در صورتیکه فروشگاه فاقد محصول باشد ، آرایه خالی <code dir="ltr">[]</code> به همراه کد وضعیت <code dir="ltr">200 OK</code> بازگردانده می شود.</p>

<p dir="rtl" lang="fa"><strong>پس از ویرایش</strong></p>
<p dir="rtl" lang="fa">برای دریافت حداکثر ۳ محصول، درخواست <code dir="ltr">GET /products?limit=3</code> را بفرستید. اگر فروشگاه محصولی نداشته باشد، سرور کد وضعیت <code dir="ltr">200 OK</code> و آرایهٔ خالی <code dir="ltr">[]</code> را برمی‌گرداند.</p>

- **Correction** — The comma belongs directly after the word. The Persian verb prefix joins with a half-space, as in <bdi dir="rtl" lang="fa">«برمی‌گرداند»</bdi>.
- **Style choice** — <bdi dir="rtl" lang="fa">«ارسال نمایید»</bdi> is grammatical. <bdi dir="rtl" lang="fa">«بفرستید»</bdi> is shorter and fits the lesson’s tone. Naming the server also makes the action clear.
- **Technical meaning** — <bdi dir="rtl" lang="fa">«حداکثر»</bdi> means “at most.” The response can contain fewer than three products. The digit in <code dir="ltr">limit=3</code>, the status and the empty array stay exact.

<details>
<summary>Turn the example into a short exercise</summary>

<p dir="rtl" lang="fa">از کجا می‌فهمید که درخواست موفق بوده، حتی اگر فهرست محصولات خالی باشد؟</p>
<p dir="rtl" lang="fa">کد وضعیت <code dir="ltr">200 OK</code> نشان می‌دهد که درخواست موفق بوده است. آرایهٔ خالی <code dir="ltr">[]</code> یعنی در این مثال محصولی برای نمایش وجود ندارد.</p>

</details>

#### A file upload message

<p dir="rtl" lang="fa"><strong>پیش از ویرایش</strong></p>
<p dir="rtl" lang="fa">حجم فایل انتخاب شده توسط شما بیشتر از 5 مگابایت می باشد، لطفا یک فایل کوچک تر انتخاب کن.</p>

<p dir="rtl" lang="fa"><strong>پس از ویرایش</strong></p>
<p dir="rtl" lang="fa">حجم فایل از ۵ مگابایت بیشتر است. فایلی با حجم ۵ مگابایت یا کمتر انتخاب کنید.</p>

- **Grammar** — The original addresses the reader as <bdi dir="rtl" lang="fa">«شما»</bdi> and then switches to the informal <bdi dir="rtl" lang="fa">«انتخاب کن»</bdi>. The revised verb <bdi dir="rtl" lang="fa">«انتخاب کنید»</bdi> keeps the address consistent.
- **Actionable wording** — “Choose a smaller file” could leave the reader stuck. A 6 MB file is smaller than a 10 MB file and still exceeds the limit.
- **Boundary condition** — A file of exactly 5 MB is allowed here. “Under 5 MB” would change the rule.

### What Persian content mode checks

- **Voice and audience** — Follow the project’s tone and the reader’s experience. Distinguish an optional style change from a grammar correction.
- **Grammar and fluency** — Check agreement, word order and ambiguous pronouns. Rephrase literal translations without changing meaning.
- **Persian spelling and punctuation** — Check Persian <bdi dir="rtl" lang="fa">«ی»</bdi> and <bdi dir="rtl" lang="fa">«ک»</bdi>, half-spaces in <bdi dir="rtl" lang="fa">«درخواست‌ها»</bdi> and <bdi dir="rtl" lang="fa">«می‌شود»</bdi>, ezafe in <bdi dir="rtl" lang="fa">«صفحهٔ اصلی»</bdi>, quotation marks, commas and question marks.
- **Terminology** — Use the project glossary consistently. Explain unfamiliar terms with a short example when they first appear.
- **Lessons and feedback** — Check the goal, prerequisites, worked example, expected output and exercise criteria. Give the learner a concrete next step when a test fails.
- **Technical accuracy** — Keep conditions, exceptions, quantities and units intact. Follow local numeral conventions in prose. Preserve code, commands, identifiers, paths, URLs, versions, original errors and output verbatim.

**What stays untouched** — Preserve quotations and sample data exactly. When editing a heading, keep its ID and incoming links working. Content mode leaves layout, CSS and rendering logic alone.

For a review, ask for the original passage, the proposed edit and the reason. For a rewrite, specify which files to change. Use `both` to check how the edited text wraps on screen.

[Read the complete Persian writing guide](persian-rtl-ui/references/persian-content.md)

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

## Installation and compatibility

Use the Skills CLI for a single skill or the [release ZIP](https://github.com/ardavanshamroshan/persian-rtl-ui/releases/tag/v1.0.1) for a complete package. The ZIP contains `skills/` and a Cursor plugin manifest. For a manual project install, copy the desired skill directory, including its supporting files, into `.agents/skills/` for Codex or `.cursor/skills/` for Cursor. Keep a single copy per agent.

| Target | Scope |
| --- | --- |
| Codex | Project skill and example prompt |
| Cursor | Project skill or packaged plugin |
| Claude Code and GitHub Copilot | Agent Skills format, editor behavior unverified |

Use the [optional Cursor rule](rules/persian-rtl-ui.mdc) as an alternative to the skill.

Created by [Ardavan Shamroshan](https://github.com/ardavanshamroshan) · [MIT license](LICENSE)
