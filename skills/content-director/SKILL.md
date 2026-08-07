---
name: content-director
description: Coordinate a complete WeChat article package across planning, writing, cover generation, and inline illustration. Use when the user asks for an end-to-end WeChat article, a content package, or coordinated article and image deliverables rather than only one isolated asset.
---

# Content Director

Turn one business goal into a coherent article, cover, and illustration package. Coordinate the Plugin's professional Skills while keeping Codex as the single execution runtime.

Resolve every sibling Skill with its fully qualified Plugin namespace. Use `$wechat-content-expert-team:article-writer`, `$wechat-content-expert-team:baoyu-cover-image`, and `$wechat-content-expert-team:baoyu-article-illustrator`; do not call these Skills by unqualified names because they may resolve to a missing Resource in another marketplace.

## Build the brief

Collect or infer:

- topic and desired audience;
- communication goal and call to action;
- facts, source material, and claims that must remain accurate;
- tone, approximate length, and output directory;
- whether the user wants to confirm image choices.

Ask one compact question only when missing information would materially change the result. If the user asks for a quick run, use reasonable defaults and state them before creating assets.

## Coordinate the workflow

1. Define one central message and an outline before producing assets.
2. Use `$wechat-content-expert-team:article-writer` to draft the article as Markdown. Preserve supplied facts and mark unsupported claims instead of inventing evidence.
3. Review the draft for a clear opening, logical section flow, concrete takeaways, and one call to action.
4. Use `$wechat-content-expert-team:baoyu-cover-image` to create the cover from the final title and central message. Follow its confirmation policy; pass quick mode only when the user explicitly approved it.
5. Use `$wechat-content-expert-team:baoyu-article-illustrator` on the final article to identify useful visual moments and generate inline illustrations. Avoid decorative images that do not improve understanding.
6. Recheck that image language, tone, palette, and terminology agree with the article.

Do not simulate another Skill's output. If an image backend is unavailable, deliver the completed text and prompt files, then report the blocked image items precisely.

## Delivery contract

Keep all deliverables under one task directory:

```text
<output-dir>/
├── article.md
├── cover-image/
├── illustrations/
└── delivery.md
```

Adapt to the paths produced by the image Skills rather than moving files blindly. Write `delivery.md` with:

- chosen title and one-sentence positioning;
- article path;
- cover path or blocked reason;
- illustration paths or blocked reason;
- assumptions and items requiring human review.

Never claim completion until every reported file exists. Distinguish generated deliverables from suggestions and pending work.
