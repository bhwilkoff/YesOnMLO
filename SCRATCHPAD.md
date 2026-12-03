# Project Scratchpad — Yes on 4A (Citizens for LPS Campaign Toolkit)

> Active working notes. When this file exceeds ~150 lines, move
> completed milestone detail to ARCHIVE.md and keep this lean.
>
> See `PARITY.md` for the cross-platform feature matrix (single
> source of truth — don't duplicate rows here).
>
> The Current State block below is injected at every session start.
> If it drifts behind the code, fix it FIRST, then work — a stale
> scratchpad is worse than none.

## Current state

- **Status**: Campaign over. **4A passed.** Live at https://yeson4a.org with an
  outcome note on the home page. The repo is now a template for future elections.
- **Start here for a new election**: `docs/RUN-IT-AGAIN.md`.
- **Media**: `campaign-archive` branch (Decision 063). Originals stay in `private/`.
- **Last session**: 2026-11-05
- **Open questions**: none for the toolkit. A new campaign owns this section.

---

## Milestones

### M0 — Campaign foundation ✅ (2026-08-26)

- [x] Platform set decided: **web only** (Decision 053)
- [x] CLAUDE.md project identity + campaign palette
- [x] PARITY.md: platform set + toolkit feature rows
- [x] Campaign facts data plane (`js/data.js` ← CAMPAIGN-BRIEF.md,
      Decision 054) with ⚠️ VERIFY provenance flags
- [x] Research corpus: campaign strategy, social media playbook,
      Colorado compliance (docs/campaign/ + docs/research/)
- [x] Private/public split (`git ignore/` + `private/` gitignored,
      Decision 056)
- [ ] GitHub Pages enabled (blocked on repo-visibility decision)

### M1 — Web toolkit v1 ✅ (2026-08-26)

A voter can understand the measure, see their own cost with the math
shown, and find how to vote; a volunteer can pull story prompts and
facts to share.

Learning-orientation check (Decision 057): calculator shows all
arithmetic and invites adjusting assumptions ✅; FAQ teaches the
funding system ✅; share kit prompts personal stories over
copy-paste ✅; vanilla no-framework implementation ✅.

**Acceptance** (web): 7 views render from data plane ✅ (DOM-shim
smoke test 10/10); unverified figures visibly labeled ✅; "Paid for
by" on every surface ✅; real-browser + phone-width check ⏳.

### M2 — Verification pass + shareable tools (next)

- [ ] All ⚠️ VERIFY facts confirmed or corrected (see Current State)
- [ ] Real-browser render check at 375px + dark mode
- [ ] Registered agent name in footer disclaimer
- [ ] Myth-vs-fact shareable card generator (learning-orientation
      check before building)
- [ ] Interactive week-by-week content calendar for the social team

---

## When to add a binding design doc

When a platform crosses ~5 views OR you find yourself making
inconsistent UI choices, create that platform's binding doc —
`tvOS-DESIGN.md`, `iOS-DESIGN.md`, `macOS-DESIGN.md`, `WEB-DESIGN.md`,
`ANDROID-DESIGN.md` — seeded from the matching per-platform template
in `docs/templates/` (start from `PLATFORM-DESIGN-template.md`, the
index). Invoke
`binding-design-doc-discipline` for the workflow. Treat as binding
from the moment it exists.

The sibling docs share a shape: the **principles** are identical;
the **idioms** they reference diverge per platform. Deliberate
rule inversions between platforms (tvOS auto-focuses Play; iOS
never steals focus) are stated explicitly so they don't get
"harmonized" away.

---

## Open questions

<!-- Add questions as they arise; remove when resolved. Don't
     accumulate — every question should have a path to resolution. -->

---

## Out of scope (intentionally)

Document explicitly-rejected ideas so future sessions don't
re-litigate them. "We thought about this and chose not to design it
now" is far more useful than silently re-arriving at the same answer.

When a request gets declined, write a row. Format:
`**Idea** — Why declined. Revisit when …` (revisit condition lets
the entry retire when circumstances change).

| Idea | Why declined | Revisit when |
|---|---|---|
| <!-- e.g. Web push notifications | Too-inconsistent UX across browsers; APNs/FCM cover the need on mobile | iOS + Android push ship and a real cross-platform request appears --> | | |
| **Social listening / mention-tracking hub** (2026-09-11) | Steering-committee idea; the repo owner's call was "it seems like the wrong place to build it." The feasibility also never reached the question: Facebook post search has been closed since ~2015 and CrowdTangle shut down Aug 2024, Instagram and Threads have no public search, and Nextdoor has no API and forbids scraping — so the two highest-value audiences could never be covered, and what remained (Reddit, Bluesky, news RSS) is a fraction of the conversation. A person-centric version would also have published a searchable file of named neighbors' political speech from a deliberately public repo. | A vendor the committee already pays covers it, or the need narrows to one source with a real API (e.g. "watch these 3 Reddit threads") and lands somewhere other than this toolkit |

---

## Session log

<!-- Append-only. Format: state found → work done → state left.
     Keep entries short — one paragraph per session. -->

**2026-08-24 — Windows scaffold + Tidbits lessons ported.** Found: sixth-gen
template with docs/windows/ present but no `windows/` source scaffold, a
WINDOWS-STORE-SUBMISSION.md that was an unadapted Tidbits copy (real Store
IDs), a playbook describing a pre-ship layout, and no vendored Windows skill.
Done: committed the `windows/` scaffold (AppName.Core / .App / .HeadlessTests /
.Windows — the as-shipped Tidbits architecture with every version gotcha
pre-solved; builds clean, 11 headless tests pass, shell PNGs verified light +
dark at 1180×760 and the 900×680 floor, versions stamped from
AppVersion.xcconfig); generalized WINDOWS-STORE-SUBMISSION.md (placeholders +
§0 checklist, all 12 gotchas + IAP §7 kept); rewrote WINDOWS-PLAYBOOK.md to the
as-built flat layout (.NET 10, TFM-isolation, DPAPI, narrow-width shell
renders, network-race flag); added the `windows-production-gotchas` skill;
added a `## Windows app` CLAUDE.md section + Windows columns in both design
tables; appended DECISIONS 035–039 (anonymous-account deletion, query-not-load,
generator merge guards, randomness-outside-selection, per-store billing
shapes); README tree/step-12 + CONTRIBUTING now name the scaffold. Left: green;
Store assets (7 PNGs) intentionally not generated (per-app branding);
first-Windows-run baselines armed via `-f update_baselines=true` as documented.

**2026-08-24 (second pass) — parity + store-approval robustness.** Found: the
scaffold wave left three lesson families unported — multi-store IAP release
choreography, Play pre-launch/publish traps, and the parity-audit method
lessons. Done: new `docs/store/IAP-RELEASE-CHOREOGRAPHY.md` (financial
paperwork as owner-only critical path, one-review-submission-per-IAP-product /
ship serially, the Ready-to-Submit trap, per-platform License Agreement,
empty-success vs thrown-error, per-store query shapes, real-provisioning-only
purchase verification, the launch-order checklist); store-submission-playbook
gained the IAP section + the internal-track-has-no-pre-launch-report /
Test-Lab-yourself / refused-to-auto-submit / all-or-nothing-submit bullets;
play-cli-submission gained Rules 7–8 (Console stalls, testlab-android.sh);
cross-platform-parity-discipline gained the degenerate-outcome audit pass
(tie/zero/empty/cold-quit), the both-directions stale-⏳ check (false docs vs
false cells), and the failure-class organization for whole-platform-port
audits; tvos-platform-patterns gained the SignInWithAppleButton-in-Form
swallowed-click gotcha; CLAUDE.md table + README tree point at the new doc.
Left: green.

**2026-08-26 — Campaign bootstrap: template → Citizens for LPS toolkit.**
Found: pristine multi-platform template, first commit only; four source
PDFs in `git ignore/` (LPS $10M MLO press release, LRPC minutes + deck
with 2010–2020 ballot history, steering-committee tagline email). Done:
gitignored `git ignore/` + new `private/`; read all sources; ran three
parallel research agents (campaign strategy, social media playbook,
Colorado compliance) → `docs/research/campaign-strategy.md`,
`docs/research/colorado-compliance.md`,
`docs/campaign/SOCIAL-MEDIA-PLAYBOOK.md`; wrote
`docs/campaign/CAMPAIGN-BRIEF.md` (facts + provenance + ⚠️ VERIFY
flags) and `private/STRATEGY.md` (steering-derived targeting, never
committed); appended Decisions 053–057 (web-only, facts-as-data-plane,
compliance-as-architecture, private/public split, tools-teach);
rewrote CLAUDE.md identity, README, PARITY (web-only + feature rows),
manifest. Built web toolkit v1: `js/data.js` facts data plane,
`index.html` 7 views (home/facts/calculator/faq/dates/involved/share),
`css/styles.css` campaign palette (logo-derived green/slate, dark mode,
type ramp), `js/app.js` view system + transparent 3-step tax
calculator (7.05% school rate × 3.5 est. mills, estimate-labeled) +
share kit (story prompts, copyable facts, Web Share API). VERIFIED:
`node --check` clean; DOM-shim smoke test 10/10 assertions (history
table, FAQ, pillars, calculator math $650K→~$160/yr matching research
worked example, estimate labels, countdown, view toggling). NOT yet
verified: real-browser render (no screenshot this session — check
before sharing widely). Key research findings logged: TABOR pro/con
comment deadline ~Sept 18 noon is the highest-leverage unrecoverable
date; Meta ad authorization must start NOW (3–4 week lead); Meta
final-week new-ad blackout ~Oct 27; citizensforlps.org already exists
(co-chairs Amy Clark + Briana McCrumb) — this repo complements it.
Left: green; next actions in Current State.

**2026-08-26 (second pass) — brand alignment with citizensforlps.org + ship
to Pages.** Found: v1 toolkit with placeholder branding and generic footer.
Done: crawled citizensforlps.nationbuilder.com (home, news_and_data, three
budget articles, volunteer, upcoming_events) — captured committee legal name
(Citizens for Littleton Public Schools), registered agent (Lucie Stanish, →
footer disclaimer now complete), co-chairs, PO Box, 5–0 board vote, budget
breakdown (58.5% salaries; central admin <2%; GFOA ×32 years; FTE trend),
real volunteer roles, and the event calendar (postcards/yard signs Sept 12,
lit drops Oct 3–11). Sampled the official logo pixels (#90CA65 green /
#323F49 slate) + theme fonts (Lora/Source Sans Pro) and re-tokenized
styles.css (logo green fails AA for white text → slate CTAs, deep-green
links); header now uses the real logo (light + dark variants copied to
assets/). Added budget-bars section (Facts), events list (Get Involved),
admin-cost FAQ, board-vote + GFOA share facts. VERIFIED: node --check clean;
DOM-shim smoke test 14/14. Pushed to GitHub Pages per user: "the whole point
of having a public repository is the ability to use github pages… as
transparent as possible." Left: green; real-browser check still pending.

**2026-08-26 (evening) — v2: the storytelling toolkit.** Found: v1 live with a
FALSE footer ("Paid for by Citizens for Littleton Public Schools" — the
committee didn't pay for the site), template-y AI design and copy, scope
overlapping citizensforlps.org, and share tools limited to copy/paste. User
directed: never claim untrue things; verify every claim; align look/feel with
the official site; narrow scope to storytelling; social-first tools; no
X/Twitter. Done: Decisions 058–060; full rebuild to 5 views (Start / Your
Story / Share Studio / The Cost / Playbook) in a warm-editorial design (Lora +
Source Sans Pro on warm paper, logo green as highlighter accent, star bullets,
staggered reveal); truthful footer; two research agents → verified share-intent
templates (docs/research/share-intents.md — Nextdoor ShareKit prefill!,
threads.com intent, LinkedIn shareActive, RFC-5724 sms:?body=, Web Share files
for Instagram, Contact Picker Android-only) and a full fact-check audit
(docs/research/fact-check-2026-08-26.md) that CORRECTED the site: GFOA is 31
years not 32 (cflps site's own 32 is unverifiable), $25/$100K is LPS's OWN
official estimate (May 29 letter), 7.05% 2026 school rate VERIFIED, Arapahoe
mails ballots Oct 2 (not "mid-Oct"), 2010–2020 results verified from county
PDFs, dead URLs replaced, "ongoing" not "four years." Data plane now: every
fact carries a sourceId → live-fetched URL; on-page source links everywhere;
sources index in Playbook. New tools: canvas share-card generator (3 sizes,
download + Web Share file path), per-network compose intents, person-to-person
SMS/WhatsApp + Contact Picker, calculator→draft handoff, draft persistence.
OG image (1200×630, PIL + real Lora) + og tags (the only "prefill"
FB/LinkedIn/Nextdoor allow). VERIFIED: node --check clean; DOM smoke 20/20;
headless-Chrome screenshots light+dark, true-375px probe (early clipping was
headless 500px window clamp, not a bug). Left: green; pushed to Pages.

**2026-08-27 — The share studio becomes a guided wizard, tested in real
Chrome.** Found: studio was "a long list of items that don't seem to be
leading anywhere" (user). Done: rebuilt as a four-step flow — 1 Who you are
(voice tiles → prompts that become your first line) · 2 Your words (draft +
optional fact/tips accordions) · 3 A picture (card line auto-seeded from the
draft's first sentence, live canvas preview) · 4 Send it (draft review with
edit link, platform tiles with plain-language roles, per-network guided
panels with numbered micro-steps, sent-state ✓ + encouragement tally).
Folded the separate Your Story view into step 1 (nav is now 4 items); home
CTAs deep-link to wizard steps (data-wstep); calculator's "put this number
in a post" seeds the draft and lands on Send It. Fixed a real UX bug found
by testing: the view-level staggered animation re-ran on step changes with
0.2s delay → blank flash; wizard steps now excluded from the stagger.
VERIFIED IN REAL CHROME (claude-in-chrome): full click-through of all four
steps; prompt → draft seeding; draft persistence across reload; card
auto-seed + live preview; **Nextdoor ShareKit confirmed end-to-end — the
opened tab's composer URL carried the complete story prefilled**; Facebook
copy-then-open flow + sharer.php; sent-state ✓ and tally ("You've taken
your story to 2 places"); calculator→step-4 handoff. Physical-click flakes
during testing were CDP click-delivery races (worked on retry/JS click),
not app bugs. Also verified: 375px wizard layout via iframe probe; DOM
smoke test rewritten for wizard IA, 20/20. Left: green; pushed.

**2026-09-02 — v4: every share goes through, and the district's Sept 1
email lands in the data plane.** Found: v3 wizard live; user asked to
"make sure that every share goes through on the correct platform with as
much persuasive power, storytelling, and direct connection possible" and
shared the district's Sept 1 community email (7 Dollars and Sense forums,
$600K-home example, budget-gap framing). Sources: littletonpublicschools.net
blocks curl (bot challenge) — read the Dollars and Sense page in real Chrome;
it carries the forum schedule verbatim, "$600,000 home → less than $13 per
month", the March 19, 2027 furlough date, the cut breakdown ($1.1M/$2.8M/
$5.4M/$500K), what-yes-buys ($2.5M for 2%, $800K furlough), and **GFOA 32
years** (resolves fact-check claim 8 with an LPS source). Done: data plane —
`forums`, `districtExample`, `placeNames`, four new/updated facts, calculator
opens on the district's $600K example; CAMPAIGN-BRIEF updated. Share engine
rebuilt around Decision 061: `<a href>` targets (no window.open), synchronous
in-gesture clipboard copy, "Didn't open?" fallback line + "Copy my words" on
every panel, per-network limits shown before the click with honest trim,
device-aware order + Messenger (mobile-only), Facebook "open my groups"
secondary, Instagram card-share primary on phones. New: live story
checklist (place · person · ask · under 120 words), "Pass it along" draft
link (`?d=` base64url; desktop→phone, lead→volunteer; earlier draft
recoverable), forum invites on Home + step 1 ("come with me" seeds a
personal invite naming the real time/place; list auto-expires).
`tools/toolkit_smoke.mjs` committed (87 checks: sources resolve, forums
ordered, tax model reproduces the district example, ids present, no X, no
window.open). VERIFIED IN REAL CHROME: forum invite → step 2 with checklist
scored; tile order desktop; Facebook/Nextdoor/SMS anchors + hrefs; Bluesky/
Threads over-limit lines; `?d=` link round-trip on a fresh load with the
"bring it back" notice; **two clipboard failure modes observed and fixed**
(await-then-open blocked by Safari; open-then-async-copy rejects "document
is not focused" in Chrome) — final shape verified with a physical click:
Facebook composer opened with the OG card and ⌘V pasted the exact draft
(user logged in for the test; nothing posted). 375px iframe probe: no
horizontal scroll, checklist + tiles stack cleanly. NOT verified: real
phones (sms:, Messenger scheme, Web Share files, Contact Picker). Left:
green; pushed.

**2026-09-02 (second pass) — photos, personal cards, and an honest
Instagram path.** User: "allow for you to upload a picture instead of just
doing the text shot… adjust the textshot… more personalization (I don't want
all of these to look the same)… check all of the sharing API's. The instagram
one only seems to work via the copy and paste method." Verified live in
Chrome: Threads intent prefills text + link card; wa.me shows text + link;
Facebook composer + paste (earlier today); LinkedIn preserves compose params
through its login redirect (not verified past login); Instagram has no web
intent (re-searched) — the phone share sheet with the PNG is the ceiling. Done:
step 3 rebuilt — source toggle (words on a card / your own photo via
`<input type=file accept=image/*>`, `createImageBitmap` with EXIF orientation,
cover-fit, never uploaded), 5 looks (paper/slate/green/cream/chalkboard), 3
typefaces (Lora/Source Sans/Caveat — Caveat added to the font link for the
card only), placement high/middle/low, 3 sizes with auto-shrink to fit, 4
shapes incl. 4:5 portrait and story safe zones, signature line, photo overlay
shade/panel + crop anchor, "Mix it up" (a new starting point, every control
stays live), choices persist in `ymlo_card`. Instagram panel: phones lead with
"Send the card to Instagram" (share sheet with file + text, caption copied);
desktop gets save-card + copy + instagram.com Create, or hand-off. Web Share
of the card now includes the words (apps that accept text keep them). VERIFIED
IN CHROME: chalkboard + handwritten + signature card at 1080×1350; simulated
JPG upload through the real file input → photo card with shade, white text,
signature, footer; panel overlay; Instagram panel renders with Save-the-card
secondary; smoke test 93/93. NOT verified: real-phone Web Share into
Instagram, HEIC decode on iOS Safari (createImageBitmap handles it there).
Left: green; pushed.

**2026-09-02 (third pass) — claim audit: "get a yard sign."** User: "Where
does it say on the website that you can get a yard sign? Remember, every
single claim and set of written text must be factually accurate for something
that is possible to do or share." Checked citizensforlps.org in Chrome: no
"get a yard sign" anywhere; the Volunteer form has an "I will take a yard
sign" checkbox and the events page lists "Begin Distribute Yard Signs — Sat
Sept 12, 10:00 AM." Hero rewritten to say exactly that with direct links to
/volunteer and /upcoming_events. Same pass: Nextdoor copy softened from
"removes repeat campaigning" to the guideline's own words (local ballot
measures allowed; over-posting not); Arapahoe's own calendar confirms "Oct 2:
ballots begin mailing" (the brief's stale ⚠️ mid-October row corrected, VSPCs
Oct 19 added). CAMPAIGN-BRIEF now lists what the official site lets a person
do, so future copy can only promise those. Left: green; pushed.

**2026-09-02 (fourth pass) — a second set of story stems.** User: "Can you
come up with another set of 'story stems/starters' for each of the 'who you
are' options?" Added 3–4 new stems per voice (parents 7, staff 6, alumni 6,
grown/no kids 6, business 5), same register: one concrete moment, a hint,
no lecture. Facts inside stems are anchored: furlough day is Friday, March
19, 2027 (D&S page); 2% average raise = $2.5M (D&S); 2010/2013/2018/2020 all
passed (Arapahoe results); yard signs = volunteer-form checkbox, out Sept 12
(cflps site). Smoke test now checks every voice has 4+ stems with hints
(128/128). Left: green; pushed.

**2026-09-02 (fifth pass) — voice pass on the playbook and the site.** User:
"take another stab at the Social Media Playbook and the copy on the website to
try and eliminate as many of the 'typical AI' grammar and language… look at my
blog for how I typically structure ideas, thinking, and language." Read five
posts from LearningIsChange (2024–2026): short declarative sentences, fragments
that earn their place, "And" to open a sentence, repetition for rhythm, plain
words, first person, no clever closers. Rewrote SOCIAL-MEDIA-PLAYBOOK.md in
full in that register (and corrected its dates: ballots mail Oct 2, phases
re-cut Sept 1–Oct 1 / Oct 2–26 / Oct 27–Nov 3; forums, yard signs, lit drops,
TABOR deadline placed; X removed; the $25 figure and $600K example now cite
the district). Site copy: ~95 string rewrites across index.html, data.js,
app.js — removed em-dash pivots, "X, not Y" reframes, aphorism closers, and
the tics ("honest," "actually," "real," "lands," "travels," "genuine"). Code
comments and page titles keep their dashes. Smoke 128/128; node --check
clean. Not re-rendered in Chrome (string-only changes). Left: green; pushed.

**2026-09-02 (sixth pass) — the picture travels to step 4.** User: "the
image/picture step doesn't seem to travel through to the 'send it' phase…
you have to save it first." Done: step 4 review shows the card thumbnail
(seeded from the draft even if step 3 was skipped) with a "Send the picture
too" toggle and "change the picture"; every network panel gets a picture
row: phones get "Send the picture to {app}…" (share sheet with the PNG +
words), desktops get "Copy the picture" (ClipboardItem image/png, pasted
into the composer) and "Save the picture"; the native share sheet now carries
the file when the toggle is on. Instagram's one-off download button folded
into the common row. Also hardened drawCard's font-fit loop (a NaN size
scale would loop forever; observed a frozen tab, guarded with `|| 1` and
`!(fontSize > 22)`). VERIFIED IN CHROME: thumbnail renders (JPEG data URL),
Facebook/Instagram panels show the picture row, toggle hides it, no
horizontal issues. NOT VERIFIED: copy-as-image. In driven Chrome
`navigator.clipboard.write()` neither resolves nor rejects (same hang as
readText earlier), so the button now races a 4s timeout and falls back to
"Save it instead." Needs a check in a normal browser and on phones (share
sheet with file). Left: green; pushed.

### 2026-09-29: one-stop-shop week
- **Found:** co-chairs' 9/28 email turns the last four forum tables into
  "one-stop shops" (car painting, yard signs, postcards, lit-drop turfs).
  Ben added Arapahoe HS pickups Sat 10/3 + Sun 10/4, 9:30 a.m.
- **Done:** brief updated (new table, and a ⚠️ asking the co-chairs to confirm
  the weekend offer); new public card `branding/social/one-stop-shop.html` →
  `assets/social/one-stop-shop-*.png` (all four sizes checked by eye);
  private Stories via `make_stories.py`. Then, at Ben's request, the
  private kit was simplified: `private/instagram-launch/POST-THIS.md` (the
  only posting doc) + `by-day/NN .../` folders with numbered files and
  `captions.txt`, both generated by
  `source-files/one-stop-shop/build_days.py` from one list. The old plan and
  guide are in `archive/`; raw media is in `source-files/`.
- **Left:** site copy unchanged (home page still says "Car painting outside
  these too"). Ballot-day creative for 10/2 still not built.

### 2026-10-17: GOTV Reel, "Scariest things around here, ranked"
- **Found:** no Reel since the Oct 10 set. Ben asked for a funny get-out-the-vote Reel built from his Live Photos.
- **Done:** the first cut reused the Oct 10 dogs and mixed premises, and Ben rejected it ("needs to actually make sense"). The rebuild uses one Halloween premise: a ranked list. 5 our yard, 4 a slumped skeleton, 3 the inflatable dino on the stairs, 2 a neighbor's skeleton party, 1 "a ballot still on the counter at 7:01 p.m. on Nov 3". Then the drop box, the buttons with how-to and the deadline, and an end card ("Don't let it haunt you."; Ben dropped the Paid-for line: organic post, not an ad). Built by `private/instagram-launch/source-files/polls-reel/make_polls_reel.py` from `raw/` (exported from Photos). 26 s, silent. Text stays inside the safe bands (asserted). Both house numbers are blurred or cropped. Day 01 Sat Oct 17 in `build_days.py`; past days dropped from POST-THIS.
- **Left:** checked by eye on 1 fps samples only, not on a phone. Ben to OK showing his house front, the kid in the dino costume, and the neighbor's yard.

### 2026-10-22: LPS Memories, Thu-Sun posts from old yearbooks
- **Found:** three throwback Reels done; the research's photo sources were the Littleton Museum (scripted fetch gets a 403, and they need permission anyway) and archive.org yearbook scans.
- **Done:** pulled the 10 Littleton, CO yearbooks from archive.org (most same-name items are other states). First cut (1950s-70s cafeteria/custodian pages, lunch poll, yearbook covers) rejected by Ben: "very unrelated to getting people to vote on 4a." Rebuilt on '80s photos with the 4A bridge on the images. Ben then flagged that Thursday had only a Story; every day now has an IG + FB feed post: Thu teachers carousel (LHS 1984 Mrs. Gaspar + owl, Mr. Qualls; Heritage 1981 lab + library; end card: 4A lifts the wage freeze); Fri Mr. Hardy's 1984 prediction (career readiness); Sat homecoming carousel + ballot-due Story; Sun 1982 Littleton Blvd parade + every yes since 1988. `yearbook-scans/tools/make_memories.py`; days 01-04 in `build_days.py`.
- **Left:** checked by eye at full size, not on a phone. Ben to OK posting yearbook scans (no permission asked).

### 2026-10-26: documentation audit + certification & date resolutions
- **Found:** documentation audit revealed template residue in `CONTRIBUTING.md` and `DEEP_LINKS.md`, missing Profile Frame in `README.md`, outdated placeholders in `PARITY.md` and `DECISIONS.md`, and past-tense dates marked "scheduled" in `CAMPAIGN-BRIEF.md`.
- **Done:**
  - `CONTRIBUTING.md` rewritten for web-only campaign toolkit architecture.
  - `DEEP_LINKS.md` rewritten to document the real `?view=` URL routing and `?d=` draft transport.
  - `README.md` updated with Profile Frame generator.
  - `DECISIONS.md` header normalized to Yes on 4A.
  - `PARITY.md` dated and audit findings recorded.
  - `CAMPAIGN-BRIEF.md` key dates updated (TABOR, forums, meetings, one-stop shops marked done; mail return noted as passed; drop-box emphasis).
  - `js/data.js` updated to verify 3.5 mills in `estimatedMills` and streamline ballot certification note.
  - `SCRATCHPAD.md` Current State brought up to date for the 8-day GOTV sprint.
- **Left:** clean working tree; ready for final push to Nov 3.

### 2026-11-01: Skippy Reel, "Every kid has a bike"
- **Found:** Ben asked for a Yes on 4A video for FB + IG from archivewatch.org/item/6050_Skippy_and_the_3_Rs_01_01_01_03 (a 28-min Prelinger classroom film; no prior Reel scripts in this container, since `private/` doesn't travel).
- **Done:** transcribed the narration (faster-whisper small.en, word timestamps) and cut 7 clips on word gaps so the film's own narrator carries it: a parent's first-day hope, Miss Temple teaching to what Skippy wants, the bike, "Miss Temple's plan really does work," "other teachers... will be there," then the 4A bridge (wage freeze, lifts the freeze; 4A glossed on first use) and the GOTV end card (received by 7 p.m. Tue Nov 3, too late to mail, drop box). Star motif, no lockup, no Paid-for line (organic volunteer post, Decision 058). `private/instagram-launch/source-files/skippy-reel/make_skippy_reel.py` + `render_states.mjs` (Chromium, local Lora/Source Sans, asserts every text block inside its safe band). Outputs: 9x16 + 4x5, -16 LUFS; post copy + alt text in `captions.txt`.
- **Left:** verified by frame samples of all 21 text states and by re-transcribing the final audio, which matches the captions word for word. Not watched on a phone, and the audio was never actually listened to. "1950s" is inferred from the footage; archive.org gives no date.
- **Revision (same day):** Ben: "There is a strong case for parents wanting to send their kids to a good school at the beginning of the movie as well. Make sure to use that part." The opening now runs through "that the classrooms are light and warm," then adds "What time and thought and effort we have put into our public schools" (225.6-231.3 s, headline "Good schools don't happen by accident."). Now 76.9 s. Re-transcribed the new opening and it matches the captions.
- **Rebuild (same day):** Ben: "We are not trying to retell the story from the original movie. We are also not trying to liken things to the 1950s. We are trying to get folks to vote to fund schools in 2026. We are using an old movie to highlight the universality of needing good schools and how we can support our kids in the future." Cut the bike plot, the character names and every "1950s." The narration is now only universal lines: a parent's first-day hope, "what time and thought and effort we have put into our public schools," "some will learn sooner than others, but they will all learn," teachers "needing patience and understanding to help them along," "they will be there waiting to help and guide him." Headlines move from good schools built together and every kid to teachers with time, the wage freeze, and 4A (2% raise, March 19 furlough day). 60.4 s. Re-transcribed: narration matches the captions, and the music-only clips have no speech (a "www.mooji.org" in one pass was a Whisper music hallucination; the VAD pass is clean).
- **Smoothing (same day):** Ben: "There is a very quick cut with the teacher's face towards the end that gets in the way and distracts from the final message. Can you make sure that all cuts are fluid and don't feel abrupt?" Shot detection on the assembled film found a 0.23 s flash of a teacher's profile at the start of the bike end shot (source cut at 1704.15; that clip now starts at 1704.30). Every clip join is now a 0.5 s dissolve centered on the edge, so caption timing is unchanged. Dissolve handles were checked frame by frame, and at the two edges with a stray shot beside them only the safe side borrows frames. The schools line now plays over the table shot (picture 223.90-229.65, narration 225.55-231.30) instead of a 1.3 s shot of a boy sitting down. Music clips crossfade (0.6 s qsin), with the clips laid out on the timeline and mixed (amix normalize=0). No shot under ~1.5 s remains. Re-transcription matches the captions, and the loudness trace shows no jumps at the joins.
- **Storytelling pass (same day):** Ben: "The subject of who is learning and who is teaching does not stay consistent throughout the video. The text should be easy to read and should match the ideas of the audio. The scenes should all build toward the same idea rather than be smashed together because they are somewhat similar." Rebuilt as one arc with fixed roles: the child is always the learner, the teacher always the teacher, and "we" arrive only for the ask. Beats: parent hopes for a good teacher (opening narration); "to know each child better, to know what each needs and how best to help him" (933.6); "More important, he does read..." (1477.4); "Other teachers know this way of teaching... they will be there..." (1677.6; headline "Every grade needs teachers like that. / This year, LPS froze their pay."); "What time and thought and effort we have put into our public schools" ("Good schools take all of us."); "Yes, Skippy, you're really on your way" (4A lifts the freeze); end card. Each headline paraphrases the line under it; the 2%/furlough detail moved to the post copy. Larger type. About a second of breath between beats (measured 0.76-1.04 s). 66.8 s. Verified: the transcript matches the captions, every join is a clean dissolve, no shot is under 2 s, and the type stays inside the safe bands.
- **Freeze named (same day):** Ben: "There is no text that says what 'the freeze' is as there was before." "LPS froze their pay" sits two beats earlier, so a cold viewer met "lifts the freeze" with no referent. Headline is now "4A, the LPS mill levy override, lifts the pay freeze." with the detail line "A 2% average raise. No furlough day." In the 4x5 cut the film moved down 38 px so that fits. Rule: every headline must stand on its own, never leaning on a word from an earlier beat.
- **Second scene (same day):** Ben: "Maybe I just don't like the abrupt 'to know each child better' in the second scene. It doesn't make sense as the next line." The clip opened mid-sentence. It now plays the whole sentence over the same close-up: "Part of Miss Temple's plan is to know each child better, to know what each needs and how best to help him." (931.60-939.50; her shot starts 931.1). Naming the teacher once also fixes who is teaching. 68.75 s. Earlier the same day he flagged that shots and length had changed; framemd5 showed the freeze-fix film track identical to the storytelling pass, and the change (60 to 67 s) was the storytelling pass itself, mostly the added pauses. Lesson: report length changes when delivering.
### 2026-11-04: election night count + celebration set
- **Found:** Clarity shows 4A at 22,338 yes / 18,194 no (55.11%) as of 11:26 p.m. Nov 3, with `chkisfinalupload` false. SOS shows 269,853 Arapahoe ballots received against 198,032 counted, so about 71,800 countywide were still uncounted. Cure deadline Nov 12.
- **Done:** `private/instagram-launch/source-files/victory/make_victory.py` builds the Reel, carousel, photo-filled THANK YOU, results card, wash-your-car post, and Facebook cover. Anything that states a result renders as "ahead" and "passed". POST-THIS and by-day rebuilt for Nov 4-8; past days dropped.
- **Left:** checked by eye on stills and sampled Reel frames, not played through or viewed on a phone. Reels are silent. Ben to confirm the people in the party photos are OK to post, and the co-chairs decide when to call it.
- **Update, same day:** Ben dropped the week-long plan: "a large grouping of posts that I can do today." Rebuilt as one batch of multi-photo montages, one version only: the images say "22,338 neighbors said yes, and counting" and never claim the final result. The ahead/passed versions are gone; only the caption line changes if the co-chairs call it.
- **Privacy catch:** raw postcard photos (IMG_4642, IMG_7986, the postcard pile) showed recipient addresses. All removed from the build; only the kit's blurred versions are used. Earlier Reel drafts sent to Ben contained IMG_4642 and should be discarded.
- **Correction:** IMG_6593 and IMG_6606 were 3D printed sheep, not buttons. Removed from the carousel, Reel, and collage; the slide is now "Buttons." from real button photos.
- **1:56 p.m. upload:** 22,770 yes / 18,559 no (55.09%), 205,898 counted of 269,853 received. Images and Reel re-rendered to 22,770. Feed's final-upload flag is true but the gap remains, so the images still say "and counting."
- **LPS-only estimate (no direct data; county published no precinct file):** 2018's LPS bond was 19.5% of county votes, which implies about 52,000 final 4A votes, so about 79% counted and about 11,000 left. House Districts 41 and 42 are uncontested this year and HD38 has no Republican, so their totals don't compare with 2022.
- **5:26 p.m. upload:** 23,846 yes / 19,429 no (55.10%), 213,866 counted. Images and Reel re-rendered to 23,846. Clarity's final-upload flag is also on for counties still counting (Denver, Boulder, Jefferson), so it doesn't mean done. Statewide scan: 37 school questions, 23 ahead; Jeffco 5A/5B and Douglas 5A trailing as of 5:30 p.m.

### 2026-11-05: celebration set finalized
- **Found:** Ben: the district called it, so treat the status as final. Superintendent's Nov 4 email says "the passage of Ballot Issue 4A"; co-chairs' email says "LPS voters said yes on 4A." Last upload seen: 23,846 yes / 19,429 no at 5:26 p.m. Nov 4.
- **Done:** all images, Reel, and captions moved to "It passed"; the yes count is floored to "more than 23,000" so it stays true. Set is in `by-day/01 It passed - final set/` and `Yes-on-4A-celebration-final.zip`.
- **Left:** nothing posted by Claude. `CAMPAIGN-BRIEF.md` and the site still read as pre-election. Reel not played through or checked on a phone.

### 2026-11-05: template handoff
- **Found:** campaign over; Ben asked to document everything, make the repo reusable, and preserve media without PII or children's faces.
- **Done:** `docs/RUN-IT-AGAIN.md`, `RETROSPECTIVE.md`, `MEDIA-PLAYBOOK.md`, `ELECTION-NIGHT.md`; `tools/campaign/`; README rewrite; Decision 063; outcome note on the site (`CAMPAIGN.outcome`); removed stray `g.html` (a saved Getty page); fixed the stale mills test and LICENSE placeholder. Archive built on `campaign-archive`: 250 files from an allowlist.
- **Verified:** smoke test; metadata absent by parsing file structure; final scan found only the county clerk's public address. Outcome note checked in headless Chrome at 375px.
- **Left:** nothing pushed until Ben approves.
- **Follow-up, same day:** Ben asked whether video sources were saved, then for a sources doc plus any research not yet preserved. Added `docs/campaign/VIDEO-SOURCES.md` and four `docs/research/` files (statewide measures, count delay, Facebook voice, internal strategy). Links checked Nov 5. Left out on purpose: CBS and Toddcast transcripts (third-party content), Heritage transcripts and yearbook text (student names), film dialogue. The Facebook doc drops a street address quoted from an old post.
- **Correction, same day:** Ben: "The yearbook stuff is from the 1990s. Those people aren't students." Added four finished Reels, the yearbook posts, and 17 source pages to `media/throwback/`. Dropped five pages that have or may have handwriting. Raw videos and PDFs stay linked, not copied (six exceed GitHub's 100 MB limit). Decision 063 amended.

### 2026-12-01: lessons upstreamed to UniversalAppTemplate
- **Found:** Ben asked that the video editing and other skills from this repo reach the master template. Every skill here was vendored 2026-08-26 and never edited, so the template's copies were newer. The lessons lived in `docs/campaign/`, this log, the memory files, Decisions 058/061/062/063, and the private per-batch build scripts.
- **Done (in the template, not here):** three skills (`short-video-editing`, `social-post-craft`, `media-privacy-review`), a share-button section in `web-platform-patterns`, a sound-scope note in `social-video-teaser-craft` (the global copy too), `tools/reel_kit.py` + `test_reel_kit.py`, `render_social_cards.py` + an example master, `media_scan.swift`, `photos_export.applescript`, and a PROVENANCE entry listing what stays here on purpose.
- **Left:** template changes uncommitted until Ben approves. Nothing in this repo changed except this entry.
- **Later:** the template changes were merged and pushed ("Upstream Yes on 4A" 57ed77b1, merged 66585c9e). On 2026-12-03 the template's new `review-demo-video` skill came here too.
