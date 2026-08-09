---
name: content-director
description: Coordinate a complete WeChat article package across planning, writing, cover generation, and inline illustration. Use when the user asks for an end-to-end WeChat article, a content package, or coordinated article and image deliverables rather than only one isolated asset.
---

# Content Director

Turn one business goal into a coherent article, cover, and illustration package. Coordinate the Plugin's professional Skills while keeping the current host as the single execution runtime.

Before starting, read [content-project-schema.md](references/content-project-schema.md). Create one `content-project.yaml` in the task output directory and treat it as the shared state for every phase.

Treat the Plugin as an installable bundle of Skills, not as a callable tool or service. Do not stop merely because the host does not expose a callable Plugin instance.

Resolve the sibling `article-writer`, `baoyu-cover-image`, and `baoyu-article-illustrator` Skills from this same Plugin. When the host exposes an explicit Skill selector, use its native fully qualified identifier, such as `$wechat-content-expert-team:article-writer` in Codex. When the selected Plugin has already loaded its Skills, follow the matching sibling Skill directly. If a required sibling Skill is unavailable, report that component precisely; never simulate its output.

## Build the brief

Collect or infer:

- topic and desired audience;
- communication goal and call to action;
- facts, source material, and claims that must remain accurate;
- tone, approximate length, and output directory;
- whether the user wants to confirm image choices.

Ask one compact question only when missing information would materially change the result. If the user asks for a quick run, use reasonable defaults and record them in `brief` before creating assets.

## Coordinate the workflow

1. Initialize `brief` and set `status: briefing`.
2. Research before drafting whenever the request includes product facts, current information, numbers, named people, or claims that could be wrong. Add evidence and source links to `research.facts`; record unresolved claims in `research.gaps`.
3. Choose one central message and angle, propose three distinct titles, select one, and write the outline into `strategy`. Set `status: planned` before calling the writer.
4. Use the Plugin's `article-writer` Skill with the output directory and the current `content-project.yaml`. Require Markdown output, the selected title, the summary, and visual markers. Preserve supplied facts and mark unsupported claims instead of inventing evidence.
5. Set `status: reviewing` and perform an internal review. Check factual support, audience fit, central message, title-to-body alignment, opening, section flow, concrete takeaways, call to action, unsupported claims, repetition, and every visual marker. Record actionable issues in `review.issues`; when no blocking issue remains, set `review.status: passed`.
6. If a blocking issue exists, set `review.status: changes_requested`, set `status: revising`, and call the writer again with the recorded issues. Increment `revision_count`, then review the revised article. Allow at most two revision cycles; otherwise set `status: blocked` and report the human decision needed.
7. Only after `review.status: passed`, set `status: visualizing` and use the Plugin's `baoyu-cover-image` Skill with the final selected title and central message. Follow its confirmation policy; pass quick mode only when the user explicitly approved it.
8. Use the Plugin's `baoyu-article-illustrator` Skill on the final article and the mapped `visual_markers`. Avoid decorative images that do not improve understanding.
9. Recheck that image language, tone, palette, and terminology agree with the final article. Verify every reported file, complete `delivery`, and set `status: ready` only when all required files exist.

Do not skip from planning to image generation. Do not generate visuals from an abandoned draft. Do not overwrite a review issue with a prose note; keep the structured state authoritative.

Do not simulate another Skill's output. If an image backend is unavailable, deliver the completed text and prompt files, then report the blocked image items precisely.

## Delivery contract

Keep all deliverables under one task directory:

```text
<output-dir>/
├── content-project.yaml
├── article.md
├── cover-image/
├── illustrations/
└── delivery.md
```

Adapt to the paths produced by the image Skills rather than moving files blindly. Write `delivery.md` with:

- chosen title and one-sentence positioning;
- the `content-project.yaml` coordination record;
- article path;
- cover path or blocked reason;
- illustration paths or blocked reason;
- assumptions and items requiring human review.

Never claim completion until every reported file exists. Distinguish generated deliverables from suggestions and pending work.
