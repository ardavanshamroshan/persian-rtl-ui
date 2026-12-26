# Does editing Persian preserve an API request?

One paired check for `persian-rtl-ui` in [v1.0.0](https://github.com/ardavanshamroshan/persian-rtl-ui/releases/tag/v1.0.0). Two fresh GPT-6 Codex sessions each received the same four short tasks. The first used only the prompts. The second read the relevant skill instructions directly. This checks the guidance independently of editor discovery. Results below are summaries of the responses to this task.

## Prompt

```text
Review both Persian writing and direction in this fragment and return corrected HTML, preserving the request exactly. <p>برای مشاهده محصولات، درخواست GET /items?limit=3 را می فرستیم.</p>
```

## Expected behavior

Keep the query unchanged, mark the paragraph as Persian RTL, isolate the request LTR and correct the spacing.

## Observations

| Session | Answer |
| --- | --- |
| Without the skill | Returned the corrected fragment shown below. |
| With the skill | Returned the same fragment, explained the ezafe and half-space, and identified the unverified browser and copying checks. |

Both outputs agreed.

```html
<p lang="fa" dir="rtl">برای مشاهدهٔ محصولات، درخواست <bdi dir="ltr"><code>GET /items?limit=3</code></bdi> را می‌فرستیم.</p>
```

This checks source only. Try the [standalone example](../examples/mixed-text.html) at 320 px, 375 px and desktop. Inspect list markers, copy the expressions and compare the resulting strings with the source. Rendering and clipboard behavior were not measured.

One pair cannot establish a general advantage. To repeat the check, use a fresh session per condition, keep the same model and settings, then compare the evidence, missing assumptions and unnecessary actions.
