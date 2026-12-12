---
name: brightclean-local-seo-geo-demo
description: Design and implement the BrightClean Class 5 classroom demo around GEO and local SEO, with evidence-backed local visibility workflows rather than the legacy Finance Agent.
version: 0.1.0
metadata:
  hermes:
    tags: [class5, brightclean, geo, local-seo, wordpress, google-business-profile]
    related_skills: [class4/ai-seo-orchestrator, class13/local-service-seo-gbp-launch, web-development/brightclean-wordpress-ai-seo-classroom]
---

# BrightClean Class 5 Local SEO + GEO Demo

## Trigger
Use this skill when Jian asks to plan, build, revise, run, or demonstrate Class 5 for BrightClean.

## Critical curriculum correction
Class 5 is primarily about **GEO and local SEO**, not finance. The existing WordPress `BrightClean > Finance Agent` is a legacy/misaligned implementation and must not be presented as the main Class 5 demo. Preserve it as a separate lesson or move it later unless Jian explicitly requests removal.

Do not confuse this with Class 4:

- **Class 4 — traditional AI SEO:** technical audit, keyword research, intent, page mapping, content briefs, on-page optimization, QA.
- **Class 5 — local SEO + GEO:** local entity identity, service-area clarity, Google Business Profile preparation, citations, local schema, customer-question coverage, evidence-backed AI answer readiness.

## Recommended product surface
Create or use an administrator-only WordPress workspace:

`BrightClean > Local SEO & GEO`

Suggested page title:

`BrightClean Local Visibility Agent`

Default behavior is read-only, preview-first, and draft-only. Never publish content or modify external listings without explicit approval.

## Eight recommended slices

1. **Local Business Identity Audit**
   - Extract business name, category, services, city, service areas, contact details, hours, pricing/availability claims, trust signals, and FAQs.
   - Classify facts as `Verified on website`, `Missing`, `Inconsistent`, or `Needs human confirmation`.
   - Link every verified fact to visible website evidence.

2. **Local Keyword & Intent Map**
   - Build service-plus-city, near-me, informational, transactional, comparison, and conversational query clusters.
   - Map each cluster to an existing page before recommending a new page.
   - Recommend `UPDATE`, `CREATE`, `MERGE`, or `AVOID`; require human approval for structural decisions.

3. **Service and Location Coverage**
   - Show which verified services and service areas are covered by existing WordPress pages.
   - Do not recommend city/neighborhood pages until real service coverage is confirmed.
   - Warn against thin or duplicated location pages.

4. **GEO Answer Readiness**
   - Accept a natural-language customer question.
   - Produce a concise proposed answer, cited website evidence, confidence, missing facts, and unsupported claims that were excluded.
   - Never convert missing evidence into a confident business claim.

5. **FAQ & Conversational Search Builder**
   - Organize questions by discovery, evaluation, and conversion intent.
   - Show whether each question is already answered, on which page, with what evidence, and what content/internal-link improvement is recommended.
   - Treat FAQ schema eligibility as a review item, not an automatic guarantee of rich results.

6. **Google Business Profile Assistant**
   - Prepare category candidates, description draft, services, service-area checklist, post drafts, photo checklist, Q&A ideas, review-request copy, and review-response drafts.
   - Operate in preview-only mode unless a separately approved integration exists.
   - Never claim that GBP was updated when only a draft was prepared.

7. **Local Schema & Citation Checker**
   - Compare classroom worksheets for website, GBP, Bing Places, Yelp, and other citations for name/address-or-service-area/phone/hours/category consistency.
   - Generate reviewable `LocalBusiness`, appropriate subtype, `Service`, `areaServed`, and eligible FAQ JSON-LD using approved facts only.
   - Never invent ratings, review counts, addresses, prices, hours, coordinates, or phone numbers.

8. **AI Search Simulator & GEO Scorecard**
   - Test prepared questions such as who provides a service in the city, what areas are served, what a service includes, and how to request a quote.
   - Return answerable facts, evidence, missing information, suggested website improvement, and confidence.
   - End with a before/proposed readiness score across identity, service clarity, geographic relevance, question coverage, evidence, structured data, GBP, citations, and conversion readiness.
   - Label scores as content-readiness indicators, never ranking, traffic, lead, or revenue predictions.

## Teacher demo flow

Use a 12–15 minute narrative:

1. Open `BrightClean > Local SEO & GEO`.
2. Run the Local Business Identity Audit.
3. Highlight missing/inconsistent local facts.
4. Generate the local keyword/intent map.
5. Select a service-plus-city query such as `move-out cleaning San Jose`.
6. Inspect the mapped existing page before proposing creation.
7. Ask the AI Search Simulator a customer question.
8. Show evidence and unsupported-claim exclusions.
9. Generate an improved GEO answer and FAQ block.
10. Preview local business/service schema.
11. Prepare a GBP review package.
12. Compare before/proposed readiness.
13. Save only as a WordPress review draft after explicit approval.

## Demonstration quality rules

- Prefer visible evidence cards, source links, status badges, and before/after comparisons over long generated reports.
- Include at least one deliberately unanswerable question (for example, pricing or same-day availability when unverified) so students see the system refuse to invent facts.
- Use fictional classroom worksheets for citations and GBP; label them clearly.
- Keep the demo interactive and deterministic enough for a teacher to repeat reliably.
- Provide clean empty states and a one-click fictional sample/reset path.

## Safety and truthfulness boundaries

- No ranking guarantees.
- No simulated live SERP represented as current search evidence.
- No invented business facts, reviews, locations, or metrics.
- No external listing changes without explicit approval and an actual integration.
- No automatic publication; WordPress output remains draft/review-first.
- Prepared GBP, citation, schema, FAQ, or page content is not proof of indexing or visibility.

## Project context

BrightClean WordPress project:

`/home/jianl/class3-san-jose-cleaning-demo/wordpress-conversion`

The legacy plugin may currently expose:

`/wp-admin/admin.php?page=brightclean-finance-agent`

Do not use that URL as the principal Class 5 demo after the GEO workspace is implemented.

## Implementation notes learned from the BrightClean WordPress build

- Keep deterministic GEO logic in a pure engine file and test it with Node; keep DOM/localStorage behavior in a separate UI file.
- Treat the server-provided evidence snapshot as authoritative. Persist only allowlisted student draft fields; never reload evidence, previews, or approval state from mutable browser storage.
- FAQ previews must validate that every citation exists, is confirmed, and supports the complete answer before approval is enabled.
- JSON-LD must omit unsupported properties rather than using fallback business facts. Keep classroom warnings outside the JSON-LD object.
- In question classification, test geographic intent (`where`, `area`, `location`, `city`, `operate`) before generic service/brand words. A brand such as `BrightClean` contains `clean` and can otherwise misroute a location question to service evidence.
- Bump plugin/asset versions when changing browser scripts or styles so the classroom browser does not retain stale cached behavior.

## Classroom demo script and Word handout pattern

When the user asks for a Class 5 demo script or instructor handout, produce a teacher-ready 15–20 minute narrative rather than only a feature list. Include:

1. Learning objectives and a short Local SEO versus GEO explanation.
2. A pre-class checklist and the current `BrightClean > Local SEO & GEO` route; warn that the WSL IP may change after restart.
3. For each of the eight slices: suggested time, exact demo action, teacher narration, one student question, and one teaching point.
4. At least one supported GEO question (`Where does BrightClean operate?` → `San Jose.` with evidence) and one deliberately unsupported pricing/availability question so refusal behavior is visible.
5. A live-to-local Hermes workflow: audit first, classify `UPDATE / CREATE / MERGE / AVOID`, wait for approval, modify local source, test, preview, and keep deployment separate.
6. A before/after page-copy example, closing principles, a student assignment, reusable audit prompt, reusable implementation prompt, and timing table.

For an editable Word deliverable, use `python-docx` and create a polished `.docx` with a title page, branded colors, clear callout boxes for `TEACHER SAYS`, `DEMO ACTION`, `ASK STUDENTS`, `TEACHING POINT`, and `SAFETY NOTE`, plus page headers/footers and document metadata. Preserve the generation script next to the document so revisions remain reproducible. Validate the saved `.docx` by reopening it with `python-docx` and checking that it contains paragraphs, tables, and the expected title. Do not claim PDF/visual rendering QA when LibreOffice or another renderer is unavailable.

Current tracked classroom artifact convention:

- Generator: `docs/class5/create_class5_demo_script_docx.py`
- Editable handout: `docs/class5/AI-Solo-Company-Class-5-Demo-Script.docx`

## SEO/GEO software field-guide pattern

When the user asks for a student Word guide to SEO, Local SEO, or GEO tools/software:

1. Research from official product pages or official documentation and preserve each official URL. For current products, verify names and positioning rather than relying only on model memory.
2. Organize tools by the job they perform, not as one undifferentiated list. Useful categories include first-party measurement, all-in-one SEO suites, technical SEO, WordPress/content optimization, GEO/AI-search monitoring, and local SEO/data/reporting.
3. For every product, include four concise fields: `What it does`, `Best for`, `Keep in mind`, and `Official site`.
4. Clearly distinguish first-party observations, third-party estimates, content recommendations, GEO monitoring, diagnostics, and optimization workflows.
5. Do not include volatile pricing unless explicitly requested and verified. State that feature packaging, quotas, engine coverage, geography, and pricing can change.
6. Never imply that a tool guarantees rankings, rich results, AI citations, traffic, leads, or revenue. Explain that AI visibility is based on supported engines and sampled prompts rather than a universal rank.
7. Add practical student value beyond the catalog: a minimum tool-stack example, pre-purchase checklist, GEO vendor evaluation questions, classroom exercises, and a final safety checklist.
8. Build the editable `.docx` with `python-docx`, branded headings/callouts, page headers/footers, readable tool cards, and clickable external hyperlinks. Preserve the generator script beside the document.
9. Reopen the generated document with `python-docx` and verify title, paragraph/table counts, expected section headings, and hyperlink count. If LibreOffice is unavailable, report structural QA only rather than claiming rendered visual QA.

Reusable artifact convention for the BrightClean project:

- Generator: `docs/seo-geo-tools/create_ai_seo_geo_tools_guide.py`
- Editable guide: `docs/seo-geo-tools/AI-SEO-GEO-Tools-and-Software-Student-Guide.docx`

## Verification checklist

- [ ] Class 5 is labeled Local SEO + GEO, not Finance Agent.
- [ ] Class 4 and Class 5 scope are visibly distinguished.
- [ ] Every answer/claim has evidence or a missing/unverified state.
- [ ] Existing pages are checked before recommending creation.
- [ ] Unverified service areas do not generate location pages.
- [ ] GBP and citations are preview-only classroom artifacts.
- [ ] Schema contains only approved facts.
- [ ] AI simulator demonstrates both answerable and unanswerable questions.
- [ ] Readiness scores are not presented as ranking predictions.
- [ ] CMS output remains draft/review-first.
