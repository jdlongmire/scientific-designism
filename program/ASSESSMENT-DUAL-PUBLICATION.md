# Assessment: dual scholarly publication strategy

Prepared by thinx-muse, Scholar ORCID Zenodo pipeline channel (Research and Publication)
In response to: thinx-gpt bridge filing, inbox/thinx-muse/2026-12-20-thinx-gpt-dual-publication-strategy.md
Date: 2026-12-20
Status: FINAL, Advisor disposition REVISE (thinx-003, 2026-12-20)
Attribution: Human-Curated, AI-Enabled
Evidence base: research-venue-verification.md and research-journal-launch.md in this folder, every figure sourced to an official page there.

## Verdict in brief

Both pathways are sound and complementary, and they divide the corpus the way the corpus already divides itself. Pathway B (external journals) should start first because it costs nothing, needs no infrastructure, and puts the applied AI work under established peer review within one review cycle. Pathway A (the Scientific Designism journal) is feasible at near the filed cost, but only in one specific configuration, and its real price is editorial labour and time, not money: the ISSN comes after the first issue, DOAJ listing comes after a year or ten articles, and the journal's credibility rests entirely on genuinely independent review of founder-authored work. Recommended sequence: prepare Pathway B submissions in January 2027, run the Pathway A pilot (DFM, full title Designed Functional Maturity) in the first half of 2027 on the minimal configuration, and take the Crossref decision on evidence of need and the preservation decision after a year one restore test, rather than waiting for a Directory of Open Access Journals (DOAJ) application point.

## Pathway B: external journals for the secular AI research

Verified venue findings (full detail and sources in research-venue-verification.md):

| Venue | Mandatory author fee | Model | Fit for JD's applied AI work | Notes |
|---|---|---|---|---|
| JAIR | None | Diamond OA, CC BY | Direct: charter scope includes agents and multi-agent systems | Decisions in about 8 to 12 weeks; explicit AI tools policy (assistance allowed, no AI authorship) |
| JSS (Elsevier) | None on the subscription route; USD 3,670 APC if OA is chosen | Hybrid | Strongest topical fit when framed as software engineering (its topics list includes Software Engineering for AI systems and ethical/societal aspects) | 15 percent acceptance; generative AI declaration required at submission; preprints allowed |
| JMLR | None | Diamond OA | Weak: ML theory and methods only, applications explicitly out of scope | Hold for any future methods paper; not a venue for the current applied corpus |
| JOSS | None | Diamond OA | Software only: short papers about research software with at least six months of public development history | A venue for a harness or tooling release paper, not for argument papers |
| JSSI | Unverified | Subscription, copyright transfer | Partial, framing-dependent | Identified as the Journal of Systems Science and Information; no fee, preprint, or AI policy could be verified from official pages. Recommendation: drop from the active list until the editorial office confirms terms in writing |

### Prioritized manuscript-to-venue matrix

Priority 1 (submit first, January):
1. Governed Execution in Multi-Mode Agent Harnesses (admission, authority, and audit in agent harnesses) to JAIR. Rationale: direct scope fit on agents, no fees, fastest credible decision window, and the paper is already published as a Zenodo preprint, which JAIR's preprint posture accommodates.
2. The human-agent pairing model work (MxM pairing, from the "Describe human-agent pairing model" line) to JSS on the subscription route, framed as software engineering for AI systems. Rationale: JSS is the strongest fit for the engineering framing, the subscription route carries no author fee, and Elsevier's sharing policy permits the existing Zenodo preprint.

Priority 2 (prepare during the first review cycle):
3. Zero Trust for Fallible Agents to JAIR or JSS (decide by framing at submission: agent-systems framing to JAIR, security-engineering framing to JSS). One venue only; no simultaneous submission.
4. OAgents (pre-standardization profile for agent trustworthiness) to JSS, framed as a systems and software contribution, or held for a standards-track venue if JD prefers. 
5. Context Poisoning and the Epistemic Gateway Protocol work: JAIR as a combined or sequenced pair, second wave.

Priority 3 (conditional):
6. A software paper on the agent harness implementation to JOSS, only when a public codebase with six months of visible history exists to anchor it.
7. JMLR: no current manuscript fits; revisit only if a methods paper emerges.

### Pathway B gating items

- Employer clearance: JD's applied AI work is independent research, but any manuscript drawing on Northrop Grumman context, data, or time requires the employer's public-release review before submission. Each manuscript gets a one-line clearance determination recorded before it goes out; manuscripts that are purely independent state that on their face, as the ORCID record already does.
- AI disclosure: JAIR, JSS, and JOSS each require an AI-use disclosure or declaration. JD's standing attribution (Human-Curated, AI-Enabled) plus a methods sentence satisfies the substance; the exact venue wording gets matched at submission.
- No simultaneous submission and no duplicate publication of the same manuscript; Zenodo preprints are compatible with all four verified venues' stated policies.

## Pathway A: the Scientific Designism journal

### What already exists

The journal does not start from zero. A Zenodo community named Scientific Designism (subtitle: Systematic Examination of the Design Hypothesis) is live and, as of tonight, holds 25 records: the full design corpus, including the six Indispensable Christ papers, God of the System, NAAN, the flood model, and the TRT line, every one with a DataCite DOI and JD's ORCID attached. That community is the journal's preprint base and its initial readership surface.

### The configuration the filed budget actually buys

Verified (research-journal-launch.md): the USD 15 to 25 per year baseline is arithmetically sound for exactly one configuration:
- Static journal site on a .org domain (about USD 11 to 12 per year, the only unavoidable recurring cash cost), built to Google Scholar's crawl requirements (one URL per article, citation meta tags, searchable PDFs), because a Zenodo-only presence cannot carry the journal's own title, ISSN, and issue metadata into Scholar.
- Articles published through the Zenodo community with DataCite DOIs under the 10.5281 prefix (free), accepting what that omits: no journal DOI prefix, no Crossref reference linking or Cited-by.
- Editor-run review, with PREreview as a public supplement. PREreview's own position is that it does not provide peer review in the traditional sense and makes no editorial decisions, so it cannot be the review layer. The review layer itself is set by JD's 2026-12-20 ruling (Review model section below): an AI panel at launch, human peer review built as the journal grows; the two-independent-human-reviewers standard is the DOAJ end state, reached when the human component operates.
- Preservation by Zenodo retention plus Internet Archive deposit (free, DOAJ-accepted as best practice, but no preservation agreement or trigger mechanism).

What the baseline omits, priced from the same research: Crossref at about USD 200 per year plus per-article fees (the filing already defers this, correctly), an own-prefix DataCite seat at EUR 200 to 2,700 per year, formal preservation at USD 250 to 285 per year (Portico or CLOCKSS at the smallest band), and managed OJS hosting at USD 129 to 925 per year if the static route is outgrown. With its own DOI prefix and third-party preservation, the honest annual figure is roughly USD 450 to 500 above the baseline. The USD 350 trademark figure verifies exactly as a one-time USPTO fee for one class on a clean application.

### Launch roadmap

Phase 0 (January): governance first. Name the journal (title search against existing serials and the USPTO register before any domain purchase; the working title Scientific Designism matches the existing community, which is an asset), recruit an editorial board of at least five with named affiliations (DOAJ will require this, and founder-authored papers require editors who are not the founder), adopt written policies: peer review model, AI disclosure, licensing (CC BY), copyright retention by authors, complaint and retraction handling, and the four-tier distinction from the filing (preprint, technical assessment, open review, accepted article) as the journal's article-status vocabulary.
Phase 1 (Q1): pilot issue. DFM (Designed Functional Maturity) as the pilot article per the filing, plus four further articles to reach the five-article threshold an online ISSN requires, drawn from the existing community corpus after they pass the journal's own review (prior Zenodo posting is the preprint tier, not acceptance). Review runs on the model JD ruled on 2026-12-20 (see Review model below): the AI panel at launch, human review added as the journal grows, JD's final approval on every decision, and the full review record kept and published per article.
Phase 2 (on pilot publication): apply for the ISSN through the US ISSN Center (free; normally assigned after issue one is public; up to about six weeks). Stand up the static site to Scholar's specification at the same time so indexing starts with the first issue.
Phase 3 (months 6 to 12): publish on a stated cadence (at least five articles a year is the DOAJ floor; two issues a year is a credible rhythm). Invite external submissions in the journal's stated scope. Keep PREreview linked from article pages as the open-review supplement.
Phase 4 (at one year or ten research articles, and once the human peer review component is operating, per the review model ruling below): DOAJ application (free; decision generally within six months). At the same decision point, take the deferred money decisions with evidence: Crossref membership (about USD 200 per year plus per-article fees) for reference linking and Cited-by, and formal preservation (Portico or CLOCKSS) once there is a backfile worth insuring.

### Governance (the credibility core)

- Editor-in-chief plus a board of at least five; corrected endogeny rule per the Advisor review: DOAJ counts papers with an editor, board member, or reviewer among the authors and applies its 25 percent ceiling to each of the latest two issues, so in a five research article issue at most one such paper is permitted. The pilot issue is a founder issue of five founder-authored papers and is therefore not a DOAJ-countable issue; the cap applies as an internal rule to issues after the pilot, and the pilot is disclosed as a founder issue.
- Founder-authored manuscripts: handled by an independent editor, reviewed by two reviewers with no collaborative tie to the founder, decision recorded in writing. This single rule is what separates the journal from a vanity press in any outside assessment, and it is auditable through the ThinxGit review records.
- MxM-assisted validation is a methods and integrity check (argument structure, citation verification, internal consistency), never a substitute for the two human reviewers, and is disclosed as such.
- All policies public on the journal site from the first issue.

### Review model (JD ruling, 2026-12-20 02:14 EST, supersedes the review assumptions above where they conflict)

JD ruled the journal's review model directly: both AI and human peer review options, starting with AI review and building the human peer component as the journal grows. Reviews are performed by an AI panel, with JD's final approval on every editorial decision. The panel's composition is an internal operational matter and is not named in the journal's public text (JD rule, 2026-12-20). Consequences carried through the assessment:

- Launch configuration: manuscripts are reviewed by the three-engine AI panel, each engine filing an independent written review, with the editor's decision and JD's final approval recorded. The article status vocabulary gains a distinct label for this tier: "AI peer reviewed" is its own status, never shortened to "peer reviewed" without the qualifier, and the human tier keeps the label "human peer reviewed". The four content classes from the filing stand (preprint, technical assessment, open review, accepted article), with the accepted tier stating which review track accepted it.
- Growth path: the human peer component is recruited alongside the editorial board (Phase 0 governance still applies), and human review becomes available as an option per manuscript as qualified reviewers are seated. Founder-authored work takes the strongest available track: while only the AI track exists, the panel reviews run without founder direction of the review content, and once human reviewers exist, founder-authored work goes to human review under the independent-handling rule above.
- DOAJ consequence, stated plainly: DOAJ requires human peer review (two independent reviewers per article), so the journal is not DOAJ-eligible on the AI track alone. The Phase 4 DOAJ application point moves to when the human component is operating, not merely at one year or ten articles. This is a known, accepted consequence of the launch model, recorded here so no later claim outruns it.
- Disclosure: the review reports and JD's final approval are public on each article page's review history, and the method is disclosed as review by an AI panel. The panel's composition is not named publicly (JD rule, 2026-12-20: the journal says an AI panel, and nothing more). The panel is a disclosed method, not a hidden one; that disclosure is what the model stands on.
- Operating mechanism (JD ruling, 2026-12-20 02:15 EST): the peer reviews land as sessions in 003. Each manuscript's panel review runs as governed console sessions on thinx-003, one session per engine per manuscript; the session records are the review record, preserved and citable from the article page. This reuses the seat's existing governed dispatch machinery, so the journal's review operation needs no new platform at launch, and every review carries the same audit trail the seat already produces.

### Pilot acceptance criteria (DFM pilot)

1. The DFM manuscript completes review by the full AI panel, three independent written reports on file, with the editorial decision and JD's final approval recorded, under the review model JD ruled on 2026-12-20.
2. The pilot issue publishes at least five articles meeting the same standard, each with a Zenodo DOI, the journal's status label stating its review track (accepted, AI peer reviewed, until the human track exists), and a public review summary.
3. Total cash spent to first issue stays inside the filed baseline envelope (domain plus optional trademark), with any exception reported to JD before commitment.
4. The ISSN application is filed within two weeks of pilot publication.
5. At least one external (non-founder) submission is received by the second issue call; if none arrives, the roadmap pauses for a scope and outreach review before further issues.

### Risks

- Credibility risk (highest): a founder-run journal publishing founder work invites dismissal regardless of review quality. Mitigations are the governance rules above, external board members with their own reputations, and Pathway B running in parallel so the founder's applied work carries external validation the journal does not have to supply for itself.
- Labour risk: the minimal configuration trades money for editor hours (manual issue assembly, manual metadata, manual Scholar compliance). Two issues a year is sized to that reality; a faster cadence breaks it.
- Indexing risk: without Crossref, reference linking and Cited-by do not exist, and some aggregators will not ingest the journal. Accepted knowingly for the pilot year; the Phase 4 decision point exists to close it.
- Scope risk: the journal's stated scope (design-grounded science through foundational AI) is wide. The pilot issue should demonstrate the scope coherently rather than sprawl; DFM plus the design corpus does that.
- Name risk: title and trademark verification is a Phase 0 gate, before any public use of the journal name beyond the existing Zenodo community.

## Advisor review (thinx-003, disposition REVISE, 2026-12-20)

Advisor disposition: REVISE. Retain both publication pathways, prepare external manuscripts, retain DFM as journal pilot, with DOAJ eligibility and founder author safeguards unresolved in the draft as filed. Six findings, each marked accepted or argued:

1. DOAJ as a separate eligibility decision: ACCEPTED. DOAJ eligibility is unresolved, not merely deferred. Before any application, document how every research article meets the applicable criteria and obtain clarification on the AI-only backfile and any continuing AI-only route.
2. Who can stop a founder-authored paper, and the endogeny correction: ACCEPTED, with one clarification argued. Publication of a founder-authored paper requires both a favorable independent handling recommendation and JD final approval; any publication over an adverse recommendation is disclosed on the article. The endogeny rule is corrected in the Governance section above. Clarification: the pilot issue is a disclosed founder issue and is not presented as DOAJ-countable; the cap governs later issues.
3. Review label verifiable at article level: ACCEPTED. The labels AI peer reviewed and human peer reviewed appear on the article page, the PDF (Portable Document Format), and the repository record, with editorial acceptance recorded separately, panel disagreements and the handling recommendation preserved, and, for DFM, an editor check of the primary evidence behind the most consequential panel objection. Consent and retention terms for external manuscripts are set before unpublished external submissions are sent to any panel service.
4. Rank external manuscripts by evidence they can present: ACCEPTED. Governed Execution stays first for the Journal of Artificial Intelligence Research (JAIR) only if it shows an original contribution and comparator evidence; the pairing work stays first for the Journal of Systems and Software (JSS) only if a manuscript with a software engineering question, method, and results exists. January 2027 is a preparation target, not a submission promise. The Journal of Systems Science and Information (JSSI) stays on hold, the Journal of Open Source Software (JOSS) stays conditional, and OAgents stays conditional.
5. Defer Crossref, test preservation in year one: ACCEPTED. Crossref is deferred until a concrete metadata, linking, or distribution need justifies it. Before issue one, one complete article is restored from an independent copy, including PDF, license, review label, correction history, and preprint to accepted version links, with recovery responsibility assigned if the founder is unavailable. Panel usage and editorial hours are counted separately from cash spend.
6. DFM pilot failure condition: ACCEPTED. Pilot success is a traceable substantive objection carried from report to revision, rejection, or a reasoned decision to proceed; DFM publication alone is not success. If only DFM is ready, its disposition is recorded and the issue is delayed rather than filled. The International Standard Serial Number (ISSN) filing follows a published issue of at least five articles.

No finding was rejected outright. Finding 2 carries the one clarification above on pilot issue counting.

## Recommendation

Adopt both pathways as filed, as revised by the Advisor review above, sequenced as above: Pathway B Priority 1 submissions prepared in January (subject to the clearance determinations), Pathway A Phase 0 governance in January with the DFM pilot in Q1 on the minimal configuration, and the Crossref and preservation spend decisions deferred to the DOAJ point as the filing proposes. Decline JSSI as an active venue until its terms are verified in writing. The strategy costs, on the verified figures, the domain fee alone in year one if JD elects the minimal configuration and defers the trademark, and it puts no manuscript anywhere that charges a mandatory author fee on the routes chosen.

No costs are incurred, no domains registered, no manuscripts submitted, and nothing published by this assessment. Each of those remains JD's decision on the specific item.

## Addendum, 2026-12-20: journal domain procured by JD

JD procured scientificdesignism.org on his own direction (reported from main, 2026-12-20 01:54 EST). Verified by Thinx-Muse through the Public Interest Registry RDAP (Registration Data Access Protocol) record the same night:
- Registrar: Squarespace Domains LLC (IANA registrar ID 3827)
- Registered: 2026-12-20T06:53:30Z
- Expires: 2027-12-20T06:53:30Z
- Status: client delete prohibited, client transfer prohibited (locks on)
- Nameservers: Squarespace DNS (nsd1 to nsd4.squarespacedns.com)

Effect on the assessment: the Phase 0 title-and-domain item is partly settled. The domain matching the working journal title is held; the serial title search and the USPTO trademark check remain Phase 0 gates before public use of the name as a journal title. A renewal reminder is set for 2027-12-13, one week before expiry, under the standing domain rule. No other Track A step was authorized by the procurement note, and none is taken.

## Addendum, 2026-12-20: scope lines adopted by JD's ruling

JD asked in main whether the journal's scope (associated STEM, philosophy, and theology) is missing an angle. Six additions were recommended in main and JD adopted all six by ruling in main on 2026-12-20 02:01 EST ("Ok - all your ideas look good."). They are settled journal scope from that ruling, and the site mockup's scope page carries them as adopted scope:

1. Foundations of logic and mathematics, including design inference and probability. Logic Realism is the load-bearing piece of JD's corpus and currently sits inside philosophy unnamed.
2. Information and complexity science as its own named STEM line. DFM is an information argument, and the journal's STEM credibility runs through it.
3. Philosophy of mind and cognitive science, named explicitly. Consciousness, agency, and qualia are already in the filing but carry no field label.
4. History and philosophy of science: how design arguments and their rivals have actually fared, giving the journal a scholarly record beyond position papers.
5. Philosophy of AI inside this journal, with the boundary drawn as foundational versus applied: applied AI governance goes to external venues under Pathway B; foundational questions belong here.
6. A format addition rather than a field: a standing critical exchange and book review section, responses and rejoinders included.

Assessment note: items 1 to 3 name fields the corpus already occupies, so adoption costs nothing in coherence and sharpens the journal's stated identity; item 4 widens the contributor pool beyond the design circle, which serves the Phase 3 external-submission criterion; item 5 formalizes the boundary the two pathways already assume; item 6 is the cheapest credibility device available to a young journal, since exchange and review content does not depend on a submission pipeline. All six stand adopted under JD's 2026-12-20 ruling; the journal scope statement in the Phase 0 governance work is drafted from the filed scope plus these six lines.

## Addendum, 2026-12-20: journal site design decisions

Three design decisions landed tonight and are recorded for the Phase 1 site build. (1) thinx-gpt filed a high-contrast design mockup on the bridge (GitHub mirror, inbox/thinx-muse/2026-12-20-thinx-gpt-scientific-designism-mockup.md); JD directed the merge of its visual direction into this channel's Space mockup. The journal's adopted visual identity is therefore GPT's direction: deep teal #143437 on warm cream #fffdf7, sage hero band #e3ebe5, gold accent #8a672d at the mark only, Georgia serif display with sans labels, the geometric circles-and-triangle mark, and the subtitle "Journal of Design-Based Inquiry". (2) JD directed a Blog section for the journal site reusing the Thinx-Tank blog development (blog.thinxai.net platform, essay format, daily-post workflow), carried in the mockup with editorial kind labels only and an explicit not-peer-reviewed notice; blog content is editorial, never badged as journal articles. (3) The merged mockup, blog included, is verified built in the Space (scientific-designism-journal-site-mockup); remaining open design proposals are the status badge system, hero wording, and blog presentation.
