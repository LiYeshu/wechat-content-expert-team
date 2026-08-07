# ContentProject contract

Use one `content-project.yaml` file in the task output directory as the shared working state for the complete content package. Keep it updated after every phase so the article, review, and visual Skills operate on the same brief and final article.

## Canonical shape

```yaml
version: 1
status: briefing
revision_count: 0

brief:
  topic: ""
  goal: ""
  audience: ""
  platform: wechat
  tone: ""
  target_length: ""
  call_to_action: ""
  output_dir: ""

research:
  facts: []
  sources: []
  gaps: []

strategy:
  central_message: ""
  angle: ""
  title_candidates: []
  selected_title: ""
  outline: []

article:
  path: ""
  summary: ""
  visual_markers: []

review:
  status: pending
  issues: []
  checks: {}

visual:
  style: ""
  cover:
    status: pending
    brief: ""
    path: ""
  inline_images: []

delivery:
  article_path: ""
  cover_path: ""
  illustration_paths: []
  human_review: []
```

## Field rules

- Keep `status` accurate: `briefing`, `researched`, `planned`, `drafted`, `reviewing`, `revising`, `visualizing`, `ready`, or `blocked`.
- Record each factual claim as an item in `research.facts` with `claim`, `evidence`, `source`, and `confidence`. If evidence is unavailable, put the claim in `research.gaps` instead of presenting it as fact.
- Keep `strategy.selected_title` equal to one item in `strategy.title_candidates`.
- Store paths relative to `brief.output_dir` where possible. Do not claim a path is complete until the file exists.
- Add each article `<!-- VISUAL: ... -->` marker to `article.visual_markers`, then map it to one `visual.inline_images` item. Do not invent visual moments that the final article does not support.
- Only start `visualizing` after `review.status` is `passed`; cover and illustrations must use the final selected title and final article.
- Keep `review.issues` actionable with `severity`, `location`, `problem`, and `fix`. Use `changes_requested` when any blocking issue remains.
- Increase `revision_count` on every writer revision. Stop after two unsuccessful revisions and set `status: blocked` with the remaining human decision in `delivery.human_review`.

## Phase ownership

| Phase | Required update |
| --- | --- |
| Brief | Populate `brief`; set `status: briefing`. |
| Research | Add evidence, sources, and gaps; set `status: researched`. |
| Planning | Add the central message, angle, titles, and outline; set `status: planned`. |
| Writing | Add the article path, summary, and visual markers; set `status: drafted`. |
| Review | Fill checks and issues; use `passed` or `changes_requested`; set `status: reviewing`. |
| Revision | Give the writer the recorded issues; increment `revision_count`; return to `drafted`. |
| Visuals | Add cover and illustration briefs and verified paths; set `status: visualizing`. |
| Delivery | Verify every reported file, complete `delivery`, and set `status: ready`. |

The file is a coordination record, not a replacement for the article or delivery report. Keep the final article and image assets in their normal output locations.
