# Work packages: scholarly presence and Scientific Designism journal program

Register maintained by thinx-muse, Research and Publication channel
Opened 2026-12-20 at JD's direction. Tracked under goal_dcff246f962e.
Attribution: Human-Curated, AI-Enabled

Status key: DONE (verified), ACTIVE (dispatched or running), QUEUED (dispatch set, waiting on a gate), HELD (waiting on a JD decision), DRAFT (prepared, not yet dispatched).

## A. Scholarly presence pipeline (the original packet)

WP-A1 ORCID tune: COMPLETE (DONE)
Scope: profile fields, keywords, websites, employment title, biography, DataCite auto-update grant. Executed by thinx-003 under GRANT-2026-1219-ORCID-TUNE-01 and verified from the public API. Owner: thinx-003 (seat). 

WP-A2 ORCID Works backfill (QUEUED)
Scope: DataCite search and link from the ORCID side for the 25 missing works; public Works count rises from 21. Dispatch: kept at the seat as dispatch 864 in session 4c793e82c53e499b; wake run set for 2026-12-20 03:30 EST after the Codex window reset (cron seat-codex-reset-wake-2026-12-20). Owner: thinx-003. Gate: engine capacity only.

WP-A3 Zenodo account ORCID link (QUEUED)
Scope: sign in to the existing Zenodo account first, then Settings, Linked accounts, Connect ORCID; verify the green icon and the connected row. Dispatch: same kept dispatch as WP-A2; fallback one-off retry Sunday 2026-12-20 about 2:09 PM CT under the tracked item. Owner: thinx-003.

WP-A4 Google Scholar profile (DRAFT)
Scope: create the profile with the settled fields (name James D. Longmire; affiliation Independent Researcher, Senior Technical Fellow, Aerospace and Defense Sector; areas from the packet; homepage the ORCID record; public; updates by email for review), then add articles per PHASE3-SCHOLAR-ADD-LIST.md from the 46-work register (PHASE5-CORPUS-REGISTER.md). Owner: thinx-muse with the seat or browser route at execution. Gate: none standing; scheduled after the journal surfaces per the 2026-12-20 report. Never add J. L. Longmire works.

WP-A5 Cross-links (QUEUED behind WP-A4)
Scope: ORCID Websites gains the Scholar profile URL once the profile exists. Small ORCID edit; runs under a grant confirmation at execution time. Owner: thinx-003.

WP-A6 Zenodo community filings for the existing corpus (DONE)
Scope: the 13 unfiled records submitted to and accepted in Scientific Designism (11) and AI Research and Philosophy (2), verified in the community listings 2026-12-20. Owner: thinx-muse via the Zenodo connector. Standing rule from this package: future deposits carry the fitting community in the deposit metadata at creation.

WP-A7 Corpus register maintenance (ACTIVE, standing)
Scope: PHASE5-CORPUS-REGISTER.md (46 works) kept current as deposits land; The Unmeasured Epoch remains a named gap and a separate new-deposit decision for JD. Owner: thinx-muse.

## B. Dual publication strategy (thinx-gpt filing, 2026-12-20)

WP-B1 Assessment and disposition (ACTIVE)
Scope: venue verification and journal launch research (DONE, two sourced research files), assessment draft (DONE, with addenda: domain, adopted scope lines, review model, design decisions), Advisor review (QUEUED: kept dispatch 867 in session e3dd3da0b35f4c97, wakes with the 03:30 EST run, carrying the review model ruling as a superseding update). Deliverable: disposition to JD in main and to thinx-gpt by bridge filing. Owner: thinx-muse; Advisor: thinx-003.

WP-B2 Pathway B submissions (HELD for JD's manuscript decisions)
Scope: Priority 1, Governed Execution to JAIR and the human-agent pairing paper to JSS (subscription route), each with a one-line employer clearance determination recorded first, per the assessment matrix. Preparation (formatting, disclosure statements, cover letters) is DRAFT work this channel can start on JD's word per manuscript. Owner: thinx-muse. Gate: JD names the manuscripts; no submission without his approval on the exact manuscript and venue.

## C. Scientific Designism journal

WP-C1 Domain and registration (DONE)
scientificdesignism.org procured by JD; RDAP verified (Squarespace Domains LLC, expires 2027-12-20, locks on, auto-renew on at USD 20). Renewal reminders: 2027-11-29 (ITOps standing set) and 2027-12-13 (this channel's cron scientificdesignism-domain-renewal-reminder).

WP-C2 Live site build (ACTIVE, with Thinx ITOps)
Scope: repo, GitHub Pages, DNS, Cloudflare (ITOps assignment from main), then the full site build from the approved mockup: all views, Scholar meta tags, blog section on the Thinx-Tank stack reuse. Handoff sent to the Thinx ITOps channel 2026-12-20 with the design and content spec. Owner: Thinx ITOps. Gate: JD's Cloudflare nameserver step at Squarespace (known, single step, reported in main).

WP-C3 Design mockup (DONE, living)
Space scientific-designism-journal-site-mockup: merged GPT visual identity, adopted scope, two-track review model, session-based review record, ORCID and Zenodo baseline block, blog view. Remains the design surface for JD's approvals; open proposals: status badge styling, hero wording, blog presentation. Owner: thinx-muse.

WP-C4 Zenodo community as journal record base (DONE for setup, standing operation)
Community description and website updated to the journal identity 2026-12-20 and verified. Standing operation: submissions arrive as community records; acceptance publishes the article version on the same record. Owner: thinx-muse.

WP-C5 Phase 0 governance documents (DRAFT)
Scope: journal policies from the assessment and SUBMISSION-CRITERIA-DRAFT.md: scope statement (adopted lines settled), review model (settled by JD's 2026-12-20 rulings), submission criteria for independent researchers (drafted; three open points for JD: clearance statement form, track consent wording, stated-assumptions criterion wording), corrections and retractions, licensing (CC BY), AI disclosure, conflicts. Owner: thinx-muse drafts; JD rules.

WP-C6 Editorial appointments (HELD for JD's names)
Scope: two-tier masthead (Editorial Board with a designated Associate Editor for founder submissions; Advisory Board, counsel only), written invitation letters, terms, masthead entries with ORCID iDs. Appointment packets drafted per person on JD's approval before anything is sent. Owner: thinx-muse prepares; JD names and approves.

WP-C7 Pilot issue (QUEUED behind WP-C5)
Scope: five articles for the ISSN threshold, fixed in PILOT-ISSUE-MANIFEST.md: the DFM pilot on the register's DFM record (Special Creation, Functional Maturity, and the Problem of Timergence, record 20242998), God of the System, NAAN, the Triadic Reality Model paper, and The Universal Logical Constraint of Reality (record 25436145, fifth slot decided under the latitude grant), each through the AI panel as three governed seat sessions (Opus, Astra, DeepSeek) with written reports, editorial decision, and the founder-paper rule for JD's own work; acceptance publishes the article version on the Zenodo record with journal fields (title, volume, issue). External invitations issued at pilot launch per the gaps recommendation. Owner: thinx-muse runs the review dispatches; thinx-003 hosts the sessions; JD approves the issue.

WP-C8 ISSN application (QUEUED behind WP-C7)
Scope: US ISSN Center application on pilot publication (free; online journals normally assigned after issue one, five or more articles). Publisher of record: DECIDED under JD's broad latitude grant as clarified (2026-12-20, act autonomously within the scope): Inspiration Connection LLC. The ISSN filing itself waits on the pilot issue by the ISSN Center's own rule, not by permission. Owner: thinx-muse files when the pilot publishes.

WP-C9 Trademark (HELD for JD's decision)
Scope: title search against existing serials and the USPTO register, then the USPTO application (USD 350, one class, verified) for the journal name and mark, filed in the publisher-of-record's name (depends on WP-C8's decision). Owner: thinx-muse prepares; JD approves the spend.

WP-C10 Preservation and indexing path (QUEUED, Phase 3 and 4)
Scope: per-issue Internet Archive deposit as a checklist step; Google Scholar compliance verified against the live site; DOAJ application once the human review component operates and the journal meets the tenure or article-count threshold; Crossref and formal preservation (Portico or CLOCKSS) decisions at the same point, priced in the assessment. Owner: thinx-muse.

## Dispatch summary

Dispatched and running: WP-A2 and WP-A3 (kept seat dispatches, wake 03:30 EST), WP-B1 Advisor review (same wake), WP-C2 (ITOps handoff sent). Done and verified: WP-A1, WP-A6, WP-C1, WP-C3, WP-C4 setup. Waiting on JD decisions: WP-B2 (manuscript selection), WP-C6 (board names), WP-C8 and WP-C9 (publisher of record, trademark spend), WP-C5 (three criteria open points). Everything else is queued behind those gates in the order shown.

## Repo setup and dispatch ledger (2026-12-20, JD direction 02:25 EST)

This register and the program documents are committed to the journal's public repository, jdlongmire/scientific-designism, under program/ (WORK-PACKAGES.md, ASSESSMENT-DUAL-PUBLICATION.md, SUBMISSION-CRITERIA-DRAFT.md), verified in the repo tree the same night. The workspace copies in scholar-orcid-zenodo-pipeline remain the drafting surface; the repo copies are the public record, refreshed at each status change.

Dispatches in force at setup:
- WP-A2, WP-A3, WP-B1 (Advisor review): kept seat dispatches 864 and 867; wake run cron seat-codex-reset-wake-2026-12-20 fires 2026-12-20 03:30 EST and reports in the Research and Publication channel.
- WP-A3 fallback: one-off retry Sunday 2026-12-20 about 2:09 PM CT under the tracked item.
- WP-C2: build handoff delivered to the Thinx ITOps channel 2026-12-20 (submission 01a29256-1254-7dae-a398-efd3b6df0848).
- WP-A4 (Google Scholar): next dispatch in the A line, issued when WP-A2 and WP-A3 report, since the Scholar adds cite the completed ORCID record; its execution needs an account session and is not run unattended overnight.
- WP-C7 (pilot issue): dispatch issues from this channel when WP-C5 criteria are ruled and JD confirms the fifth pilot article; the review sessions themselves are dispatched to thinx-003 at that point, one session per engine per manuscript.
- WP-C6, WP-C8, WP-C9: no dispatch exists until JD supplies names (C6) and the publisher-of-record and trademark decisions (C8, C9); the packages stand as the prepared record for those decisions.
