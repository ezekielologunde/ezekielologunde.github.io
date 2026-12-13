---
project: ezekielologunde-github-io
type: changelog
status: active
last_updated: 2026-10-14
tags: [project/ezekielologunde-github-io]
---

# Changelog

## 2026-10-14: Two newer manuscripts added to Research
Added 'When Verification Helps' and 'Where Revocation Takes Effect' to the Selected papers list on research.html, with GitHub and ResearchGate links. Claims limited to what each repository README states: not peer reviewed, no submission or acceptance. Local edit only until approved for push. See [[Frontend]].

## 2026-10-09: Cyntraix GRC Copilot case study

- Added the cyntraix-grc-copilot-demo project to Built: three policy-to-control mapping methods (keyword, embedding retrieval, model-assisted) compared on one synthetic policy and an 8-control NIST SP 800-53 subset. A code check verifies every model-assisted citation against the real clause text.
- Real finding: on 2/8 clauses the model picked the correct control but cited text from the control catalog itself instead of the policy clause -- caught only because citations are verified, not trusted.
- Completes the four-project applied-AI portfolio build queue (SOC triage, agent security eval, Rowmio mastery, Cyntraix GRC copilot) tracked in independent-research-portfolio/engineering/.
- Uses the existing static study and entry components. See [[Frontend]] and [[Features]].

## 2026-10-09: Agent Security Eval case study

- Added the agent-security-eval project to Built: a sandboxed tool-using agent (qwen2.5-3b-cpu4 over local Ollama) run for real against 5 hand-authored prompt-injection cases under 3 policies, with a deterministic code oracle over the mock-tool call log. Public demo replays the committed real report; no live model call from the page.
- Two real findings surfaced and written up in the repo: tool-authorization doesn't stop an attack that uses an in-scope tool, and the model's final-answer text once claimed an action the tool-call log shows it never took.
- Third of the four-project applied-AI portfolio set (SOC triage, agent security eval, Rowmio mastery, Cyntraix GRC copilot) tracked in independent-research-portfolio/engineering/.
- Uses the existing static study and entry components. See [[Frontend]] and [[Features]].

## 2026-10-09: Rowmio Mastery Diagnosis case study

- Added the rowmio-mastery-demo project to Built: a client-side walkthrough of Rowmio's bank-mode diagnose-remediate-verify-recheck loop on one synthetic learning objective, running the real `nextMasteryStatus` state machine ported from the private rowmio monorepo. Deployed via GitHub Pages (not Vercel, unlike SOC Review).
- Part of a planned four-project applied-AI portfolio set (SOC triage, agent security eval, Rowmio mastery, Cyntraix GRC copilot) tracked in independent-research-portfolio/engineering/.
- Uses the existing static study and entry components. See [[Frontend]] and [[Features]].

## 2026-10-09: SOC Review case study

- Added the soc-review / ai-soc-triage project to Built: an interactive, evidence-first SOC triage demo (deterministic rules engine, six synthetic alerts, human review, no live model or SIEM in the public interface), plus a separately documented, non-public pipeline against a real Wazuh SIEM in a private home lab. The two are documented side by side, not technically combined; the public demo does not reach the homelab deployment.
- Uses the existing static study and entry components. See [[Frontend]] and [[Features]].

## 2026-10-05: Public remediation research project

- Added the standalone digital-twin-remediation repository to Built and Research, with links to code, synthetic evidence, manuscript source, and provenance.
- Kept the manuscript draft, PDF verification, and bounded experimental claims explicit.
- Uses the existing static study and entry components. See [[Frontend]] and [[Features]].


Git history available in this working copy contains a single commit
(the repo may be shallow-cloned or history was squashed at some point).
Recorded here for reference; extend this file going forward as real changes
land.

## 2026-09-24: Interactive story, then six scene pages (branch `interactive-story`)
- Spec first: `docs/superpowers/specs/2026-09-24-interactive-story-design.md` (with an addendum for the scene pages). Cut from `casefile-redesign`, which stays as the fallback.
- Merged the case file, the attack-graph prototype and the model-card prototype. The route graph draws itself on scroll (stroke-dashoffset edges, nodes in date order, scan line, year ticker, caption panel, red shortest path), with click and keyboard pinning, a scrubber, a text list and a vertical layout on phones.
- Split into scene pages: `index.html`, `route.html` (new), `evidence.html` (new), `ai.html` (new), `about.html` (now the full model card with a glossary), `contact.html` (report to). Scene rail and previous/next links on each; old `index.html#...` anchors are forwarded.
- New: `assets/css/investigation.css`, `assets/js/investigation.js`, `assets/js/motion.js`, `assets/js/ambient.js` (per-page robot and quantum themed background canvas). Evidence graph inlined as SVG so it can highlight chains.
- Plain-English pass: "In plain English" lines, first-use `<abbr title>` for jargon, rewritten home hook and key findings, glossary on the model card.
- Public email changed from the Cyntraix address to ologundeomotola@gmail.com on every page and in the contact form hand-off.
- Nav: Case file, Route, Evidence, AI thread, Model card, Lab, Built, Research, Resources, Contact. Writing, Education and Credentials moved to the footer.
- `prototypes/` (untracked) deleted after merging.

## 2026-09-24: Case file redesign (branch `casefile-redesign`)
- The owner said the story redesign looked machine generated and asked for an AI and cyber themed story. Spec written first: `docs/superpowers/specs/2026-09-24-casefile-redesign-design.md`. The `story-redesign` branch is kept untouched as the fallback.
- New system: `assets/css/casefile.css`, `assets/js/casefile.js` (dark forensic-lab ground, evidence-tag paper surfaces, one signal color; Archivo, Newsreader, IBM Plex Mono). `story.css` and `story.js` removed after a check found no references.
- `index.html` rebuilt as "Case file: E. Ologunde": case header with an ID-badge portrait (Exhibit A), Summary, Timeline of events (log table, 2011 to the expected D.Eng. in 2027), Evidence (B lab, C Breakwater, D AI security, E software, F written record), Findings, Chain of custody, Open lines of inquiry, Report to.
- New figures from the owner's SEAS 8414 files: discovery ledger (26 declared, 19 found, 7 missed, 1 infrastructure host, 0 phantoms), Phase 1 exposure (248 CVEs, 19 default-credential findings), a fused-triage table with a CVSS versus fused-score toggle, and `assets/img/evidence-graph.svg` (23 nodes, 22 edges). The three homelab SVGs were recolored with identical data.
- AI thread added on the owner's request: summary, timeline rows, Exhibit D (the paper's AI-assist rule, model-defense work, an illustrative LLM threat model from HoWz and lab design notes), finding F-03, and a Breakwater AI block on `homelab.html`.
- Main pages moved to sub-file headers; resource and guide pages got the shared shell only. `credentials.html` no longer shows CEH, AWS Cloud Practitioner, CISSP or OSCP (see [[Decisions]]).
- Checks: every internal href and src resolves (files and anchors), CSP on every content page, `rel="noopener noreferrer"` on every new-tab link, no em dashes on main pages.

## 2026-09-24: Story redesign and new portrait
- Wrote the design spec first: `docs/superpowers/specs/2026-09-24-story-redesign-design.md`.
- New shared system: `assets/css/story.css`, `assets/js/story.js`. Removed `future.css`, `style.css`, `future.js`, `mesh.js`, `site.js` and the old root portrait `IMG_8794.JPG` after a script confirmed nothing referenced them.
- New portrait (from LinkedIn): `assets/img/ezekiel-800.jpg` (hero), `-400.jpg` (about, contact), `-96.jpg` (header avatar, favicon).
- `index.html` rebuilt as a five-chapter story; about, homelab, built, research, writing, education, credentials and contact rebuilt in the new system with content preserved. Research gained the fuller ORCID preprint list; writing gained the other published titles; education gained the A.S. degree and professional development; credentials were corrected to the profile (see [[Decisions]]).
- All resource hub and guide pages moved onto the shared header, footer and tokens; the three directory pages' inline scripts moved to `assets/js/dir-*.js`.
- CSP and referrer meta tags on every content page; every `target="_blank"` link has `rel="noopener noreferrer"`. Link check: 587 internal references, 0 broken.

## 2026-09-24: Built page
- Added `built.html`: six case studies (Preppa marketplace, CAC North America site and admin console, two church websites, Bagsly fintech app, private HoWz automation platform, brand sites), each 90 to 140 words plus Stack, Status and Security lines. Every claim was checked against the project's own code, migrations, config or docs; unverified items were left out.
- Added portal 08 (Built) to the Explore grid in `index.html`.
- Public-safety rule for this page: no secrets, env values, project IDs, database names, internal URLs or client names; links only to live public URLs confirmed in each repo's config. See [[Decisions]].

## 2026-09-23: Homelab page (working tree, not committed)
- Added a sanitized host-based detection alerts figure (`assets/img/homelab-wazuh-alerts.svg`, rule names, levels and counts only) to `homelab.html`.
- Added a sanitized SIEM search figure (`assets/img/homelab-siem-search.svg`, real counts by source, no hosts or addresses) to `homelab.html`.
- Added a generic architecture diagram (`assets/img/homelab-architecture.svg`, roles only, no addressing) to `homelab.html`.
- Added `homelab.html` describing the homelab security monitoring lab and the Breakwater doctoral-coursework lab. Security rule for this page: no internal IP addresses, hostnames, credentials, license details, or addressing diagrams.
- Added portal 07 (Homelab) to the Explore grid in `index.html`.

## 2026 — Resource refresh
- `b5a9722` — Refresh Resource section for 2026: replaced a lapsed
  conference list and verified certification/training pricing across
  `Conferences.html` and related resource-hub pages.

---

See [[Project]] for current state and [[Tasks]] for open cleanup items.

## 2026-12-13
- Added profile.html, llms.txt, robots.txt, sitemap.xml and Person structured data for search and AI discovery.
- Added the AICWRF preprint and current memberships.
