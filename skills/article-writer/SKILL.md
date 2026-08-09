---
name: article-writer
description: Draft and revise structured Chinese WeChat articles from a topic, brief, outline, or source material. Use when the user requests a publishable public-account article, needs an article component for a larger content package, or wants an existing draft rewritten for clarity and reader engagement.
---

# Article Writer

Write a polished Markdown article that is accurate, easy to scan, and ready for editorial review.

When coordinated by the `content-director` Skill from this Plugin, read the referenced `content-project.yaml` first. Treat `brief`, `research`, `strategy`, and `review.issues` as the source of truth; update only the article-related fields and preserve evidence, title candidates, and unresolved research gaps.

## Prepare

Identify the audience, central message, reader benefit, evidence, tone, target length, and call to action. Treat supplied source material as authoritative. Do not invent statistics, quotations, product claims, or case studies.

If the brief is incomplete but workable, state concise assumptions and continue. Ask only when the missing choice would change the article substantially.

## Draft

1. Propose three distinct titles and select one with a short rationale.
2. Write a one-sentence positioning statement and a 60–120 Chinese-character summary.
3. Open with a concrete tension, scene, question, or result. Avoid generic throat-clearing.
4. Organize the body into descriptive sections with clear transitions.
5. Use examples and specific actions where the evidence supports them.
6. End with a concise synthesis and one appropriate call to action.

Prefer natural Chinese over translated corporate phrasing. Vary sentence length, remove repeated conclusions, and avoid empty claims such as “赋能”, “全面升级”, or “值得注意的是” unless the context genuinely requires them.

## Mark visual opportunities

Add unobtrusive Markdown comments after sections that would benefit from an explanatory image:

```markdown
<!-- VISUAL: Explain the concept or relationship the illustration should clarify. -->
```

Use no more than one marker per major section. Do not request images for purely decorative breaks.

## Deliver

Write the selected article to `article.md` unless the caller provides another path. Return:

- the file path;
- selected title and summary;
- key assumptions or unsupported claims;
- a list of visual markers for the illustration step.
