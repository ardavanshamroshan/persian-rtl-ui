---
name: persian-rtl-ui
description: Build, fix, or audit Persian (Farsi, فارسی) web interfaces and bilingual documentation. Use for RTL layout, Persian typography, mixed Persian and English content, localized navigation, forms, search, or mobile rendering. Ordinary Persian chat replies are outside this skill.
license: MIT
---

# Persian RTL UI

Make the interface and the article readable in their own languages. Preserve the project's visual identity, content, URLs, and working English layout. Follow the requested scope for translation and copy editing.

## Set direction at the source

- Trace the locale through the layout, content renderer, theme, and generated HTML. Fix shared templates and source styles, then regenerate affected outputs. For multi-site work, inventory each build and its actual locales.
- Render Persian documents with `<html lang="fa" dir="rtl">` or the project's `fa-IR` locale. Use `lang="en" dir="ltr"` for English. For a Persian section on an English page, localize the section alone. Update both attributes on client-side locale changes and check the first paint.
- Use logical CSS such as `padding-inline-start`, `border-inline-start`, `inset-inline`, and `text-align: start`. Preserve DOM and keyboard order. Check for framework defaults such as physical offsets, transforms, negative margins, and pre-existing mirroring before adding overrides.

## Preserve reading order

- A Persian paragraph stays RTL even when its first word is English. Give full English paragraphs and English-only tables their own LTR direction. In mixed tables, keep the intended column order and set direction per cell where needed.
- Isolate a whole technical expression together, including its internal operators, slashes, version numbers and parentheses. Leave sentence punctuation with the surrounding prose. Use `<bdi dir="auto">` for unknown names and `dir="ltr"` for known technical strings.

```html
<p lang="fa" dir="rtl">
  برای نصب <bdi dir="ltr">FastAPI &gt;= 0.100</bdi>، دستور زیر را اجرا کنید.
</p>
<pre dir="ltr"><code>pip install "fastapi&gt;=0.100"</code></pre>
```

- Keep code, shell commands, paths, URLs, keyboard shortcuts, stack traces and line numbers LTR. Use `unicode-bidi: isolate` on inline technical elements. Let wide code and tables scroll locally. Verify that copying preserves the exact source.
- In Markdown pipelines, annotate parsed blocks and text nodes. Preserve HTML attributes, link targets, heading IDs, fenced code, and existing isolation. Avoid broad replacements over serialized HTML and invisible direction controls in source code.
- Preserve Persian نیم‌فاصله (U+200C), ی, ک and punctuation. Follow the product's numeral convention in human-facing labels. Keep digits unchanged in identifiers, versions and commands.

## Design for Persian readers

- Prefer an existing Persian-capable font such as Estedad or Vazirmatn. Start body text at 16–18 px with a unitless line height of 1.7–1.9. Use normal letter spacing on connected script, including headings, buttons and badges. Check glyphs, diacritics and wrapping at real sizes.
- Place primary navigation and its search on the right, with a secondary outline on the left when present. Open the primary mobile drawer from the right. Mirror directional arrows, breadcrumb separators and reading progress once. Preserve logos, search, close and media icons.
- Check list markers, quotes, callouts, heading anchors, pagination, dropdowns and nested navigation. Give mobile controls comfortable touch targets and visible keyboard focus.
- Localize labels, placeholders, empty states and accessible names. Use `dir="auto"` for free text and search, with a Persian-aligned empty placeholder. Use LTR for phone numbers, emails, URLs and technical fields. Handle paste and completed IME input. If search needs spelling normalization, normalize the query and index consistently without changing displayed or copied text.
- Link the language switcher to the equivalent page when available. Preserve fragments only when the target exists. Make a missing translation clear.

## Verify the result

- Rebuild affected sites and inspect generated HTML plus hydrated pages. For a site-wide request, check every reachable documentation route when feasible and identify any gaps.
- Test at 320 px, a typical phone width, and desktop. Inspect Persian and English, light and dark themes where supported, and the open drawer. Check document overflow, clipped markers and anchors, sidebar overlap, and keyboard navigation.
- Try mixed samples such as `نمونهٔ PHP / Python`, `می‌توانید`, and `نسخهٔ v2.1.0`. Paste `نصب` and type `FastAPI` into search. Check results, cursor direction, language switching and copied code.
- Keep responsive image sizing, reserved dimensions and lazy loading below the fold. Avoid duplicate font downloads. Preserve shaping and glyph coverage when subsetting fonts. Benchmark preload changes against the same routes, cache state, viewport and network conditions.
- Report actual coverage, measured changes, regressions and unverified behavior. Distinguish local checks from a live deployment.
