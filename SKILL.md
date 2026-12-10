---
name: tailor-job-documents
version: 1.3.0
description: Create evidence-led, job-specific CVs and tailored cover letters from separate private candidate sources, with editable Word or submission-ready PDF output plus recruiter-view, offline and visual quality checks. Use when asked to tailor, rebuild or rewrite a CV or cover letter for a named vacancy, or as the document stage of a job-search workflow. Not for writing a CV with no target vacancy, general career coaching, LinkedIn or profile rewriting, or submitting applications.
---

# Tailor Job Documents

Use independently for one vacancy or as the document stage of `seek-job-search`. This skill contains no candidate details, examples from a real candidate or absolute personal paths. Do not submit applications from this skill.

## Inputs and Private Sources

Resolve `jobs_root` from the caller, user's folder or current workspace. Read `private/candidate-profile.json`, `private/evidence-bank.md`, `private/source-index.json`, `private/screening-answers.json` and document preferences in `private/workflow.json`. Never treat private screening answers as material to include wholesale in a CV. Profile data should separate identity, employment, education, certifications and languages; each claim needs provenance. Sources need an ID, path and purpose; screening entries need an answer, scope, source and confirmation date. Missing values remain unknown. The companion search skill provides a fuller private-data contract for new-user setup.

Required job input: employer, title, canonical URL/ID, complete ad, essential/desirable requirements, route, output directory and `output_mode` (`seek_pdf` or `manual_docx`). Caller may supply score/gaps, but recheck the evidence. If only a snippet is available, obtain the full advertisement before final tailoring. If sources are missing, report exactly what is missing and do not invent a complete candidate history.

Caller may also supply an effort tier. Standard covers scores of 75 and above; gap-reviewed covers 65-74 after a written case for pursuing the role; minimum viable covers a below-threshold role chosen only to meet a daily application floor. Tiers change how much polish and how many alternate framings you produce, never the truthfulness, the evidence standard or the checks. A minimum viable pack is still a complete, defensible CV for that employer, not a truncated or unverified one.

Use the current profile source as baseline and configured benchmark documents for writing/layout quality. Read original experience/project sources relevant to the role. A benchmark may contain stronger unsupported claims; it is not permission to reproduce them. Current explicit user facts override stale documents. Keep formal titles, internships, employment dates and qualification status truthful; preserve promotions where relevant. Never transplant a previous candidate's content.

## Reuse an Existing Pack

Before drafting, check whether a previous pack already covers this job. Reuse it when the advertisement text and every private input match the pack's recorded hashes exactly; otherwise rebuild. Do not rebuild for variety, a new filename or a different run date.

On reuse, rerun the checker against the current manifest, rebind the review to the current hashes, confirm the returned files and hashes, and note the reuse in the manifest and the internal review. Reused files carry the same readiness meaning as new ones: document readiness only, never submission approval. When one run produces several packs, keep filenames distinct by employer and role and tell the caller how many new saved documents the batch adds, so it can manage account limits before uploading.

## Build the Case Before Drafting

Read [Writing and Layout Review](references/writing-and-layout.md) before drafting or substantially revising a pack. Apply its evidence, editorial and visual passes alongside the technical document checks; a clean checker result alone does not establish persuasive writing or good design.

Save an internal requirement-to-evidence map in the run folder: each important responsibility/criterion, supporting source and page/section, exact factual basis, planned emphasis, and gap. Separate direct experience, transferable duties, academic/project work and aspirations. No claim should be created by paraphrasing the ad as an accomplishment.

Choose the most persuasive truthful career narrative for this employer. Prioritise relevant work within roles; retain coherent chronology and use a clearly named projects section for project-only skills. Do not relabel informal duties as a formal job title, turn a qualification into practising admission, count an entire tenure as specialist experience, or invent interviewing/statutory powers, metrics, software ownership or certifications. Bind each grade or award to its own qualification. Absence from a source does not establish a negative claim about the candidate; keep unknowns out of final copy rather than asserting they have no experience.

## CV Standard

- Normally two polished pages, not a shallow one-page keyword list. Use substantial evidence-led bullets showing action, context/method and a supported output or contribution; outcomes do not need invented numbers.
- Make summary and ordering specific to the role. Retain relevant experience, technical skills, core competencies, education and certifications without repeating the same assertion in several sections.
- Change the evidence selection and emphasis, not merely the employer name and keywords. Use the evidence map to explain internally which verified work answers this role's principal needs; omit weak filler rather than manufacture a connection.
- Use natural professional language and terminology the candidate can defend in an interview. Match the configured benchmark's depth and presentation, not its unsupported wording.
- Preserve official job titles. Do not add labels such as '(Data Focus)', 'Tailored CV for ...', fit scores, match labels, internal rationale, drafting notes or prompts in final documents.
- Explain employers the reader will not recognise. One plain factual line directly beneath the role line: what the organisation is, who it serves and its scale, built only from private-source wording. Foreign companies, industry bodies and non-local firms are the usual cases; a bare company name tells a local reader nothing. Never borrow impressive-looking figures (member counts, market coverage, revenue) that no source confirms.
- Use contact details from the current private profile. Do not include a full street address, sensitive declarations, work-rights documents, identity numbers or references' private details unless specifically required and authorised.
- Avoid decorative layouts that compromise scanning or text extraction: restrained typography, clear hierarchy, consistent dates, readable margins and bullets. No text boxes for essential experience, awkward orphan headings, cramped type or padding to fill pages.
- Use meaningful action, context and supported contribution, not compulsory numbers or stronger ownership verbs. Retain "assisted" or "contributed" when that is the true scope. Record missing metrics as questions in private working notes; never estimate achievements from plausibility.

## Cover Letter / Introduction

Create one when the advertisement or actual application explicitly requests it, when the user asks for one, or when the configured document preference makes a letter standard for every pack. An optional generic upload slot on its own is not a request, but a standing preference covers every pack that lacks one. Record the basis that triggered creation — employer request, individual request, or configured standing instruction — and never present a standing instruction as an employer requirement.

A cover letter is a teaser, not a short CV. Normally one page and four movements: why this employer and this role, two or three specific source-backed connections, a short personal paragraph, then a concise close. The personal paragraph — one to three sentences on what the candidate is actually like and what they do outside work — is usually what makes the letter human, and it is the part candidates leave out. See [Writing and Layout Review](references/writing-and-layout.md) for how to choose, place and cut it.

Personal details are claims like any other. Use only what the candidate has stated directly and what is recorded privately with its date; never invent hobbies, family circumstances, community or cultural roles, volunteering, health, faith or travel. If no personal facts are recorded, write the letter without that paragraph and ask the candidate for one or two rather than filling the space with generic enthusiasm. Leave out anything that would invite assumptions about availability, health or age.

Make the positive case confidently without internal phrases such as 'without claiming' or a catalogue of missing skills; answer an explicitly requested gap honestly. Do not repeat the CV, claim motivation the candidate has not expressed, invent an addressee, or use generic praise. Answer any requested points/word limit. Use standing availability/salary only if asked. Label file contents professionally, not as a tailoring exercise.

## Produce, Render, Inspect

Use available document/PDF skills and bundled dependencies for generation and rendering; follow their current instructions. Keep editable working content outside the skill directory.

- `seek_pdf`: deliver a verified PDF CV and a PDF supporting document only when requested. Retain editable source for later corrections.
- `manual_docx`: deliver editable DOCX CV and, only if requested, DOCX supporting document. Render DOCX to PDF/page images for QA; the deliverable remains editable Word.
- If the route changes to manual/blocked, ensure DOCX exists and point the manual list to it.
- Name files with candidate, employer and role from runtime data. Save all outputs beneath the requested run directory; never overwrite old source CVs.
- Derive the delivered PDF from the same DOCX you are delivering, then confirm both have the same page count and text. A render produced by a different layout engine, an older export or a QA preview is not the Word layout; if conversion is unavailable, report the gap instead of delivering a look-alike PDF.
- Render and visually inspect **every page of every final document**. Check page count, clipping, overlap, whitespace, line breaks, headings, typography, contact details and pagination. Inspect new renders after edits. Verify PDF text is extractable and no internal labels, placeholders or unsupported claims remain. Text extraction alone is not visual QA. Re-measure page fill after adding or removing any line: a single new paragraph can push a whole role block to the next page and leave the previous page mostly empty.
- Save a brief internal editorial review with the evidence map: strongest role-specific proof, unsupported requirements left out, removed repetition, and concrete layout/read-order observations. Do not label this an employer ATS score or promise screening success.
- If rendering/inspection cannot be completed, mark the documents draft/QA-blocked and do not call them submission-ready. Do not silently substitute an unverified PDF or screenshot-only CV.

## Recruiter Screen

Run the recruiter-view pass from [Writing and Layout Review](references/writing-and-layout.md) on the finished files, never on an outline, and record the result in `recruiter_review`. Model three readers in sequence: a recruiter who gives the first page a few seconds to answer role fit, location and recency; a parser that reads extracted text with no visual layout; a hiring manager asking what this person actually did that answers the ad.

Rank each finding P0, P1 or P2. P0 means the pack cannot go out as it stands (unrecognisable employer, no dated role, missing contact route, a claim the sources do not carry). P1 materially weakens the case (no evidenced outcome in the roles that carry the story, keyword gaps on the ad's explicit essentials, an unexplained timeline break). P2 is polish. Fix every P0 and P1, or record why it deliberately stays. Any open P0, or a P1 left unfixed without a stated reason, keeps the pack out of ready.

This is structured judgment, not a hiring probability, ATS score or prediction of employer behaviour; never present it as one. Where the workspace supplies its own gate script, run that and record its verdict and counts instead of hand-scoring.

## Additional Document Checks

Before marking any new or pending pack ready, follow [Offline Document Checks](references/document-checks.md) and run `scripts/check_documents.py`. It uses a pinned local Career Ops fact checker, private positive evidence and exact profile comparisons, plus checks on the actual DOCX/PDF files. Keep every candidate fact, alias and exception in the private files described there. Never feed negative cautions, job advertisements or generated CVs as positive evidence.

The checker must finish with `checks_passed` and `eligible_for_ready: true`. Missing inputs, changed files, incomplete visual/evidence review and unresolved warnings block readiness. The helper does not establish truth or grant submission approval: keep the existing full evidence review and page inspection. Save the report alongside the manifest, bind reviews to the current file/source hashes, and rerun after any relevant change. If private inputs change while a pack is pending, follow the reference's Changed Private Inputs procedure; never make a stale report pass by blindly replacing hashes. Do not rewrite completed submission history when introducing these checks.

## Return Contract

Save a per-job manifest and return it to `seek-job-search` (or the user):

```json
{
  "job_url": "https://nz.seek.com/job/12345678",
  "status": "ready",
  "effort_tier": "standard",
  "reused": false,
  "output_mode": "manual_docx",
  "cv_docx": "relative filename.docx",
  "cv_pdf": null,
  "cover_requested": true,
  "cover_requirement": "Configured standing instruction: a cover letter for every pack",
  "cover_docx": "relative filename.docx",
  "cover_pdf": "relative filename.pdf",
  "evidence_map": "relative evidence-map filename.md",
  "source_refs": [],
  "document_checks": {"report": "job.document-checks.json", "checker_version": "1.0.0"},
  "recruiter_review": {"verdict": "pass", "p0": 0, "p1": 0, "p2": 2, "jd_coverage": 0.64, "checked_on": "ISO_DATE"},
  "qa": {"rendered": true, "all_pages_visually_checked": true, "issues": []},
  "unresolved_claims": []
}
```

Use `draft` or `blocked` when required checks fail. `recruiter_review.verdict` is `pass`, `fix_first` or `block`; only `pass` may accompany `status: ready`. Only `ready` files with a current passing document-check report may be uploaded by the calling skill. Ready means document readiness only, not employer disclosure or submission authorisation. If an already-uploaded document changes, return its new version and hashes so the caller replaces and verifies the attachment before submitting; do not assume SEEK has the revision. Scores and evidence maps stay in internal records, never in the candidate-facing CV. Update the private evidence store only from explicit user facts or newly verified source facts, with provenance; a generated CV is not independent evidence for future claims.

## Workflow Examples

### Example 1 — New pack for a role the candidate clearly fits

**Request:** "Tailor my CV for this intelligence analyst vacancy, Word only."
**Path:** read private profile, evidence bank, source index and document preferences → confirm the ad is complete and note `output_mode: manual_docx` → build the requirement-to-evidence map → choose the narrative and write the CV → write the one-page letter, recording the configured standing instruction as its basis when the ad did not ask for one → build both DOCX files, export each PDF from its own DOCX, render and inspect every page of both → recruiter screen → offline checker → rebind review to the delivered hashes → manifest `ready`.
**Output:** DOCX plus PDF for the CV and the letter, evidence map, checker report, `recruiter_review` with its counts, manifest with `cover_requested: true` and a basis that does not misrepresent the employer.

### Example 2 — Rebuild after a late correction

**Request:** "The recruiter-style feedback says my old employer names mean nothing locally — fix that and recheck."
**Path:** confirm which claims the new text needs and whether a private source already supports them (do not invent scale figures) → add one explainer line per unfamiliar employer, beneath the role line → rebuild DOCX, re-export PDF, re-inspect pages and re-measure fill → run the checker: `review_attestation` and `source_review_stale` block until the review is rebound → recompute hashes of the delivered DOCX/PDF/evidence map, re-review the changed pages and claims, rebind → rerun to `checks_passed` → recruiter screen `pass` → `ready`.
**Output:** new file versions with their hashes, so the caller replaces any earlier attachment instead of assuming the old upload still matches.
