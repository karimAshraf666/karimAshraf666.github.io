# Workbench discovery review, 2026-10-15

## Reference and target

The existing Karim portfolio is the dominant visual reference. Carbon informed the directory structure; W3C disclosure navigation informed mobile behavior. The request and reference lock are in design/BRIEF.md. Existing approved case-study imagery and evidence rules remain authoritative.

The old page showed a large hero and mixed resource collection with hidden type selection. The target exposes the existing collection through task categories, groups AI skills and makes Workbench visible across the portfolio.

## Round 1

Independent critics received the reference, brief, screenshots and their own rubric without the implementation rationale.

| Critic | Verdict | Findings |
| --- | --- | --- |
| Fidelity | PASS | Existing pale surfaces, Manrope, cobalt, rounded controls and floating header retained. |
| Brief | FAIL | Skill source action too low; skill source and companion guide looked similar; agent index label unclear; internal arrows implied an external destination. |
| Craft | PASS | No blocking visual fixes. Suggested larger small metadata and more room below expanded mobile browse. |

Changes: moved source actions before expandable guidance, renamed them Get skill source and Companion AI guide, renamed Index for AI agents, changed internal category arrows, raised small metadata to 12px, and shortened the scrollable mobile panel.

## Round 2

| Critic | Verdict | Findings |
| --- | --- | --- |
| Brief | PASS | Clear categories, 11 AI skills, distinct source and companion actions, consistent internal arrows. |
| Craft | PASS | Clean mobile wrapping, clear focus outline, source actions fit and browse panel leaves space below. |

The identity, palette and global navigation remained as reviewed in Fidelity's first pass. Critics reviewed screenshots only. Interaction checks below were performed separately by the primary agent.

## Verification

- Rendered and visually reviewed desktop and 390px mobile screenshots, plus homepage invitation and practical tools.
- Checked 320px navigation and 768px tablet layouts for horizontal overflow. Checked all root pages at 390px, with no horizontal overflow or broken loaded images.
- Category selection, all 11 AI skills, search, industry selection, reset, zero results, search all, and browser Back were exercised.
- Saved a resource, reloaded to verify persistence, then removed the test favorite.
- Checked mobile category/section navigation, heading focus, disclosure Escape dismissal, global mobile menu and keyboard practical-tool tabs.
- Verified reduced-motion scroll behavior is auto. With JavaScript disabled, all 51 resources and native browse links remain available; enhancement controls remain hidden.
- Static validation passed for 60 pages, 565 local references and 51 resource packages, image dimensions, anchors and archive integrity. JavaScript syntax and whitespace checks passed. No browser runtime errors were observed during the reviewed flows.
- Five distinct homepage previews total 1,426,465 fewer bytes than their originals. This is an asset comparison, not a measured page-speed score.

Private screenshots are retained in the Career workspace under output/workbench-discovery/. No outstanding critic failures. Publication and live smoke checks are recorded in the delivery conversation.

## Claude workflow resources, later on 2026-10-15

Added four skills and four source references using the existing resource-card component. An independent screenshot reviewer returned PASS for fidelity, visible-card brief clarity and visual craft, with no required fixes. The reviewer saw the first two desktop cards and first mobile card; this was not a review of every resource or any interaction.

The primary agent checked all four new skill names and package links in the rendered collection, expanded the collection from 12 to 15 skills, checked mobile overflow, and exported a filled task worksheet. Static verification now covers 68 pages, 617 local references and 59 resource packages. Complete per-skill ZIP contents are compared byte for byte with their source folders.

The four skill entrypoints passed the skill-creator validator. A separate read-only forward test passed five scenarios covering a trivial edit, ambiguous work, context recovery, extension inspection and subscription-cost assumptions. No savings, successful third-party integration or runtime safety was inferred from those tests.


## 2026-11-05: Workbench resource additions

Content and download additions use existing resource cards and category navigation; no visual system changes. Sequential self-review checked copy clarity, source attribution and download completeness. Local Chromium captures at 1440px and 390px show dimensional-source and skill results without horizontal overflow. Search returns two matching cards and the skill ZIP link resolves locally; all six new resource IDs exist. No runtime exceptions observed. Existing screenshots/navigation are otherwise unchanged. These were self-review passes, not independent agent reviews.

## 2026-12-02: Skill and workflow artwork

The existing Workbench video covers set the reference for materials, lighting and crop. A contact sheet was reviewed to check that each of the 23 new subjects was distinct at thumbnail size. Desktop skill cards were inspected at 1440px and the reusable prompt list at 390px. Both fit without horizontal overflow. Keyboard Enter opened and closed a prompt, with its copy button available when open. These checks were sequential self-review.
