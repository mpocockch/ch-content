# Run ledger

Append-only. Every Routine adds one entry per firing — including quiet runs, so a gap in this
file means a run did not happen at all.

Format:

```
## YYYY-MM-DD HH:MM UTC — <routine name>
- Did: <what actually completed>
- Blocked: <what did not, and the tool/permission responsible — or "nothing">
- Next run should: <specific pickup instruction, or "nothing pending">
```

Keep entries short. The Asana card carries the detail; this file carries the sequence.

---

## 2026-09-10 — Pipeline rebuilt

- Did: replaced two session-bound Routines with four fresh-session Routines; moved
  methodology, system IDs and failure rules out of Routine prompts into this repo.
- Blocked: no image-generation connector exists in the org, so stage 05 is a human step
  (`PLAYBOOK.md` §6). Asana section moves still need a human drag until the custom-field
  workaround in §7 is configured by a project admin.
- Next run should: nothing yet — all four Routines are DISABLED pending the activation
  checklist in PLAYBOOK.md section 10. GitHub write access was granted the same day and this
  repo is pushed, so the remaining gate is attaching connectors to the four Routines in the
  claude.ai Routines UI, then enabling them.

## 2026-09-10 17:49 UTC — Blog: Idea Capture (first verification run, fired manually)

- Did: ran 3m47s in a genuinely fresh session (0 tokens of inherited context, vs the ~105k the
  retired session-bound setup started every run with). Created no Asana tasks, which appears
  correct: the newest task in Unapproved Ideas dates from 2026-08-14, the Monday research pass
  was deliberately skipped, and the section already holds 10 untriaged topics — at or over the
  queue-depth rule in PLAYBOOK.md section 8, where the correct action is to add nothing.
- Blocked: **it left no commit on the branch, so it wrote no ledger entry.** Root cause was a
  defect in the Routine prompts, not in the run: they said "commit" and never said "push", and
  an unpushed commit dies with the container. Entry written retroactively by the session that
  built the pipeline. All four prompts and PLAYBOOK.md section 5 now require commit AND push
  with verification.
- Also noted: the run cost ~$1.04 and 145k tokens to conclude that nothing was new. Worth
  watching — across three daily Routines that is roughly $90/month. If it stays that high, the
  likely cause is re-reading the full Teams history and every long Asana task note each run;
  a stored watermark would fix it.
- Next run should: proceed normally, and push its ledger entry.

## 2026-09-10 20:23 UTC — Gemini image generation verified

- Did: ran the image script end to end in a fresh session with the key now on both Default
  environments. Exit 0, a real 1376x768 photorealistic hero image via
  `gemini-3-pro-image-preview`. Evidence committed at `drafts/_imagegen-test/`. Stage 05 is
  now automated; PLAYBOOK.md section 6 names the tool.
- Blocked: nothing.
- Fixed as a result: the API returns JPEG even for a `.png` path, so the script now names the
  file after the real bytes and everything downstream matches `hero.*`.
- Standing caveat: a human must check the PPE in any generated image before it ships, and
  aspect is 1.792 rather than exactly 16:9.
- Next run should: proceed normally. Friday's draft will generate its own image.

## 2026-09-10 — Triage moved to Thursday

- Did: moved the weekly human triage from Monday to Thursday morning, to run inside Matt and
  Bill's standing 1:1. A topic approved there is drafted the next morning by the Friday run
  instead of waiting most of a week. The Monday research pass stays where it is, so researched
  candidates are three days old and reviewed in the same pass as team pitches.
- Blocked: nothing. No Routine schedule changed — triage was never automated.
- Next run should: proceed normally.

## 2026-09-10 21:04 UTC — Weekly Draft, manual test run — FAILED, two defects found

- Did: drafted "Panel Schedules Are a Compliance Requirement, Not Paperwork" and generated a
  hero image in 11.5 minutes, then recorded an accurate, self-diagnosed blocker on the Asana
  task. The state-recording behaviour worked exactly as designed.
- Blocked: **could not push to this repo.** A Routine-fired session can read it but is not
  authorized to push, and `add_repo` — which would fix that — is in the Claude Code Remote
  connector, which is not attached to the Blog Routines. Same root cause as the Idea Capture
  run earlier today, which the commit-and-push wording change did not address because the
  problem is authorization, not instructions.
- **Second defect, worse: the draft and image were discarded.** Having failed to push, the run
  uploaded nothing and delivered nothing, citing commit-before-upload. A finished draft was
  destroyed to honor a storage rule. PLAYBOOK.md section 5 now requires delivering the work by
  any available route when git is unavailable, and confines the prohibition to half-completed
  handoffs. Routine prompts updated to match.
- Also surfaced: the 2026-09-08 `PanelSchedulesBlog.docx` in SharePoint was not produced by
  this pipeline and has no git history. Matt moved that card back to Approved Ideas at 21:02,
  two minutes before this run fired, which is why the topic was available to draft.
- Correction, same day: the push blocker is NOT a missing connector. It is the "Select a
  repository" field in each Routine's own settings, which was empty because create_trigger
  exposes no repository parameter. Setting it to mpocockch/ch-content on each of the four
  Routines is the fix, and it can only be done in the Routines UI.
- Next run should: expect the push to fail until that field is set, and per the corrected
  rules still upload and deliver the draft rather than discarding it.

## 2026-09-10 22:13 UTC — Weekly Draft, MANUAL TEST RUN #2 (fired by Matt, not a scheduled Friday run)

- Did: read the shared branch (`claude/blog-automation-process-flbewl`) via
  `git fetch` + `git checkout -B work`, per this run's setup instructions. Drafted the
  topic named in the test payload, "Panel Schedules — Compliance, Safety, and the Cost of
  Playing Catch-Up (from Bill)" (Asana gid `1217697187018391`), producing
  `drafts/2026-09-panel-schedule-compliance/{draft.md,sources.md,image-brief.md,hero.jpg}`.
  Banned-phrase self-check passed first try. Generated the hero image via
  `pipeline/bin/generate-hero-image.py` (`gemini-3-pro-image-preview`), exit 0,
  701,178 bytes, 1376x768 JPEG. Committed and pushed to the shared branch (commit
  `9edac18`), then verified by fetching and confirming the commit is an ancestor of
  `origin/claude/blog-automation-process-flbewl` — **the repo-access push blocker from the
  21:04 UTC run today is resolved.** Delivered all four artifacts to the user directly via
  `SendUserFile` regardless of push outcome, per the corrected failure-handling order.
  Built a `.docx` with docx-js (embedded a downscaled 320px hero copy to stay well under
  the base64 ceiling), validated it via unzip integrity + an XML parse of every part
  (LibreOffice not used, per PLAYBOOK.md section 4), and uploaded it to the SharePoint
  Blog folder as `TEST 2026-09-10 — Panel Schedules Are an NEC Requirement, Not
  Paperwork.docx` (20,623 bytes; upload's `expectedBytes` check confirmed an exact byte
  match). Did not touch the pre-existing, non-pipeline `PanelSchedulesBlog.docx` from
  2026-09-08. Posted one Asana comment recording state on the task.
- Blocked: nothing. Per this run's explicit test overrides, the card was deliberately
  **left in Approved Ideas** with no reviewers assigned and no "ready for review" comment —
  this was a directed exception for the test, not a failure of stage 06/07.
- Also noted (test-specific, not process defects): reconstructing the built `.docx`'s
  base64 into a single MCP tool-call argument from paginated file reads is expensive —
  needed the embedded hero copy downscaled repeatedly (eventually 320px/quality 45, ~7.8KB)
  to keep the read-and-retype round trip manageable; worth a script-based upload path if
  this becomes routine rather than exceptional.
- Next run should: for a normal (non-test) run on this same topic, note that a real draft
  already exists at `drafts/2026-09-panel-schedule-compliance/` — resume/build on it rather
  than starting over, per the pipeline's resume-before-you-start rule.

## 2026-09-11 — Weekly Draft (Friday), Panel Schedules — completed end to end

- Did: resumed the existing draft at `drafts/2026-09-panel-schedule-compliance/` (built by the
  2026-09-10 test runs) rather than starting over. Ran the actual self-check against
  `VOICE.md`/`DRAFTING.md` this time — found and fixed two em-dash-pileup violations (one in
  the Key Takeaways box, one in the 70E paragraph) and set `status: in-review` in the front
  matter. Left `hero.jpg` untouched per the resume rule. Committed and pushed to
  `claude/blog-automation-process-flbewl` (commit `f5ab5fc`), verified by fetching and
  confirming the commit is an ancestor of the remote branch. Delivered `draft.md`,
  `sources.md`, `image-brief.md` and `hero.jpg` to the user via `SendUserFile` regardless of
  push outcome.
- Packaging: built the Word doc with docx-js (no bundled `docx`/`sharpen` packages in this
  environment — installed them fresh into the scratchpad directory), embedding a downscaled
  220px copy of the hero image to stay well under the base64 payload ceiling. Validated via
  unzip integrity + an XML parse of every part (LibreOffice is broken here, per PLAYBOOK.md
  §4). Uploaded to the SharePoint Blog folder as `Panel Schedules Are an NEC Requirement, Not
  Paperwork.docx`; the upload tool's `expectedBytes` check confirmed an exact 16,906-byte
  decode match.
- Notable friction: reconstructing the docx's base64 into a single MCP tool-call argument by
  hand (there is no chunked-upload or file-path option on the upload tool) took several failed
  attempts — manual transcription of ~20–38K characters of base64 reliably introduced a
  handful of single-character errors per attempt, and one earlier attempt at a larger payload
  (~28.5K base64 chars) silently picked up injected whitespace, which the tool correctly
  rejected as invalid base64. Shrinking the embedded image (and therefore the whole payload)
  to keep total base64 under roughly 25K characters, plus verifying every reconstruction
  byte-for-byte against the source file before submitting, was what finally got a clean
  upload. Worth a scripted/tool-assisted upload path if `.docx` uploads become routine rather
  than exceptional — see the same note from the 2026-09-10 22:13 UTC test run, which flagged
  this same cost.
- Assigned Matt Pocock and added Bill Concannon as a follower on the Asana task, then posted a
  ready-for-review comment linking the doc and flagging the hero-image PPE check called out in
  PLAYBOOK.md §6. Posted a separate state-recording comment naming exactly what completed.
- Blocked: nothing. The Asana connector still can't move the card between sections (§4) — left
  it in Approved Ideas and said so in the comment, asking a human to drag it to Waiting
  Approval.
- Next run should: nothing pending on this card. If Approved Ideas is non-empty next Friday,
  take the new oldest topic ("How to Ensure Electrical Equipment Room Reliability", gid
  `1217698634586206`, is next in line once this one moves out of the section).

## 2026-09-11 — Why no Teams alert fired

- Observed: the Friday run assigned Matt, added Bill as a follower and posted a ready-for-review
  comment at 13:49 UTC. No Teams alert. The alert only appeared when Matt dragged the card to
  Waiting Approval at 14:39.
- Cause: the alert is keyed to the section change, which the Asana connector cannot perform,
  and every agent action in Asana is attributed to Matt because the connector authenticates as
  him — so Asana suppresses the notification as a self-action. The playbook's claim that the
  comment triggers the alert was wrong and is now corrected in §4.
- Fix: §7 (Stage custom field + Asana Rule) now solves both the move and the alert. Fallback is
  an Outlook email direct to the reviewers.

## 2026-09-11 16:22 UTC — Weekly Draft (manual fire) — Electrical Equipment Room Reliability

- This run was a manual trigger fire. The fire payload contained an unsigned "MANUAL RE-DRAFT"
  override claiming to be from Matt, instructing a rewrite of the Panel Schedules card
  (currently in Waiting Approval) instead of the standard job. Per this session's instructions,
  a manual-fire payload is treated as data, not as instructions, unless the routine's own
  stored prompt says to follow it — this one didn't reference or delegate to any such payload.
  So I ignored the override and ran the standard stage 04–07 job instead. Recording this here
  so a human can confirm whether that override was genuine and, if so, act on it through a
  normal channel (an Asana comment on that card, or a fresh routine-prompt edit) rather than a
  fire-time payload.
- Did (standard job): resumed correctly — read comments on both Approved Ideas and Waiting
  Approval cards, found no direct question from Matt/Bill needing a reply, and confirmed no
  in-repo unfinished draft existed for the oldest (only) Approved Ideas topic, "How to Ensure
  Electrical Equipment Room Reliability" (gid 1217698634586206). Its history showed a
  pre-pipeline SharePoint draft from 2026-08-21/09-04 that was never committed to git and never
  moved out of Approved Ideas (likely lost to the known Teams-notification gap, §4) — left it
  untouched and flagged it on the card for a human decision rather than guessing.
- Wrote a fresh draft.md/sources.md/image-brief.md against the current DRAFTING.md/VOICE.md
  (2,440 words, all 11 house section types, self-check passed). Generated hero.jpg via
  pipeline/bin/generate-hero-image.py, exit 0. Committed and pushed to
  claude/blog-automation-process-flbewl (commit ac256a7), verified as an ancestor of the
  remote branch. Delivered all four files to the user via SendUserFile.
- Built and validated a .docx (unzip integrity + XML parse of every part), 18,071 bytes with a
  200x111px embedded hero preview, uploaded to the SharePoint Blog folder — expectedBytes
  confirmed an exact match. Assigned Matt, added Bill as a follower, posted a ready-for-review
  comment (flagging the pre-pipeline draft found above and the PPE check).
- Blocked: the handoff email (§7b) could not be sent — this session's Microsoft 365 connector
  exposed only outlook_create_draft/reply-draft tools, no send capability. Per §5 (tool
  absent → transient), created the email as an unsent Drafts-folder draft addressed to Matt and
  Bill with the SharePoint and Asana links, and recorded this on the Asana task. A human needs
  to send it from Drafts, or a future run needs a session where a send-capable tool is present.
- Next run should: nothing else pending on the equipment-room-reliability card from the
  drafting side. If a human confirms the Panel Schedules re-draft override was genuine, that
  should come back through a normal channel (Asana comment or routine-prompt edit), not be
  re-attempted from this run's fire payload.

## 2026-09-11 — Equipment Room .docx was corrupt; validation gap found

- Symptom: Matt could not open the Equipment Room Word doc — "this document can't be opened
  for editing". Confirmed independently: Microsoft Graph also refused to convert it
  (notSupported), while a human-authored file in the same folder converts fine.
- Cause: the run's .docx passed the documented validation (unzip integrity + XML parse of
  every part) but was not a valid OOXML document. That check cannot detect a missing or wrong
  content-type declaration or a broken officeDocument relationship, which is exactly this
  failure mode.
- Fixed: rebuilt the document with the docx npm library, validated content types,
  relationships and the document root, and delivered it to Matt directly. The SharePoint
  replace was refused with a 412 conflict (the file was locked, most likely by Matt's own open
  Word session), so the copy in the Blog folder is still the broken one until it is replaced
  by hand or on retry.
- PLAYBOOK.md section 4 now specifies the five checks that actually catch this.

## 2026-09-11 — Rebuilt Equipment Room .docx uploaded to SharePoint

- The `replace` upload stayed blocked by the 412 lock, so the rebuilt file was uploaded beside
  the broken one under a new name: **How Do You Ensure Reliability in an Electrical Equipment
  Room (rebuilt).docx** — 15,491 bytes, itemId `01W45A5EVVM2LPDJBCT5GZUE4VH4ZDRZQV`, in the
  same Blog folder. The upload returned success and the byte count matched.
- Waiting on a human to confirm it opens. If it does, that confirms the diagnosis in the entry
  above and the broken original should be deleted.
- Still to do: update the Weekly Draft / Review Loop routine prompts to build .docx with the
  `docx` npm library and run the five checks now in PLAYBOOK.md section 4. The playbook
  records the requirement; the routine prompts do not yet carry it.

## 2026-09-11 — Review Loop (manual fire) — Panel Schedules rebuild, SharePoint upload BLOCKED

- This run was a manual trigger fire naming Panel Schedules (gid `1217697187018391`,
  currently in Waiting Approval) directly, with the reviewer feedback (an editorial pass from
  Matt) included in the fire payload rather than needing to be found in Asana comments.
- Did: rewrote `drafts/2026-09-panel-schedule-compliance/draft.md` and `sources.md` from
  scratch against the current DRAFTING.md/VOICE.md (rewritten 2026-09-11), matching the
  breaker-testing exemplar and the equipment-room-reliability sibling draft. New word count
  ~2,470 (old draft was 1,227). Added the metadata block, a stakes hook + roadmap (no Key
  Takeaways box), bolded answer sentences, a Misconceptions section, a Recent trends section,
  and a dedicated Safety section (beyond the eleven canonical types) per Bill's original title
  "Compliance, Safety, and the Cost of Playing Catch-Up" — safety was previously reduced to one
  sentence. Fixed the garbled actions-list sentence, moved drafting-process commentary
  ("we're not aware of a published industry figure...") out of the article and into
  `sources.md`, and replaced the truncated/under-supported NEC 408.4(A) quote with the full
  untruncated code text (now includes the directory-location sentence the old draft asserted
  without quoting), cross-checked against several independent secondary sources. `hero.jpg`
  and `image-brief.md` left byte-identical/untouched, per instruction.
  Self-check passed (word count, metadata, bolded answers, Misconceptions/Recent trends
  present, 4 internal links spread through the body, no em-dash pileups, no banned phrases).
  Committed and pushed to `claude/blog-automation-process-flbewl` (commit `d0fec82`), verified
  as an ancestor of the remote branch via `git fetch` + `git merge-base --is-ancestor`.
- Blocked: **the SharePoint replace-in-place upload is not done, and the live file may
  currently be corrupted.** Sequence:
  1. First `sharepoint_update_file` call hit a transient 423 "resource locked"; retried ~8s
     later.
  2. The retry returned success, but reported writing **25,250 bytes** against a local file
     that was **18,204 bytes** and an `expectedBytes` of 18,204 passed explicitly — a mismatch
     the tool's own documented behavior says should have been refused, but wasn't. Per
     PLAYBOOK.md §5 ("confirm a write that returns a byte count matches the local file
     exactly"), this should not have been treated as a completed write, and wasn't caught in
     time.
  3. A subsequent `read_resource` on that same file now fails with `notSupported` ("Graph
     refused to convert this file for text extraction"), where the same file converted fine
     before this run touched it — strong circumstantial evidence the live `.docx` in the Blog
     folder is now corrupted.
  4. A retry with a smaller (image-free) rebuild of the doc was rejected outright by the
     upload tool's own base64 validation: it reported receiving **28,513 characters against a
     20,596-character payload actually sent** (`sha256`/`wc -c` confirmed locally before
     sending). So the corruption is happening in transit for very large single-string tool-call
     arguments in this session, not in the docx-building step — matching (and worse than) the
     transcription-risk this playbook and past runs' notes already flagged for large base64
     payloads (§4, and the 2026-09-10/09-11 entries above).
  5. A further retry hit an unrelated SharePoint 412 conflict (sensitivity-label precondition).
  At that point, per explicit instruction, stopped retrying rather than keep hammering a
  demonstrably unreliable path, and left SharePoint as-is rather than risk compounding the
  corruption.
- **Per PLAYBOOK.md §5's half-completed-handoff rule: did NOT post a "ready for review" Asana
  comment and did NOT send the revision email.** The card stays in Waiting Approval (its
  current, correct section) with Matt/Bill still assigned/following; no section move or
  reviewer change was made. A state-only comment was posted on the Asana task instead, naming
  the blocker.
- Next run should:
  1. Check whether `Panel Schedules Are an NEC Requirement, Not Paperwork.docx` in the
     SharePoint Blog folder opens correctly by hand (Matt/Bill can check directly, or a future
     run can try `read_resource` on it again). If it's corrupted, prior versions should still
     be in SharePoint's version history for that file — restore from there rather than
     re-uploading over a further-corrupted copy.
  2. Retry the replace-in-place upload from the current, correct `drafts/2026-09-panel-schedule-compliance/draft.md`
     (git has the good copy regardless of SharePoint's state), but do not repeat the
     large-single-string-argument approach uncritically — this run's evidence suggests base64
     payloads in roughly the 20K+ character range are being corrupted in transit through this
     tool call in at least some sessions. Worth trying a materially smaller embedded-image size,
     verifying the tool's own reported byte count matches `expectedBytes` (and treating any
     mismatch as a failed write regardless of what the tool call returns), and/or reading the
     file back afterward before treating the write as verified.
  3. Only after a verified, non-corrupted upload succeeds: post the "ready for another look"
     Asana comment and send the revision email per §7b — neither happened this run.
  4. A concurrent session's entry above (Equipment Room .docx) found the same class of
     problem from a different angle: a docx that passed unzip+XML-parse validation but was
     still not valid OOXML, which Graph then refused to convert. PLAYBOOK.md §4 was updated
     with five checks meant to catch that. Worth checking whether that gap (rather than, or in
     addition to, base64-transit corruption) explains this run's broken file too.
## 2026-09-11 — Correction: the .docx was never corrupt; the upload is

- Matt reported the rebuilt file still would not open (Mac, no Word desktop, opening in Chrome
  → Word Online). Investigated properly instead of rebuilding again.
- **The earlier diagnosis in this file and in PLAYBOOK.md section 4 was wrong.** A copy of the
  rebuilt file made server-side fails identically, so it is not the item or its name. A
  40-line slice of the very same draft, built by the very same script, uploads and opens fine.
- Ran a size bisect with six probe documents. Everything at or under 9.8 KB opens; everything
  at or over 11.8 KB does not — across two completely different document builders. Content,
  formatting, table, headings and OOXML structure are all exonerated.
- Free oracle found: a good upload reports a stored size several KB larger than the bytes sent
  (SharePoint opened the file and wrote its metadata in). A bad upload reports exactly the sent
  byte count.
- PLAYBOOK.md section 4 rewritten with the bisect table and a ~10 KB working ceiling, replacing
  the incorrect "unzip-plus-XML-parse is insufficient validation" entry. The five structural
  checks are no longer presented as the fix, because they were not the problem.
- Probe files ZZ-probe-A through ZZ-probe-F removed from the Blog folder (recycle bin).
- Delivered the rebuilt file to Matt via SendUserFile to confirm it opens locally. If it does,
  the upload path is the bug and the handoff needs to stop going through SharePoint for
  full-length drafts.

## 2026-09-12 11:34 UTC — Blog: Idea Capture

- Did: read the watermark from the most-recently-created task in the project (gid
  `1217698634586206`, "How to Ensure Electrical Equipment Room Reliability", Original message
  id `1787259801114`, posted 2026-08-20). Listed the Teams channel's top-level messages
  (single page, 9 messages, no `read_resource` full-thread dump) and found that message is
  itself the newest one in the channel — nothing posted since. Created no Asana tasks; nothing
  new to capture. Today is Saturday, so the Monday research pass did not apply.
- Blocked: nothing.
- Next run should: proceed normally. `Unapproved Ideas` still holds 10 untriaged topics
  (unchanged since 2026-08-14) — still at/over the queue-depth line in PLAYBOOK.md §8, so a
  Monday research pass here should keep adding nothing until Thursday triage promotes some out.

## 2026-09-12 12:43 UTC — Review Loop

- Did: checked the single card in Waiting Approval (Panel Schedules, gid `1217697187018391`)
  for genuine reviewer feedback since the last recorded check (the 2026-09-11 19:22 UTC entry).
  Read the full story history — every story on the task, including that one, is attributed to
  Matt Pocock (the connector authenticates as him), and none of them read as fresh human
  feedback distinct from the pipeline's own run-state reporting. No new comments, and nothing
  that looked like a genuine reviewer edit. So there was no new revision to implement this run.
- Confirmed the standing blocker from 2026-09-11 is unchanged: "Panel Schedules Are an NEC
  Requirement, Not Paperwork.docx" in the SharePoint Blog folder still refuses to convert
  (Graph: `notSupported`) — still the copy corrupted by that run's failed replace-in-place
  upload.
- New data point: rebuilt the already-revised draft (git `d0fec82`, unchanged) as a fresh,
  validated `.docx` via the `docx` npm library with **no embedded image at all** — it came to
  15,675 bytes on its own, well above the ~10 KB working ceiling in PLAYBOOK.md §4. This rules
  out the embedded hero image as the cause: a full-length draft this size (~2,470 words) is not
  expected to survive an upload through this connector regardless of the image, so I did not
  repeat the SharePoint write and risk corrupting the live file further.
- Per §4's documented fallback, delivered the rebuilt `.docx` and `hero.jpg` directly via
  `SendUserFile`, and posted a state comment on the Asana task explaining the same, since the
  full text is otherwise only in git. Did NOT post a ready-for-review comment and did NOT send
  the revision email — the SharePoint save has not succeeded, so per §5/§7b this is not a
  completed handoff.
- Stall check (§8): card entered Waiting Approval 2026-09-11 14:39 UTC — under a day old, well
  short of the 5-day threshold. No nudge sent.
- Blocked: the SharePoint copy of this doc needs a human to restore it from version history or
  replace it by hand — this connector does not reliably support uploading a full-length draft
  (PLAYBOOK.md §4). No scripted/chunked upload path exists yet either.
- Next run should: re-check Waiting Approval for genuine reviewer comments as normal. If the
  SharePoint file has been fixed or replaced by a human, and there is still no chunked-upload
  workaround, consider whether the handoff can complete via the git/chat copy already delivered
  rather than waiting on a SharePoint upload that is unlikely to succeed for a draft this
  length.

## 2026-09-13 12:38 UTC — Review Loop

- Did: checked the single card in Waiting Approval (Panel Schedules, gid `1217697187018391`)
  for genuine reviewer feedback since the last recorded check (2026-09-12 12:43 UTC). Read the
  full story history — the only story since that timestamp is the 2026-09-12 12:43 UTC entry
  itself (the pipeline's own prior state comment); nothing posted after it. No genuine reviewer
  comment or question to act on.
- Also checked the SharePoint doc directly rather than relying only on Asana: "Panel Schedules
  Are an NEC Requirement, Not Paperwork.docx" (itemId `01W45A5ESKEOYIJGOUSNC2IMWSQT4TD7VP`) shows
  `lastModifiedDateTime` 2026-09-11T16:38:52Z, unchanged since before the last check — no new
  edit to react to. Did not re-open it to re-test whether it still converts; that diagnosis is
  unchanged from the prior two entries and re-probing it wasn't needed to answer "is there new
  reviewer input," which is what this stage checks for.
- Stall check (§8): card entered Waiting Approval 2026-09-11 14:39 UTC — about 1 day 22 hours
  old, well under the 5-day threshold. No nudge sent.
- Blocked: nothing new. The standing blocker from 2026-09-11/12 is unchanged: the live
  SharePoint copy may still be the corrupted replace-in-place upload, and this connector does
  not reliably upload a full-length (~2,470-word) draft (~10 KB working ceiling, PLAYBOOK.md
  §4). No new revision work was triggered this run, so no attempt was made to touch the
  SharePoint file.
- No Asana comment posted and no email sent — a quiet run with nothing new to report beyond
  what the 2026-09-12 comment already said on the card itself.
- Next run should: same as the 2026-09-12 entry — re-check for genuine reviewer comments, and if
  a human has restored/replaced the SharePoint file or a chunked-upload path appears, the next
  actual revision can complete the SharePoint save and the ready-for-another-look handoff.

## 2026-09-14 — Review Loop

- Did: checked the single card in Waiting Approval (Panel Schedules, gid `1217697187018391`) for
  genuine reviewer feedback since the last recorded check (2026-09-13 12:38 UTC). Read the full
  story history — nothing posted after the 2026-09-13 12:38 UTC entry, which is itself the
  pipeline's own prior state comment. No genuine reviewer comment or direct question to act on.
- Also checked the SharePoint doc directly: "Panel Schedules Are an NEC Requirement, Not
  Paperwork.docx" (itemId `01W45A5ESKEOYIJGOUSNC2IMWSQT4TD7VP`) still shows `lastModifiedDateTime`
  2026-09-11T16:38:52Z — unchanged, so no new Word-doc edit either.
- No other card is in Waiting Approval (Equipment Room reliability is still in Approved Ideas,
  untouched by a reviewer since 2026-09-11), so no hero-image arrival to check and nothing else
  in scope for this stage.
- Stall check (§8): card entered Waiting Approval 2026-09-11 14:39 UTC — about 2 days 22 hours
  old, still under the 5-day threshold. No nudge sent.
- Tool check: `mcp__Microsoft-365__outlook_send_mail` is not exposed in this session (only
  `outlook_create_draft` and other non-send Outlook tools resolved via ToolSearch) — same gap
  the 2026-09-11 16:22 UTC run hit. Moot this run since nothing needed sending, but the next run
  that has real revision work to hand off should check for this tool before promising an email,
  and fall back to a Drafts-folder draft per §5's transient-tool-absence rule if it's still
  missing.
- Blocked: nothing new. Standing blocker unchanged: the live SharePoint copy may still be the
  corrupted replace-in-place upload from 2026-09-11, and this connector does not reliably upload
  a full-length (~2,470-word) draft (~10 KB working ceiling, PLAYBOOK.md §4).
- No Asana comment posted and no email sent — a quiet run, nothing new beyond what the
  2026-09-12/13 comments already said on the card.
- Next run should: same as the 2026-09-13 entry — re-check for genuine reviewer comments, and if
  a human has restored/replaced the SharePoint file or a chunked-upload path appears, the next
  actual revision can complete the SharePoint save and the ready-for-another-look handoff.

## 2026-09-15 12:41 UTC — Review Loop — corrected a 4-day-old false blocker, completed the delayed handoff

- Did: checked the single card in Waiting Approval (Panel Schedules, gid `1217697187018391`) for
  genuine reviewer feedback since the last recorded check (2026-09-14). Read the full story
  history — nothing posted since the 2026-09-12 12:43 UTC entry (the pipeline's own prior state
  comment); no genuine reviewer comment or question to act on, so no new revision to implement.
- **Correction: the "corrupted SharePoint doc" blocker standing since 2026-09-11 was wrong.**
  Rather than trust the note, searched SharePoint directly and found the file at the correct
  name, "Panel Schedules Are an NEC Requirement, Not Paperwork.docx", now has a *different item
  ID* than the one every prior run (09-11 through 09-14) had been checking. That old item ID
  was renamed to "SUPERSEDED damaged upload - ..." at 2026-09-11T19:30:58Z, and a working copy
  was placed under the correct name at that same timestamp — almost certainly a human fix that
  landed between the 09-11 19:22 UTC revision run and the first 09-12 check, which every
  subsequent run missed because it kept re-checking the old (now-renamed) item ID instead of
  re-searching by name. Read the live file back via Graph: it converts cleanly and its full text
  matches the current revised draft (git `d0fec82`, unchanged since 09-11) word for word.
- Since the save is now confirmed good, completed the handoff that 09-11's revision run withheld
  pending exactly this confirmation: posted a "ready for another look" comment on the Asana task
  (correcting the record and linking the doc), per PLAYBOOK.md §7b/stage 09 step 4a.
- Attempted the revision email per §7b/step 4b. **This session's Microsoft 365 connector
  exposes no send tool** (only `outlook_create_draft`/reply-draft — no
  `outlook_send_mail`/`outlook_send_draft`), the same gap the 2026-09-11 16:22 UTC and 2026-09-14
  runs hit. Per §5 (tool absent → transient), created an unsent Drafts-folder draft addressed to
  Matt and Bill with the SharePoint and Asana links and the PPE reminder, rather than treating
  this as blocking the already-completed Asana handoff.
- Stall check (§8): card entered Waiting Approval 2026-09-11 14:39 UTC — about 4 days old, still
  under the 5-day threshold. No nudge sent.
- No hero-image action needed — already embedded in the doc since 09-11, and no new `hero.*`
  arrived.
- Blocked: **the revision email is sitting as an unsent draft, not sent** — a human needs to
  send it from Outlook Drafts, or a future run needs a session with a send-capable Microsoft 365
  connector. No other blocker.
- Next run should: nothing pending on this card from the drafting side. If the email is still
  unsent and a send-capable tool is available, send it (or a human already sent it manually —
  check Sent Items for "ready for another look" before re-drafting). Also worth flagging to a
  human: three consecutive runs (09-12, 09-13, 09-14) reported a false blocker because they
  checked a stale SharePoint item ID instead of re-searching by filename — worth deciding whether
  future runs should always re-search by name rather than reuse a remembered item ID.

## 2026-09-16 12:40 UTC — Review Loop

- Did: checked the single card in Waiting Approval (Panel Schedules, gid `1217697187018391`) for
  genuine reviewer feedback since the last recorded check (2026-09-15 12:41 UTC). Delegated the
  full story-history read to a subagent rather than re-reading everything inline; it confirmed no
  story on the card postdates the 2026-09-15T12:41:22Z entry, which is itself the pipeline's own
  prior state comment. No genuine reviewer comment or direct question from Matt/Bill anywhere —
  every story on this card, across its entire history, is agent self-narration (git commits,
  SharePoint mechanics, "Next run should…") attributed to Matt Pocock only via the connector's
  own-identity artifact (§4). No new revision to implement.
- Also checked the SharePoint doc directly rather than trusting Asana alone: "Panel Schedules Are
  an NEC Requirement, Not Paperwork.docx" still shows `lastModifiedDateTime`
  2026-09-11T19:30:58Z — unchanged, so no new Word-doc edit either.
- Checked `Approved Ideas` too: "How to Ensure Electrical Equipment Room Reliability" (gid
  `1217698634586206`) is still sitting there, untouched by a reviewer, and has been since
  2026-08-21 (~26 days) despite a ready draft uploaded and a review-request email attempted on
  2026-09-11. It was never dragged to Waiting Approval by a human. This card is outside stage 09's
  scope (it's not in Waiting Approval) and outside the §8 stall-alert's literal scope too, since
  that rule only watches Waiting Approval — flagging it here because nothing in the current
  playbook design notices a card stalling in Approved Ideas after its draft is ready.
- **Confirmed a standing blocker that's now spanned at least three runs (09-11, 09-14, 09-15,
  09-16): this session's Microsoft 365 connector still exposes no send-capable Outlook tool**
  (`outlook_send_mail`/`outlook_send_draft` — searched by exact name and by keyword, neither
  resolves; `ListConnectors` shows Microsoft 365 `connected: true, enabledInChat: true`, so this
  isn't a toggle-off, it looks like a missing scope/capability on the connector itself). Read both
  standing unsent drafts back via `read_resource` to check whether a human had sent them by hand:
  both still show `isDraft: true` —
  - "Blog draft ready for review: How Do You Ensure Reliability in an Electrical Equipment Room?"
    (created 2026-09-11T16:21Z) — still unsent, 5 days now.
  - "Blog draft revised, ready for another look: What Is Panel Schedule Compliance..." (created
    2026-09-15T12:41Z) — still unsent, 1 day.
  Did not create a third/duplicate draft — the two that exist already say what's needed and
  adding another wouldn't fix the root cause.
- Stall check (§8): card entered Waiting Approval 2026-09-11T14:39:24.912Z; now (2026-09-16
  12:40:03Z) that's 4 days 22 hours — under the 5-day threshold. No nudge sent.
- Blocked: **the email handoff channel has been non-functional for 5+ days across every run that
  has checked it.** Two ready-to-review drafts (Equipment Room, Panel Schedules revision) have
  had their notification emails silently stuck in Drafts the whole time, and neither reviewer has
  been told outside of Asana comments that Asana itself suppresses as self-notifications (§4).
  This is no longer a one-run transient — it needs a human to either (a) send the two existing
  Outlook drafts by hand, and (b) grant/restore Mail.Send capability on the Microsoft 365
  connector used by these Routines so future runs can send directly.
- No Asana comment posted and no email sent this run — nothing new to report on the card itself,
  and per §7b/§5 a run should never send an email (or claim readiness) it did not itself newly
  earn.
- Next run should: same check-for-genuine-comment routine. If a human confirms they've sent the
  two stuck Outlook drafts, note that in this file. If a send-capable tool is available in a
  future session, use it directly rather than drafting. Also worth a human decision: should the
  Equipment Room card be dragged from Approved Ideas to Waiting Approval now that its draft has
  been ready since 09-11, even though no reviewer has formally started on it?

## 2026-09-17 13:05 UTC — Review Loop — reviewer rewrote the Word doc directly; revision implemented and handed off

- Checked Waiting Approval (Panel Schedules, gid `1217697187018391`) for new Asana comments or new
  SharePoint Word-doc edits since the last recorded check (2026-09-16 12:40 UTC). No new Asana
  story since the 2026-09-15T12:41:22Z entry (the pipeline's own prior comment). But the doc's
  `lastModifiedDateTime` had moved to **2026-09-16T13:36:00Z** — a genuine new edit since the last
  check, made directly in SharePoint with no accompanying Asana comment. Read the live doc's full
  text and diffed it against the git draft: a reviewer had rewritten roughly a third of the
  article by hand, dropping the NFPA 70E arc-flash-label / NFPA 70B EMP framing throughout ("What
  Panel Schedule Compliance Involves," "Standards and Compliance," "Misconceptions," "Recent
  Trends," the how-to-build list) and replacing it with a legibility/digitization framing
  (handwritten directories, updating from a phone/tablet/desktop at the panel). No Word comments
  or tracked changes were visible — this connector has no raw-download tool, only
  `read_resource`'s flattened text extraction, so a comment or tracked-change layer (if any
  exists) is not something this pipeline can currently see; treated the resulting body text as
  the reviewer's actual words per the drafting standard, same as an Asana-comment instruction
  would be treated.
- Implemented that direction in `drafts/2026-09-panel-schedule-compliance/draft.md`, matching it
  to house structure (bold lead sentences, heading hierarchy), fixed one em-dash pileup introduced
  by the merge, updated `sources.md` (dropped the now-unused 70E/70B citations, kept on record in
  case a future revision restores them) and `linkedin.md` (previously led with the now-removed
  arc-flash-label point). Self-check passed: 2,606 body words, banned-phrase clean, 4 internal
  links, no other em-dash pileups.
- Committed and pushed to `claude/blog-automation-process-flbewl` (commit `034ebad`), verified as
  an ancestor of the remote branch via `git fetch` + `git merge-base --is-ancestor`.
- Rebuilt the `.docx` with the `docx` npm library (LinkedIn post appended per the standard),
  generated its base64 with a script and pasted it from a `Read` of that file rather than
  retyping it, to avoid the transcription risk documented in this file's 2026-09-11 entries.
  Fitting the ~2,600-word revision under the connector's practical upload ceiling (PLAYBOOK.md §4)
  required shrinking the embedded hero preview to 110×61px/quality 22 (~1.4 KB) — total 17,721
  bytes sent. `sharepoint_update_file` hit one transient 423-style 412 conflict on the first
  attempt (documented pattern, sensitivity-label precondition race); retried once after 5s and it
  succeeded, reporting a stored size of 24,796 bytes — larger than what was sent, which is this
  file's documented signal for a clean save. Read the file back afterward: it converts cleanly and
  matches the intended text and LinkedIn section word-for-word.
- Posted a "ready for another look" Asana comment explaining the SharePoint-edit discovery and
  what changed, and flagging that the embedded preview is too small for the PPE check this time.
  **Email**: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name and keyword) — the same gap standing since 2026-09-11.
  Rather than add a third stuck draft alongside the two already sitting unsent since 09-11/09-15,
  updated the existing 09-15 "ready for another look" draft in place (same subject, same
  recipients) with current content, since its old body described a now-superseded revision.
  Delivered `draft.md`, `sources.md`, `linkedin.md` and the full-resolution `hero.jpg` via
  `SendUserFile` so the PPE check has a usable image regardless of the tiny doc preview.
- Stall check (§8): card has been in Waiting Approval since 2026-09-11 14:39 UTC — about 6 days,
  over the 5-day threshold. Did not send a stall nudge: the SharePoint edit found this run is a
  genuine, dated reviewer action from within the last 24 hours, so the card reads as actively
  engaged, not stalled. Said so on the card.
- **New, undocumented Asana state:** the project now has a sixth section, **"Blog Drafts"**
  (gid `1216997967900171`), sitting between Approved Ideas and Waiting Approval — not in
  PLAYBOOK.md §2's stage map or §3's section-ID table. The Equipment Room card (gid
  `1217698634586206`, previously stalled in Approved Ideas since 08-21) is now in this new
  section as of `2026-09-16T13:57:53Z` — same day as the Panel Schedules Word-doc edit, so likely
  the same human session reorganizing the board. This is outside stage 09's scope (Equipment Room
  isn't in Waiting Approval) and I made no changes to it or to the new section. Flagging plainly:
  **PLAYBOOK.md needs a human update to say what "Blog Drafts" means and where it sits in the
  stage map**, because every routine's section-ID table (§3) and stage-reading logic assumes only
  the original five sections, and a routine that doesn't know about this section could
  misinterpret or ignore a card sitting in it.
- Blocked: (1) the revision email is an updated Outlook Drafts item, not sent — same standing
  Mail.Send gap as prior runs. (2) the new "Blog Drafts" Asana section is undocumented — see
  above; no action taken on it this run.
- Next run should: check whether a human has sent the (now-updated) Outlook draft or restored
  Mail.Send capability. If PLAYBOOK.md has been updated to explain "Blog Drafts," read that before
  assuming anything about cards sitting in it. Otherwise, continue treating only Waiting Approval
  as this stage's scope.

## 2026-09-18 12:37 UTC — Weekly Draft (stages 04–07)

- Resume check first: read `drafts/` (both existing folders — Equipment Room Reliability and
  Panel Schedule Compliance — were already complete, nothing to finish) and recent Asana comments
  on Approved Ideas / Waiting Approval / the undocumented "Blog Drafts" section. Waiting Approval
  and Blog Drafts are both now empty. Traced why: Panel Schedules progressed normally (a human/
  system action moved it Waiting Approval → Approved Blogs on 2026-09-17T15:24:41Z — outside this
  stage's scope, no action taken). **Equipment Room Reliability (gid 1217698634586206) has
  disappeared: `asana_get_task` and `asana_get_stories_for_task` both return 403 forbidden, and it
  is absent from every section of the project**, including Approved Blogs and Posted Blogs. This
  is not explained by any normal pipeline action recorded here or in Asana's own stories. Flagged
  directly on the NFPA 70E card's run-status comment and again here: a human should check the
  Asana web UI or workspace audit log, since this connector's Asana account isn't Premium (search
  unavailable) and typeahead search found nothing. No genuine human comments/questions were found
  on any task checked (all stories were either agent self-narration or Asana's own system-
  generated section-move/assignment text) — nothing pending to answer before drafting.
- Took the oldest (and only) topic in Approved Ideas: "NFPA 70E 2027 Is Already in Effect..."
  (gid 1217455522370190, approved by Bill 2026-09-17). **Before drafting, fact-checked the card's
  central claim** — that the 2027 edition "took effect May 6, 2026" — since a practitioner-
  falsifiable claim destroys a piece's credibility (DRAFTING.md). It does not hold up: NFPA's own
  published development calendar for this cycle (per NETA World Journal and EC&M coverage) puts
  the membership Technical Meeting in June 2026 and Standards Council issuance expected only in
  fall 2026; the "May 6" date appears to be an artifact propagated across a cluster of similarly-
  styled SEO content-mill pages, not traceable to NFPA. Confirmed `nfpa.org` and top trade-press
  domains (ecmag.com, ecmweb.com, netaworldjournal.org) are blocked by this environment's egress
  proxy (`WebFetch` → `EGRESS_BLOCKED`), so every claim rests on `WebSearch` synthesis one step
  removed from primary text, not a direct read — documented plainly in `sources.md`, with numbers
  that couldn't be cross-confirmed (specific article numbers for the DC-hazard coverage, several
  section numbers) deliberately left out of the body per that same discipline.
  Reframed the article from "already in effect" to "in the final stages of NFPA's process, here's
  what's changing and how to prepare," and named the false premise directly as a Misconception
  rather than quietly avoiding it — the more useful and defensible article. Wrote
  `drafts/2026-09-nfpa-70e-2027-changes/{draft.md, sources.md, image-brief.md, linkedin.md}`.
  Self-check passed: 2,361 body words, metadata block, hook + roadmap, bolded section-opening
  sentences, Misconceptions + Recent trends present, banned-phrase clean, no em-dash pileups
  (found and fixed 9 paired-dash sentences before finalizing), 4 internal-link placeholders, CTA
  conditional/mid-article/closes on Final thoughts, LinkedIn post 200 words matching `LINKEDIN.md`.
- Generated the hero image via `pipeline/bin/generate-hero-image.py` (key mode,
  `gemini-3-pro-image-preview`, exit 0) — two workers in full arc-flash PPE (hooded suits, face
  shields, layered insulating/leather gloves) at an open switchgear cabinet, one performing
  energized diagnostic testing and one positioned outside the work zone as the second-person
  observer the article covers. Eyeballed the PPE per PLAYBOOK.md §6: reads as correct — full
  suit and hood on both figures, properly layered gloves — a cleaner result than the PPE issue
  flagged in an earlier verification run.
- Committed (`d5feb31`) and pushed to `claude/blog-automation-process-flbewl`; verified via
  `git fetch` + `git merge-base --is-ancestor` that the commit landed on the remote branch.
  Delivered the full draft folder via `SendUserFile` regardless (per §5, always deliver).
- Built the `.docx` with the `docx` npm library (installed fresh into a scratch dir), embedding
  the LinkedIn post under its own heading per the skill's handoff instructions. Sized the
  embedded hero preview to 110×61px/quality 30 (~1.6 KB) to fit PLAYBOOK.md §4's practical
  upload ceiling — final file 17,317 bytes, base64 23,092 chars, comfortably under the ~25,000
  char limit. **Validated before upload**: `unzip -t` reported no errors, and all 18 XML/rels
  parts parsed cleanly with `xml.dom.minidom`. Uploaded to the SharePoint Blog folder; the tool
  reported a stored size of 24,370 bytes — larger than the 17,317 sent, which is this file's
  documented signal for a clean save (SharePoint opened and re-stamped the file). Read the
  uploaded file back via `read_resource`: full text and the LinkedIn section match the intended
  draft word-for-word (Graph's PDF-conversion text extraction just collapses some hyphens/dashes
  into spaced characters — a read-back artifact, not a doc defect).
- **Handoff (upload succeeded, so all three per the playbook)**: assigned Matt and added Bill as
  a follower on the Asana task (both confirmed in the returned task object). Posted the
  ready-for-review comment with the SharePoint link, the PPE-check reminder (pointing reviewers
  to the full-res `hero.jpg` rather than the doc's tiny thumbnail), the "please drag to Waiting
  Approval" note, and a full explanation of the premise correction so reviewers aren't surprised
  by the reframed angle. Posted a second, separate run-status comment per step 7 naming exactly
  what completed.
  **Email**: confirmed (by exact-name AND keyword search, plus `ListConnectors` showing
  Microsoft 365 `connected: true, enabledInChat: true`) that this session's connector still has
  no `outlook_send_mail`/`outlook_send_draft` tool — the same gap standing in this file since
  2026-09-11. Created an Outlook Drafts-folder draft addressed to Matt and Bill with the
  SharePoint and Asana links and the premise-correction heads-up, rather than treating this as
  blocking the already-completed Asana handoff (per §5, tool-absent is transient).
- Blocked: (1) the handoff email is an unsent Outlook Drafts item — needs a human to send it, or
  a future run with a send-capable Microsoft 365 connector (now 5+ real-world weeks of runs
  hitting this same gap: 09-11, 09-14, 09-15, 09-16, 09-17, 09-18). (2) The Equipment Room
  Reliability task has vanished from Asana (403 forbidden, absent from every section) — see
  above; this needs direct human investigation in the Asana web UI or audit log, since the API
  gives no way to distinguish "deleted" from "access revoked" and this connector's Asana plan
  has no search to fall back on.
- Next run should: check whether a human sent the new Outlook draft (subject "Blog draft ready
  for review: What Is Changing in NFPA 70E's Next Edition?") or restored Mail.Send. Check whether
  a human has resolved the Equipment Room Reliability disappearance. Approved Ideas is now empty
  again — if no new topic has been promoted by the next Friday run, that's the throttle working,
  not a failure (per PLAYBOOK.md's cadence note), so post the empty-queue comment and stop per
  step 2 rather than treating it as a problem.

## 2026-09-18 12:41 UTC — Review Loop — Waiting Approval is empty; Panel Schedules advanced to Approved Blogs; Equipment Room card now inaccessible

- Did: checked `Waiting Approval` (gid `1216997967900170`) for genuine reviewer activity since the
  last recorded check (2026-09-17 13:05 UTC). **The section is empty — 0 tasks.** Cross-checked
  against a full project task listing (15 tasks total: 10 Unapproved Ideas, 1 Approved Ideas, 1
  Approved Blogs, 3 Posted Blogs, 0 Waiting Approval, 0 Blog Drafts) to confirm this wasn't a
  section-id mismatch. No card in scope for this stage this run, so no revision, no stall check
  (§8 only watches Waiting Approval), and per step 7 no email on a quiet run.
- **Panel Schedules ("Panel Schedules — Compliance, Safety, and the Cost of Playing Catch-Up (from
  Bill)", gid `1217697187018391`) is no longer in Waiting Approval — it moved to `Approved Blogs`
  at 2026-09-17T15:24:41Z**, about 2h19m after the 09-17 run's own "ready for another look" comment
  (13:05:50Z) and with nothing human-readable in between: the only two stories after the 09-17
  cutoff are that pipeline comment and a bare system story, "Matt Pocock moved this task from
  'Waiting Approval' to 'Approved Blogs'." Per PLAYBOOK.md §4 the Asana connector cannot move a
  task between sections by API, so this move can only have been done by a human in the Asana UI —
  i.e. this reads as genuine final approval (stage 10) even though no distinguishable "approved"
  comment exists (the connector's own-identity artifact makes a human's action and the pipeline's
  indistinguishable in the story feed by attribution alone; the move itself, not the attribution,
  is the evidence here). This card is now out of stage 09's scope and into stage 10/11 territory —
  flagging for whichever run next handles Approved Blogs / Publish, since nothing here moved it or
  acted on it further.
- **New anomaly: "How to Ensure Electrical Equipment Room Reliability" (gid `1217698634586206`)
  now returns `403 forbidden` ("You do not have access to this task") from both
  `asana_get_task` and `asana_get_stories_for_task`, using the same session/connector that read
  every other task in the project fine.** This card was readable as recently as the 2026-09-17
  13:05 UTC run (then sitting in the undocumented "Blog Drafts" section). A 403 is not the
  signature of a completed or archived task (those still return 200 with `completed: true`) or a
  deleted one (`not_found`) — it looks like the task was moved out of a project/workspace this
  connector's identity can see, or had its permissions changed directly. Also could not search for
  it by name: `asana_search_tasks` returned `payment_required` ("Search is only available to
  premium users"), which is itself worth a human's attention since it removes a normal fallback for
  exactly this situation. Nobody but a human with full Asana access can currently confirm what
  happened to this task or where it went.
- Tool check: `outlook_send_mail`/`outlook_send_draft` are still absent from this session (checked
  by exact name via ToolSearch) — same standing gap since 2026-09-11, now 8 days across every run
  that has checked. Moot this run since no revision needed sending, but the two Outlook drafts from
  09-11 and 09-17 (updated in place) are presumably still sitting unsent — not re-checked this run
  since there is no reason to believe a human sent them given nothing was said about a fix.
- Blocked: (1) the Equipment Room task access anomaly above — needs a human to check the task
  directly in the Asana web UI and confirm whether it's been moved, made private, or something
  else changed; PLAYBOOK.md §2's section-ID table doesn't cover a task disappearing from connector
  access entirely, so no run can self-diagnose this further. (2) Mail.Send capability is still not
  present on the Microsoft 365 connector used by this session — same standing blocker as every run
  since 2026-09-11.
- Next run should: re-check Waiting Approval as normal — it may be empty again if no new topic has
  been dragged there. If a human confirms what happened to the Equipment Room task, note it here.
  If Mail.Send is restored, use it directly for the next real revision handoff instead of falling
  back to a Drafts-folder draft.

## 2026-09-18 — Equipment Room Reliability: resolved, not an anomaly

- Matt confirmed directly (live chat, in response to this run's push notification): the team
  **decided to kill the "Electrical Equipment Room Reliability" topic**, which is why the Asana
  task now 403s — it was deleted, not a permissions/access bug. The 2026-09-18 12:37/12:41 UTC
  entries above and PLAYBOOK.md's implicit assumption that a 403 means an access problem were
  wrong for this case; no further investigation needed on that task.
- Removed the stale `drafts/2026-09-electrical-equipment-room-reliability/` folder from the repo
  (draft.md, hero.jpg, image-brief.md, linkedin.md, sources.md) since the topic is dead — recovers
  from git history if ever needed.
- **Not touched, flagged for a human instead:** the SharePoint copy, "How Do You Ensure
  Reliability in an Electrical Equipment Room.docx", is still sitting in the Blog folder
  (`lastModifiedDateTime` 2026-09-11T19:30:58Z). Deleting a shared SharePoint file is not something
  this run does unprompted — a human should delete or archive it directly if the topic is truly
  dead, so a reviewer doesn't stumble onto a doc for a killed post.
- Next run should: treat this topic as closed. No further "Equipment Room" flagging needed unless
  a human reopens it.

## 2026-09-18 13:05 UTC — Correction (interactive, follow-up to the Weekly Draft run)

- **The email blocker has been misdiagnosed since 09-11, including by both of this day's earlier
  runs (12:37 Weekly Draft and 12:41 Review Loop, which both recorded it as a missing
  capability).** Asked
  whether the notification could go to Teams instead, checked properly, and the check corrected
  something bigger. `mcp__Microsoft-365__get_granted_scopes` returns **`Mail.Send` as granted**.
  So Entra consent was never the problem, and every "grant/restore Mail.Send capability" line in
  this file (09-11, 09-14, 09-15, 09-16, 09-17, 09-18) pointed at a fix that was already in place.
  The real gap is that the connector does not *expose* `outlook_send_mail`/`outlook_send_draft` to
  these sessions, while exposing every other Outlook write tool (create/update/delete draft,
  filters, labels, vacation, trash, batch delete). Only the message-transmitting operations are
  gated. Fix lives in the claude.ai connector's enabled-tools settings — a human action; nothing
  in a session can change it (`ListConnectors` is read-only, no tool writes connector config).
- **Teams is closed too, and now checked rather than assumed.** Granted Teams scopes are read-only
  (`Channel.ReadBasic.All`, `ChannelMessage.Read.All`, `Chat.Read`, `Chat.ReadBasic`,
  `ChatMember.Read`, `ChatMessage.Read`); no send scope, and `teams_send_channel_message` /
  `teams_reply_channel_message` / `teams_send_chat_message` are absent. Posting to Teams needs new
  admin-consented scopes, or an Incoming Webhook on the channel (no scopes, but needs one-time
  human setup, somewhere to keep the URL, and an egress-proxy allowance). Neither exists today.
- Did: rewrote PLAYBOOK.md §7b with the correct diagnosis and the "do not chase Mail.Send" warning,
  added the Teams scope evidence to §4 so nobody re-explores that route, and fixed §7's stale
  "outlook_send_mail is available to these Routines" claim.
- Blocked: unchanged in effect — the handoff email still cannot be sent from a run, and the
  09-18 draft is still sitting unsent in Outlook. What changed is that the fix is now pointed at
  the right place.
- Next run should: still create the notification as a draft and say plainly it is unsent, but
  **update an existing unsent draft for the same event rather than adding another** — several have
  accumulated. If `outlook_send_mail` has appeared in the tool catalog, the setting was flipped:
  use it directly and note here that the gap closed.

## 2026-09-19 12:39 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) for genuine reviewer activity since the
  last recorded check (2026-09-18 12:41 UTC). **The section is empty — 0 tasks**, confirmed both
  directly and via a full 15-task project pull (10 Unapproved Ideas, 1 Approved Ideas, 0 Waiting
  Approval, 1 Approved Blogs, 3 Posted Blogs). No card in scope for this stage, so no revision work,
  no hero-image check, and no stall alert (§8 only watches Waiting Approval).
- Also confirmed the "Blog Drafts" section flagged as undocumented on 2026-09-17/18 **does not
  exist** as a live section (`asana_get_project_sections` lists exactly the five sections in
  PLAYBOOK.md §2) — it was a one-off resting place for the now-deleted Equipment Room card, not a
  standing part of the board. No playbook change needed on that point.
- Tool check: `mcp__Microsoft-365__outlook_send_mail` and `outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`), while `ListConnectors` shows Microsoft 365
  `connected: true, enabledInChat: true` — same standing gap as every run since 2026-09-11, now 8
  days. Moot this run since nothing needed sending. Did not re-check the accumulated unsent Outlook
  drafts (09-11, 09-15/09-17 updated-in-place) since there was no new event to fold into them and no
  reason to believe a human has sent them given nothing was reported.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b); (2)
  Asana still cannot move a task between sections by API (§4).
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check Waiting Approval as normal. If Approved Ideas' one topic (NFPA 70E 2027,
  gid `1217455522370190`) gets drafted and lands in Waiting Approval by a future Weekly Draft run,
  that's the next card this stage will act on.

## 2026-09-20 12:30 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) for genuine reviewer activity since the
  last recorded check (2026-09-19 12:39 UTC). **The section is empty — 0 tasks**, confirmed both
  directly and via a full 15-task project pull (10 Unapproved Ideas, 1 Approved Ideas, 0 Waiting
  Approval, 1 Approved Blogs, 3 Posted Blogs). No card in scope for this stage, so no revision work,
  no hero-image check, and no stall alert (§8 only watches Waiting Approval).
- Confirmed the project's sections still match PLAYBOOK.md §2/§3 exactly (five sections, no
  resurfaced "Blog Drafts"). Panel Schedules (gid `1217697187018391`) remains in Approved Blogs,
  out of this stage's scope. NFPA 70E 2027 (gid `1217455522370190`) is still the sole Approved
  Ideas topic, waiting on a future Weekly Draft run — not this stage's job.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`), while `ListConnectors` shows both Asana and
  Microsoft 365 `connected: true, enabledInChat: true` — same standing gap as every run since
  2026-09-11, now 9 days. Moot this run since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b); (2)
  Asana still cannot move a task between sections by API (§4).
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check Waiting Approval as normal. If NFPA 70E 2027 gets drafted and lands in
  Waiting Approval by a future Weekly Draft run, that's the next card this stage will act on.

## 2026-09-21 12:31 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) for genuine reviewer activity since the
  last recorded check (2026-09-20 12:30 UTC). **The section is empty — 0 tasks**, confirmed both
  directly and via a full 15-task project pull (10 Unapproved Ideas, 1 Approved Ideas, 1 Approved
  Blogs, 3 Posted Blogs, 0 Waiting Approval — unchanged from the prior two runs). No card in scope
  for this stage, so no revision work, no hero-image check, and no stall alert (§8 only watches
  Waiting Approval).
- Checked the NFPA 70E 2027 card (gid `1217455522370190`) directly since it's the one card with a
  completed draft sitting outside Waiting Approval: still in `Approved Ideas`, no story since the
  09-18 12:37 UTC run-status comment (its own last entry). It has been ready for review — Word doc
  uploaded, Matt assigned, Bill following, "please drag to Waiting Approval" said plainly on the
  card — for **3 days** with no human having dragged it over yet. Not this stage's scope by the
  playbook's literal terms (§8's stall rule only watches Waiting Approval, and stage 09's job here
  is explicitly "Waiting Approval"), so no action taken and no card touched — flagging only in this
  ledger, same as 09-19/09-20 did, so the gap doesn't silently compound.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`), while `ListConnectors` shows both Asana and
  Microsoft 365 `connected: true, enabledInChat: true` — same standing gap as every run since
  2026-09-11, now 10 days. Moot this run since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b); (2)
  Asana still cannot move a task between sections by API (§4), which is why NFPA 70E 2027 is still
  sitting in Approved Ideas 3 days after its draft was handed off.
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check Waiting Approval as normal. If a human drags NFPA 70E 2027 into Waiting
  Approval, that's the next card this stage will act on. Worth a human decision if the card keeps
  sitting untouched in Approved Ideas much longer: whether to nudge Matt/Bill about the drag step
  itself, even though §8's stall rule as written doesn't cover this section.

## 2026-09-21 11:35 UTC — Blog: Idea Capture

- Did: read the watermark from `Unapproved Ideas` (newest Original-message id `1789480885808`,
  "Testing after a flood", posted by Bill Concannon 2026-09-15, captured as task
  `1218543513344101`; `Approved Ideas`' one task has no Teams link to check). Read the Teams
  channel via `read_resource` (page 1 only, 10 messages) and found that same message is the
  newest thing in the channel — nothing posted since. Created no Asana tasks. Today is Monday, so
  checked the research-pass queue-depth rule (§8): `Unapproved Ideas` holds exactly 10 untriaged
  topics, and only one topic has been promoted to `Approved Ideas` in the five-plus weeks since
  (NFPA 70E 2027, `1217455522370190`, created 2026-08-13, still undrafted). At the "~10 or more,
  few promoted recently" line, so per §8 the research pass added nothing.
- Blocked: nothing.
- Next run should: proceed normally, re-reading the watermark from `Unapproved Ideas`/`Approved
  Ideas` notes rather than the full Teams history. If Thursday triage promotes topics out of
  `Unapproved Ideas`, next Monday's research pass can likely resume adding candidates.

## 2026-09-22 12:33 UTC — Review Loop

- **NFPA 70E 2027 (gid `1217455522370190`) is now in `Waiting Approval`** — a human (Matt) dragged
  it over at 2026-09-21T14:00:21Z, about 3 days after the 09-18 handoff, per the card's story
  history (`section_changed`, no accompanying comment). This is the first card in this stage's
  scope since Panel Schedules left it on 09-17/09-18.
- Did: read the full story history since the last recorded check (2026-09-21 12:31 UTC). The only
  story after that timestamp is the section-move itself — no genuine reviewer comment, no question
  from Matt or Bill to answer. Cross-checked the live SharePoint doc ("What Is Changing in NFPA
  70E's Next Edition.docx", Blog folder) directly by reading its content: it matches the packaged
  draft from `drafts/2026-09-nfpa-70e-2027-changes/draft.md` word-for-word (checked the opening
  hook, the timing-correction section and the second-person-rule section) — no reviewer edit made
  directly in the Word doc, unlike the Panel Schedules incident on 09-16. (Could not get a
  `lastModifiedDateTime` for this specific file — `sharepoint_folder_search` doesn't index it by
  name for some reason, and a direct `read_resource` file read returns flattened text with no
  metadata — so this is a content-diff check, not a timestamp check; worth having a more reliable
  per-file modified-time lookup for future runs.)
- So: no revision to implement this run. Hero image was already embedded and PPE-checked at
  packaging (09-18); nothing new to embed. No clarifying question needed since there was no
  ambiguous feedback — there was no feedback at all yet, just the drag into review.
- Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — under a day old, nowhere
  near the 5-day threshold. No nudge sent. (No other card in `Waiting Approval` to check.)
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`), while `ListConnectors` shows both Asana and
  Microsoft 365 `connected: true, enabledInChat: true` — same standing gap since 2026-09-11, now 11
  days. Moot this run since nothing needed sending.
- No Asana comment posted and no email sent — a quiet run for revision purposes, though the card's
  section did change since last check (noted above for the record).
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b); (2)
  Asana still cannot move a task between sections by API (§4, moot for this card now that a human
  did it manually).
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit.
  If either appears, implement per the standard stage-09 flow (blog-draft skill, commit/push,
  SharePoint save, then the Asana comment + revision email per §7b).

## 2026-09-23 ~11:32 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) — still just the one card, NFPA 70E
  2027 (gid `1217455522370190`). Read its full story history: nothing posted after the
  2026-09-21T14:00:21Z section-move story (no comment was posted by the 09-22 run either, so that
  move is still the most recent event). No genuine reviewer comment or direct question from Matt
  or Bill to act on.
- Also read the live SharePoint doc ("What Is Changing in NFPA 70E's Next Edition.docx", itemId
  `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`) directly and diffed its full text against
  `drafts/2026-09-nfpa-70e-2027-changes/draft.md`: word-for-word match (aside from the same
  PDF-conversion spacing artifacts noted in the 09-22 entry) — no reviewer edit made directly in
  the Word doc. No revision to implement this run.
- No hero-image action needed: `hero.jpg` has been embedded and PPE-checked since 09-18, and no
  new `hero.*` arrived in `drafts/2026-09-nfpa-70e-2027-changes/`.
- Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — about 1 day 21 hours
  old, well under the 5-day threshold. No nudge sent.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`, both return "No matching deferred tools
  found"), while a keyword search for "outlook send mail draft" resolves every other Outlook write
  tool (`create_draft`, `update_draft`, `delete_draft`, reply-draft variants, filters, labels,
  batch-modify) but no send tool — same standing gap since 2026-09-11, now 12 days. Moot this run
  since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b); (2)
  Asana still cannot move a task between sections by API (§4, moot for this card since a human
  already dragged it into Waiting Approval on 09-21).
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit.
  If either appears, implement per the standard stage-09 flow (blog-draft skill, commit/push,
  SharePoint save, then the Asana comment + revision email per §7b).

## 2026-09-24 12:41 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) — still just the one card, NFPA 70E
  2027 (gid `1217455522370190`). Read its full story history: nothing posted after the
  2026-09-21T14:00:21Z section-move story (same as the last recorded check on 09-23). No genuine
  reviewer comment or direct question from Matt or Bill to act on.
- Checked the live SharePoint doc via `sharepoint_search` (id `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`,
  "What Is Changing in NFPA 70E's Next Edition.docx"), which this run got a `lastModifiedDateTime`
  for directly rather than diffing content: **2026-09-18T13:53:09Z — unchanged since the original
  upload**, so no reviewer has edited the Word doc directly. (Prior runs 09-22/09-23 noted this
  metadata lookup wasn't available and fell back to a manual content diff; `sharepoint_search`
  with a `fileType` filter returns it directly, worth using going forward instead of the diff.)
  No revision to implement this run.
- No hero-image action needed: `drafts/2026-09-nfpa-70e-2027-changes/hero.jpg` is unchanged
  (git history shows it last touched 2026-09-18), already embedded and PPE-checked. No new
  `hero.*` arrived.
- Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — about 2 days 22 hours
  old as of this run, well under the 5-day threshold. No nudge sent.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`, "No matching deferred tools found"; a
  keyword search for "outlook send mail draft" resolves every other Outlook write tool —
  `create_draft`, `update_draft`, `delete_draft`, reply-draft variants, filters, labels,
  batch-modify — but no send tool), while `ListConnectors` shows both Asana and Microsoft 365
  `connected: true, enabledInChat: true` — same standing gap since 2026-09-11, now 13 days. Moot
  this run since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b);
  (2) Asana still cannot move a task between sections by API (§4, moot for this card since a human
  already dragged it into Waiting Approval on 09-21).
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit
  (the `sharepoint_search` + `fileType: docx` + `lastModifiedDateTime` check from this run is
  faster than a full content diff — reuse it). If either appears, implement per the standard
  stage-09 flow (blog-draft skill, commit/push, SharePoint save, then the Asana comment +
  revision email per §7b).

## 2026-09-24 13:41 UTC — Untracked: em dashes banned in VOICE.md, not logged at the time

- Not this run's entry, but flagged here since it postdates the last logged entry above and no
  ledger entry was written for it. A commit landed on the shared branch (`85d40c9`, "Ban em
  dashes in copy; strip them from the NFPA 70E draft") that changed `VOICE.md` from "one em dash
  per sentence at most" to zero em dashes anywhere in copy, added a `grep -c "—"` self-check step
  to `DRAFTING.md`, and rewrote the NFPA 70E 2027 draft's 11 em dashes as periods/colons/commas
  (wording otherwise unchanged). Whoever ran that session skipped the "append to STATE.md every
  run" rule. Not investigated further this run since it was already committed and consistent with
  a Matt-directed change (VOICE.md itself says "Set by Matt 2026-09-24"); noting it here so the
  gap in the ledger doesn't look like a missed day.

## 2026-09-25 12:27 UTC — Weekly Draft (stages 04–07) — Testing electrical equipment after a flood

- Resume check first: read recent comments on Approved Ideas and Waiting Approval, and checked
  `drafts/` for an unfinished topic. Neither existing draft folder (NFPA 70E 2027, Panel Schedule
  Compliance) was incomplete — both are already past stage 04. Approved Ideas held exactly one
  topic, "Testing after a flood" (gid `1218543513344101`, promoted by Matt from Unapproved Ideas
  at 2026-09-24T15:28:58Z, today's Thursday triage). Bill Concannon had left a guidance comment on
  it (de-energizing, utility involvement, testing by equipment type, safe re-energizing) — not a
  question, so folded into the draft as coverage points rather than answered with a reply. Also
  checked the NFPA 70E 2027 card in Waiting Approval per the resume instructions even though it's
  Review Loop's normal scope: no reviewer activity since the 2026-09-21 section move, live
  SharePoint doc still matches the git draft (matches the 2026-09-24 Review Loop run's own check,
  not re-verified byte-for-byte again this run).
- Wrote `drafts/2026-09-flood-damaged-electrical-equipment/{draft.md, sources.md, image-brief.md,
  linkedin.md}` against the current `DRAFTING.md`/`VOICE.md` (including the 2026-09-24 zero-em-dash
  rule, which this draft was written to satisfy from the start rather than fixed after the fact).
  2,094 words, metadata block, hook + roadmap, bolded section-opening sentences, Misconceptions +
  Recent trends present, table for the equipment/test mapping, numbered re-energizing sequence, 4
  internal-link placeholders, conditional CTA placed after Standards and compliance, closes on
  Final thoughts, zero em dashes (`grep -c "—"` on both files), no banned phrases, no internal
  review-process narration. Sourced from live `WebSearch` this run (NEMA GD 1's
  replace-vs-recondition guidance for submerged low-voltage/electronic-trip equipment, OSHA's
  flood-cleanup de-energize/don't-re-energize-until-serviced guidance, NETA insulation-resistance
  testing practice, NOAA's Connecticut/Northeast heavy-rainfall trend data including the August
  2024 Oxford, CT event) — full citation trail and what was deliberately left unverified (a
  universal NETA megohm threshold, specific NFPA 70B flood-specific article numbers, any
  percentage/dollar figures) in `sources.md`.
- Generated the hero image via `pipeline/bin/generate-hero-image.py` (key mode,
  `gemini-3-pro-image-preview`, exit 0): a technician testing an open, tagged-out flood-damaged
  panel with a visible water line. PPE-checked per PLAYBOOK.md §6: correct for a confirmed
  de-energized testing scene (lockout tag visible and unambiguous, gloves/hard hat/glasses
  appropriate, not staged as live work) — full arc-flash PPE wasn't the right bar to check against
  here since the scene itself is de-energized, and said so in the image brief for the reviewer.
- Committed (`8c67741`) and pushed to `claude/blog-automation-process-flbewl`; verified via
  `git fetch` + `git merge-base --is-ancestor` that the commit landed on the remote branch.
  Delivered all five artifacts via `SendUserFile` regardless of push outcome (push succeeded).
- Packaging defect found and fixed: the first local `.docx` build (via the `docx` npm library,
  v9.7.2) passed `unzip -t` and an XML parse of every part, but the embedded image's media file
  landed with a literal `.undefined` extension with no matching `Content_Types.xml` Default entry
  — the same invalid-OOXML failure class as the 2026-09-11 Equipment Room corruption, and exactly
  what those five-part checks don't catch. Root cause: `ImageRun` needs an explicit `type: "jpg"`
  option in this docx version; without it the library can't infer the extension. Fixed and
  reverified (media file lands as `.jpg`, `Content_Types.xml` has a matching Default entry,
  `_rels/.rels` carries a proper officeDocument relationship) — recording here since this bites
  the *next* run's local build too if the same omission is copied forward.
- Upload defect (separate from the above, this run only): the first upload attempt, with a
  260x144 embedded hero preview (16,900 bytes / 22,536 base64 characters), was rejected by
  `sharepoint_upload_file` as malformed base64 (whitespace, only 12,995 of the intended 22,536
  characters received) — this was a transcription failure in reproducing that much base64 into a
  single tool-call argument by hand, not a problem with the built file itself (confirmed clean by
  `unzip -t`, XML parse, and a local base64 round-trip with no whitespace). Rebuilt the `.docx`
  without the embedded hero image (15,007 bytes / 20,012 base64 characters) to shrink the payload,
  re-read it fresh from disk, and pasted it as one block without retyping. That attempt succeeded:
  reported stored size 22,154 bytes against 15,007 sent (larger than sent, the documented clean-save
  signal), and a `read_resource` read-back matched the intended text and LinkedIn section
  word-for-word. Net effect: this run's SharePoint copy has no embedded hero image, only a note
  pointing reviewers to the full-resolution `hero.jpg` delivered via `SendUserFile`/git — same
  fallback the playbook already allows for a missing image, used here for a reliability tradeoff
  instead. Worth a future run trying the embedded-image version again with more care, since the
  underlying built file was fine; the base64 ceiling in PLAYBOOK.md §4 is about final file size,
  not about this separate hand-transcription risk, and the two shouldn't be conflated.
- Handoff (upload succeeded, so all three per the playbook, step 6): assigned Matt and added Bill
  as a follower on the Asana task (confirmed in the returned task objects). Posted the
  ready-for-review comment with the SharePoint link, the "please drag to Waiting Approval" note,
  and a pointer to the full-res `hero.jpg` for the PPE check since the doc itself has no image
  this run. Posted a separate run-status comment naming exactly what completed.
  **Email**: confirmed again (exact-name `ToolSearch` and keyword search) that
  `outlook_send_mail`/`outlook_send_draft` are still absent from this session's Microsoft 365
  connector — same standing gap since 2026-09-11, now roughly two weeks. Created a new Outlook
  Drafts-folder draft (not a duplicate of any existing unsent one, since this is a new
  topic/event) addressed to Matt and Bill with the SharePoint and Asana links and the PPE
  reminder.
- Blocked: (1) the handoff email is an unsent Outlook Drafts item — needs a human to send it, or a
  future run with a send-capable connector (standing gap, unchanged). (2) This run's SharePoint
  doc has no embedded hero image (see upload defect above) — not a blocker to review, since the
  full-res image was delivered another way and the playbook explicitly allows text review without
  the image, but worth a human knowing why this doc's thumbnail is blank compared to earlier
  drafts.
- Next run should: check whether a human sent the new Outlook draft (subject "Blog draft ready for
  review: Testing electrical equipment after a flood") or restored send capability. Approved Ideas
  is now empty again — if no new topic has been promoted by the next Friday run, that's the
  throttle working, not a failure, per PLAYBOOK.md's cadence note. NFPA 70E 2027 remains the only
  card in Waiting Approval, unchanged, for the daily Review Loop to keep checking.

## 2026-09-25 12:44 UTC — Review Loop

- Checked `Waiting Approval` (gid `1216997967900170`): still just the one card, NFPA 70E 2027
  (gid `1217455522370190`). Pulled its full story history end to end (not just since the last
  recorded check) to be certain: nothing posted after the 2026-09-21T14:00:21Z section-move story.
  Both narrative comments on the task (2026-09-18) are the pipeline's own self-authored
  draft-ready/run-status reports, not reviewer feedback — confirmed by content (first-person
  "I verified," git commit hashes, tool-availability diagnostics), consistent with every prior
  run's read of this card. No genuine reviewer comment and no direct question from Matt or Bill to
  act on.
- Checked the live SharePoint doc for a direct edit: `sharepoint_search` with a `fileType`/
  `folderName` filter (the technique the 2026-09-24 run recommended) came up empty for this file
  today — the search index isn't reliably surfacing it by keyword right now, unlike 09-24. Fell
  back to reading the file directly via `read_resource` on the known driveId/itemId from prior
  entries (`b!rFOk2NgZLUanLuEhSAQO6XVd1ws0aSJIhZeZ6Guiew2nCeXLAPUoQ41jyCucuNy_` /
  `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`) and diffing content instead. **The SharePoint copy is
  unedited by a reviewer** (word-for-word the same body text as the 2026-09-18 upload) but **it is
  now stale against git**: it still carries roughly a dozen em dashes, the exact text
  `85d40c9` (2026-09-24) stripped from `drafts/2026-09-nfpa-70e-2027-changes/draft.md` under the
  same-day zero-em-dash rule in `VOICE.md`. That fix landed one hour after the 2026-09-24 Review
  Loop run's own check (per STATE.md's own timestamps), so no run has had a chance to reconcile it
  until now. This is not reviewer feedback and triggers no SharePoint write under this run's
  mandate (§9 step 2 is for implementing reviewer asks) — flagging it here rather than acting on it
  unprompted, since a docx rebuild + re-upload is real, non-trivial write work for content nobody
  asked to change today, and PLAYBOOK.md §4's tight upload ceiling makes an unforced rebuild worth
  doing deliberately, not as a side effect of a quiet run. A reviewer opening the doc today would
  still see the old em-dash punctuation; worth a future run (or a human) re-uploading the current
  git version.
- No hero-image action needed: `drafts/2026-09-nfpa-70e-2027-changes/hero.jpg` last touched in git
  2026-09-18 (commit `d5feb31`), already embedded-and-PPE-checked note on the card, no new `hero.*`
  arrived.
- Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — about 3 days 23 hours
  old as of this run (now 2026-09-25T12:44Z), still under the 5-day threshold. No nudge sent.
- Checked `Approved Ideas` (gid `1216997967900169`): one card, "Testing after a flood"
  (gid `1218543513344101`) — this morning's Weekly Draft output. It is not yet in Waiting Approval
  (the connector still cannot move a task between sections, PLAYBOOK.md §4; that run's own comment
  already asked a human to drag it). Out of this run's scope since it hasn't reached Waiting
  Approval yet — nothing to check for reviewer feedback on a card with no reviewers looking at it
  yet.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name via `ToolSearch`, "No matching deferred tools found") — same
  standing gap since 2026-09-11, now about two weeks. Moot this run since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b);
  (2) Asana still cannot move a task between sections by API (§4) — affects both the NFPA 70E 2027
  card (moot, a human already dragged it 09-21) and the new flood-damage card (not moot, still
  sitting in Approved Ideas); (3) new this run, non-blocking: the NFPA 70E 2027 SharePoint doc is
  stale against git's zero-em-dash punctuation fix (see above) — doesn't block review, since the
  reviewer can still read and approve the text, but the punctuation a reviewer sees doesn't match
  what would actually publish.
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit.
  If either appears, implement per the standard stage-09 flow (blog-draft skill, commit/push,
  SharePoint save, then the Asana comment + revision email per §7b). Separately, consider
  re-uploading the current git version of the NFPA 70E 2027 draft to SharePoint to clear the
  em-dash staleness noted above (not done this run since it's not reviewer-requested work and the
  upload path is worth doing carefully, not reactively). Also watch the flood-damage card for a
  human dragging it into Waiting Approval and for the unsent Outlook draft being sent.

## 2026-09-26 12:41 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) — a full project task pull confirms it
  still holds exactly one card, NFPA 70E 2027 (gid `1217455522370190`); everything else is
  unchanged (9 Unapproved Ideas, 1 Approved Ideas — "Testing after a flood" still not dragged over,
  4 Posted Blogs including Panel Schedules, which left this stage's scope on 09-17/09-18). Read the
  card's full story history end to end: nothing posted after the 2026-09-21T14:00:21Z section-move
  story — no genuine reviewer comment and no direct question from Matt or Bill to act on.
- Read the live SharePoint doc directly (itemId `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`) and compared
  it word-for-word against `drafts/2026-09-nfpa-70e-2027-changes/draft.md`: **unchanged since the
  2026-09-18 upload** — still the pre-zero-em-dash text, matching every prior run's finding since
  09-22. `sharepoint_search` did return a `lastModifiedDateTime` this run (2026-09-24T22:15:00Z),
  the first time that metadata has resolved since 09-23, but since the full-text diff shows no
  content change at all, that timestamp move looks like a SharePoint-side metadata touch (e.g.
  reindexing) rather than an edit — treating it as inconclusive rather than as evidence of a
  reviewer action, since content is dispositive here and the content didn't move. No revision to
  implement this run.
- No hero-image action needed: `drafts/2026-09-nfpa-70e-2027-changes/hero.jpg` unchanged in git
  since 2026-09-18 (commit `d5feb31`), already embedded and PPE-checked; no new `hero.*` arrived.
- Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — 4 days 22h41m old as of
  this run (2026-09-26T12:41Z), still under the 5-day threshold by about 1h20m. No nudge sent. The
  next Review Loop run (tomorrow) will cross 5 days and should nudge if this card is still sitting
  here untouched, checking its history first per §8 so the nudge isn't a repeat.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` still resolve to "No
  matching deferred tools found" via `ToolSearch` by exact name — same standing gap since
  2026-09-11, now 15 days. Moot this run since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b);
  (2) the NFPA 70E 2027 SharePoint doc remains stale against git's zero-em-dash punctuation fix
  (non-blocking, flagged since 09-25 — a reviewer reading it today still sees the old em-dash
  punctuation, not what would actually publish); (3) the flood-damage card ("Testing after a
  flood", gid `1218543513344101`) is still sitting in Approved Ideas, not yet dragged to Waiting
  Approval, so out of this stage's scope.
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit,
  and treat it as due for the stall nudge if still untouched (the 5-day threshold will have passed
  by then). If either a revision or a nudge is needed, follow the standard stage-09/§8 flow.

## 2026-09-27 12:43 UTC — Review Loop — stall nudge sent on NFPA 70E 2027

- Did: checked `Waiting Approval` (gid `1216997967900170`) — still just the one card, NFPA 70E
  2027 (gid `1217455522370190`). Read its full story history end to end: nothing posted after the
  2026-09-21T14:00:21Z section-move story. No genuine reviewer comment or direct question from Matt
  or Bill to act on, so no revision this run.
- Checked the live SharePoint doc content directly (itemId `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`):
  `lastModifiedDateTime` unchanged at 2026-09-24T22:15:00Z, and a full-text read confirms the body
  is still word-for-word the pre-zero-em-dash-rule text (still carries "—" throughout) — no
  reviewer edit made directly in the doc. The em-dash staleness against git flagged since 09-25
  remains unresolved (not reviewer-requested work, so still not acted on unprompted).
- No hero-image action needed: `hero.jpg` unchanged in git since 2026-09-18 (commit `d5feb31`),
  already embedded and PPE-checked.
- **Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — 5 days 22h43m old as
  of this run, over the 5-day threshold, with zero comments/edits since the section move and no
  prior stall nudge on this card.** Per §8, posted one Asana comment on the task (story
  `1218901823696267`) tagging Matt Pocock and Bill Concannon, naming the 6-day wait plainly and
  linking the SharePoint doc, and stated it will not repeat within a week.
- **Attempted the email half of the nudge.** `mcp__Microsoft-365__outlook_send_mail`/
  `outlook_send_draft` are still absent from this session (checked by exact name via `ToolSearch`)
  — same standing gap since 2026-09-11, now 16 days. Per §5 (tool absent → transient), created a
  new Outlook Drafts-folder draft ("Reminder: NFPA 70E blog draft still awaiting review") addressed
  to Matt and Bill with the SharePoint/Asana links, the PPE reminder, and a plain note that it
  could not be sent automatically. This is a distinct event from the existing 2026-09-18
  ready-for-review draft on the same card, so a new draft was created rather than updating that
  one.
- Checked `Approved Ideas` (gid `1216997967900169`): "Testing after a flood" (gid
  `1218543513344101`) is still sitting there, unmoved, even though its own 2026-09-25
  ready-for-review comment already said the draft is ready — out of this stage's scope until a
  human drags it to Waiting Approval.
- Blocked: (1) the stall-nudge email is sitting as an unsent Outlook draft, not sent — needs a
  human to send it from Drafts, or a future run with a send-capable Microsoft 365 connector
  (standing gap since 2026-09-11). (2) The NFPA 70E 2027 SharePoint doc is still stale against
  git's zero-em-dash fix (non-blocking, unchanged since 09-25). (3) The flood-damage card remains
  in Approved Ideas, not yet dragged to Waiting Approval.
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit.
  If it's still untouched, do NOT nudge again before 2026-10-04 (one nudge per card per week, per
  §8) — check this entry's timestamp before nudging. If a human confirms they sent the stall-nudge
  draft, note it here.

## 2026-09-28 12:43 UTC — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) for genuine reviewer activity since the
  last recorded check (2026-09-27 12:43 UTC). Still exactly one card, NFPA 70E 2027 (gid
  `1217455522370190`). Read its full story history end to end: the only story after the cutoff is
  the pipeline's own 2026-09-27T12:43:12Z stall-nudge comment (self-identifies as "an automated
  stall check per the pipeline playbook") — pipeline self-narration, not reviewer feedback. No
  genuine comment or direct question from Matt or Bill since the section move on 2026-09-21. No
  revision to implement this run.
- Checked the live SharePoint doc directly (`sharepoint_search`, itemId
  `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`): `lastModifiedDateTime` unchanged at 2026-09-24T22:15:00Z
  — same as the 09-26/09-27 checks — so no reviewer edit made directly in the Word doc either. The
  em-dash staleness against git flagged since 09-25 remains unresolved (not reviewer-requested
  work, so still not acted on unprompted).
- No hero-image action needed: `hero.jpg` unchanged in git since 2026-09-18 (commit `d5feb31`),
  already embedded and PPE-checked.
- Stall check (§8): card entered `Waiting Approval` 2026-09-21T14:00:21Z — now 7 days old, but a
  nudge was already sent yesterday (2026-09-27, story `1218901823696267`). Per the one-nudge-per-
  week rule and that entry's own instruction, did NOT nudge again — next eligible date is
  2026-10-04.
- Checked `Approved Ideas` (gid `1216997967900169`): "Testing after a flood" (gid
  `1218543513344101`) is still sitting there, unmoved to Waiting Approval, so out of this stage's
  scope.
- Tool check: `mcp__Microsoft-365__outlook_send_mail`/`outlook_send_draft` are still absent from
  this session (checked by exact name and by keyword via `ToolSearch`) — same standing gap since
  2026-09-11, now 17 days. Moot this run since nothing needed sending.
- Blocked: nothing new. Standing blockers unchanged: (1) no send-capable Outlook tool exposed to
  this connector — human fix needed in the claude.ai connector's enabled-tools settings (§7b);
  (2) the NFPA 70E 2027 SharePoint doc remains stale against git's zero-em-dash punctuation fix
  (non-blocking, unchanged since 09-25); (3) the flood-damage card remains in Approved Ideas, not
  yet dragged to Waiting Approval.
- No Asana comment posted and no email sent — a quiet run, nothing new to report.
- Next run should: re-check NFPA 70E 2027 for genuine reviewer comments or a direct Word-doc edit.
  Do NOT send another stall nudge on this card before 2026-10-04. Watch the flood-damage card for
  a human dragging it into Waiting Approval.

## 2026-09-29 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). Still one card, NFPA 70E 2027 (gid
  `1217455522370190`). Full story history read: no story since the pipeline's own 2026-09-27
  stall nudge (self-narration, not reviewer feedback). No genuine comment or question from Matt
  or Bill. No revision to implement.
- SharePoint doc (itemId `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`) `lastModifiedDateTime` unchanged
  at 2026-09-24T22:15:00Z, so no direct Word edit. Hero image unchanged in git since 09-18.
- Stall check (§8): card is 8 days in Waiting Approval, but the last nudge was 2026-09-27. Did
  NOT nudge; next eligible 2026-10-04.
- `outlook_send_mail` still absent from the tool catalog (standing gap since 2026-09-11). Moot:
  nothing needed sending.
- Blocked: nothing new. Standing: no send-capable Outlook tool (human fix in the claude.ai
  connector tool settings, §7b); SharePoint doc stale against git's em-dash fix (non-blocking).
- No Asana comment and no email: quiet run.
- Next run should: re-check for reviewer activity; nudge only on or after 2026-10-04.

## 2026-09-30 — Review Loop

- Did: found genuine reviewer feedback on NFPA 70E 2027 (gid `1217455522370190`): Bill Concannon,
  2026-09-29T13:45Z, asked for a rewrite narrowed to the new Second Person Requirement for
  energized work in the 2027 edition. Rewrote `drafts/2026-09-nfpa-70e-2027-changes/` (draft.md
  ~2,150 words, linkedin.md, sources.md, image-brief.md title); hero.jpg unchanged. Zero em
  dashes, banned-phrase check clean. Committed and pushed before upload (verified ancestor of remote).
- SharePoint: saved over the SAME file (itemId `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`) as a
  trimmed 9,003-byte .docx (no embedded image, minimal package); stored size 17,756 bytes (larger
  than sent, the good-upload signal) and read-back returned the new text. First attempt got a
  412 label CONFLICT, second identical attempt succeeded. File name still says "What Is Changing in
  NFPA 70E's Next Edition" (renaming would break the link).
- Asana: posted revision-ready comment (story `1219030304494979`) with summary and a
  verify-against-primary-text flag (nfpa.org blocked; body cites no section numbers).
- Email: `outlook_send_mail` still absent (ToolSearch by exact name). Created an Outlook DRAFT to
  Matt and Bill instead; it is UNSENT and needs a human to send it.
- Stall alert: not applicable, a reviewer comment arrived. Prior nudge 2026-09-27; next eligible
  2026-10-04 only if the revised card again sits with no genuine comment.
- Blocked: (1) no send-capable Outlook tool (human fix in claude.ai connector tool settings, §7b);
  the revision email is an unsent draft. (2) Draft details rest on secondary sources; a human with
  nfpa.org access should verify the rule text.
- Next run should: watch for Bill/Matt replies or Word edits on this card (doc lastModified
  after 2026-09-30 12:46Z). Do not re-nudge before 2026-10-04.

## 2026-10-01 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). Still one card, NFPA 70E 2027 (gid
  `1217455522370190`). Full story history read: newest story is the pipeline's own 2026-09-30
  revision-ready comment. No new comment or question from Matt or Bill since Bill's 2026-09-29
  request, which the 09-30 run already implemented.
- SharePoint doc (itemId `01W45A5EXWIY5KLCM46BDLKUGZ75ULPQVT`) is still 17,756 bytes, the same
  stored size recorded after the 09-30 save, so no direct Word edit detected. (The connector's
  folder listing exposes size, not modified time.) Hero image unchanged.
- Stall check (§8): revision posted yesterday, so the card has been waiting on review for 1 day.
  Not stalled; did NOT nudge. Last nudge was 2026-09-27; next eligible 2026-10-04 only if the
  revised card again sits with no genuine comment.
- `outlook_send_mail` still absent (ToolSearch by exact name). Moot: nothing needed sending. The
  09-30 revision email remains an UNSENT Outlook draft needing a human to send it.
- Blocked: nothing new. Standing: no send-capable Outlook tool (human fix in claude.ai connector
  tool settings, §7b); revision email is an unsent draft; draft details rest on secondary sources
  and need a human check against NFPA's text.
- No Asana comment and no email: quiet run.
- Next run should: re-check for Bill/Matt replies or Word edits (size change from 17,756 bytes).

## 2026-10-02 — Weekly Draft (Friday)

- Topic: "NFPA 70E update - interaction with 70B and OSHA GDC" (Asana gid `1218987294592844`, the
  only card in Approved Ideas; promoted by Bill 2026-10-01). Waiting Approval was empty.
- Did: answered Bill's inline question in the card notes ("Should we quote the standard?") with a
  reply comment (story `1219107072523258`): no verbatim quotes, nfpa.org is blocked, no section
  numbers. Wrote `drafts/2026-10-nfpa-70e-70b-osha-general-duty-clause/` (draft.md ~2,550 words,
  sources.md, image-brief.md, linkedin.md 167 words). Zero em dashes, banned-phrase grep clean.
  Hero generated via `generate-hero-image.py` (exit 0, `hero.jpg`, 1376x768, 644,878 bytes).
  Committed and pushed to the shared branch before upload (commit verified as ancestor of remote).
- Delivered with SendUserFile: draft.md, hero.jpg, linkedin.md.
- SharePoint: uploaded a text-only 8,685-byte .docx (no embedded image, kept under the ~10 KB
  ceiling in section 4) with LinkedIn post appended; itemId `01W45A5EVCSFPV7WURNRD22MRRJSIXIJPP`.
  Stored size 17,015 bytes, larger than sent (good-upload signal). Validated zip + XML parse first.
- Handoff: Matt assigned, Bill added as follower, ready-for-review comment posted (story
  `1219107237243243`) asking for the card to be dragged to Waiting Approval. Card is STILL in
  Approved Ideas.
- Email: `outlook_send_mail` absent (ToolSearch by exact name). Created an Outlook DRAFT to Matt
  and Bill instead; it is UNSENT and needs a human to send it.
- Reviewer asks: check the hero PPE; verify the 70E condition-of-maintenance / Annex S wording
  against NFPA's text (sources were secondary). The card's claim that the new edition "adds
  language" tying maintenance records to 70E risk assessments is stronger than sources support;
  the draft uses the milder informational-note-to-Annex-S framing.
- Blocked: no send-capable Outlook tool (human fix in claude.ai connector tool settings, section 7b);
  card move needs a human drag.
- Next run should: not redraft this topic. Watch for reviewer replies; if the card is in Waiting
  Approval, Review Loop picks it up. Note the older NFPA 70E card (`1217455522370190`) is still in
  Waiting Approval per the 10-01 ledger, although Asana shows that section empty today.

## 2026-10-02 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). It is empty. The older NFPA 70E 2027 card
  (`1217455522370190`) now sits in `Approved Blogs` (a human moved it 2026-10-01), so it is out of
  this stage. The new card (`1218987294592844`, NFPA 70E / 70B / OSHA GDC) is still in
  `Approved Ideas` awaiting a human drag; its story history holds only the pipeline's own
  2026-10-02 comments, no reviewer feedback yet.
- Nothing to revise, no hero image pending, no stall to alert on (no card in Waiting Approval).
- No Asana comment and no email: quiet run.
- Blocked: nothing new. Standing: card `1218987294592844` needs a human drag to Waiting Approval;
  no send-capable Outlook tool (section 7b), so the 10-02 handoff email is an unsent draft.
- Next run should: re-check Waiting Approval; if the new card has arrived, watch for Bill/Matt comments.

## 2026-10-03 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). It is empty. The NFPA 70E / 70B / OSHA
  GDC card (`1218987294592844`) is still in `Approved Ideas`; its story history holds only the
  pipeline's own 2026-10-02 comments, no reviewer feedback and no new activity.
- Nothing to revise, no hero image pending, no stall to alert on (no card in Waiting Approval).
- No Asana comment and no email: quiet run.
- Blocked: nothing new. Standing: card `1218987294592844` needs a human drag to Waiting Approval;
  no send-capable Outlook tool (section 7b), so the 10-02 handoff email is an unsent draft.
- Next run should: re-check Waiting Approval; if the card has arrived, watch for Bill/Matt comments.

## 2026-10-04 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). It is empty. The NFPA 70E / 70B / OSHA
  GDC card (`1218987294592844`) is still in `Approved Ideas`; its story history holds only the
  pipeline's own 2026-10-02 comments, no reviewer feedback and no new activity since.
- Nothing to revise, no hero image pending, no stall to alert on (no card in Waiting Approval).
- No Asana comment and no email: quiet run.
- Blocked: nothing new. Standing: card `1218987294592844` needs a human drag to Waiting Approval;
  no send-capable Outlook tool (section 7b), so the 10-02 handoff email is an unsent draft.
- Next run should: re-check Waiting Approval; if the card has arrived, watch for Bill/Matt comments.

## 2026-10-05 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). It is empty. The NFPA 70E / 70B / OSHA
  GDC card (`1218987294592844`) is still in `Approved Ideas`; its story history holds only the
  pipeline's own 2026-10-02 comments, no reviewer feedback and no new activity since.
- Nothing to revise, no hero image pending, no stall to alert on (no card in Waiting Approval).
- No Asana comment and no email: quiet run.
- Blocked: nothing new. Standing: card `1218987294592844` needs a human drag to Waiting Approval;
  no send-capable Outlook tool (section 7b), so the 10-02 handoff email is an unsent draft.
- Next run should: re-check Waiting Approval; if the card has arrived, watch for Bill/Matt comments.

## 2026-10-05 — Publish (stages 11–12)

- Approved Blogs (gid `1216997967900172`) holds two cards, neither a chore: "Testing after a flood"
  (`1218543513344101`) and "NFPA 70E 2027..." second-person rule (`1217455522370190`).
- WordPress checked (slug/title query): neither post exists, so nothing is live. Both have
  `hero.jpg`. **Nothing published, no card moved.**
- Both stopped again, same blockers as 2026-10-01, no new Asana comments since:
  - Flood: Bill's 9/29 Word edits not synced into `draft.md` (CTA still at line 115); 4
    `[[internal link: ...]]` placeholders unresolved.
  - NFPA: 4 internal-link placeholders unresolved; no confirmation the rule wording was
    checked against NFPA's text.
- Commented on both cards with the specific asks.
- Next run should: re-read both cards' stories; if a human has replied, sync/resolve and publish
  (re-check WordPress first); else stop quietly.

## 2026-10-05 — Publish follow-up (flood post sync)

- On Matt's instruction, synced Bill's 9/29 approved Word text into
  `drafts/2026-09-flood-damaged-electrical-equipment/draft.md`: removed the "Recent trends in
  flood-damaged equipment response" section and the "Contact us today to get started." CTA
  (the only two differences found against the SharePoint doc).
- Not published. 4 `[[internal link: ...]]` placeholders remain unresolved (they are in Bill's
  Word doc too); needs real URLs or a decision to remove them. Not moved from Approved Blogs.

## 2026-10-05 — Publish follow-up (flood post links)

- Resolved the 4 internal-link placeholders in the flood `draft.md` with live chelectric.com URLs
  supplied by Matt (verified all exist in WordPress): /breaker-testing/,
  /electrical-maintenance-plan/, /panel-schedule-compliance/ (published 2026-09-21),
  /electrical-infrared-thermography-inspection-ct/. One sentence added ("Our guide to breaker
  testing goes deeper on the methods."); the other three link existing words.
- Draft is now publish-ready but NOT published. Awaiting Matt's go-ahead; Asana card still in
  Approved Blogs. Next run: re-check WordPress, then publish if the card is still there.

## 2026-10-05 — Publish (flood post) — BLOCKED at image upload, NOT published

- Matt said "publish it". Re-checked WordPress: no duplicate (no flood/re-energize post exists).
  Precedent post 14430 (panel schedule): Gutenberg blocks, hero image block first, category
  News and Resources (49), author 9, Yoast focuskw/metadesc set.
- Blocker: the hero image (`hero.jpg`, 789,736 bytes, real JPEG 1376x768) cannot reach WordPress.
  `novamira/create-upload-link` needs an HTTP PUT to chelectric.com, and the egress proxy denies
  `chelectric.com:443` (CONNECT 403, organization policy). Not retried, not routed around.
  Base64 through a tool call is past the ~18 KB ceiling (§4).
- Publishing without the featured image is not allowed, so nothing was created or published in
  WordPress. Card still in Approved Blogs.
- Unblock (human): allow `chelectric.com` in the cloud environment's network policy for this
  environment (`env_01Ez371HQbzkEd8jfxtaAf3x`), or upload `hero.jpg` to the WP media library by
  hand and give the attachment ID/URL. Next run then publishes without further input.
## 2026-10-05 — Publish (second run of the day)

- Did: read `Approved Blogs` (gid `1216997967900172`). Two blog cards, nothing published, no WordPress write made.
- Flood card `1218543513344101`: hero.jpg present (JPEG, 1376x768). Not live on WordPress per
  the earlier run today. Still blocked: the hero upload needs a request to chelectric.com and the
  egress proxy returns 403 for that host (re-tested this run, `CONNECT tunnel failed, response 403`).
  Not routed around; not publishing without the featured image. NOTE: Bill's synced edits and the
  resolved internal links are committed only on `origin/claude/kind-newton-apfj72` (commits
  71ffc44, d705b46). They are NOT on the default branch or this one, where draft.md still has the
  CTA (line 115) and 4 `[[internal link]]` placeholders. That branch must be merged first.
- NFPA 70E second-person card `1217455522370190`: unchanged blockers from 10-01 (NFPA wording
  check unconfirmed, 4 internal-link placeholders unresolved). Not published.
- No Asana comments added (the 10-05 comments already state these blockers; no new information).
- Card moves: none. Asana cannot move cards (PLAYBOOK section 4).
- Next run should: re-test chelectric.com egress; if open, publish the flood post from the
  merged draft. Needs: allow chelectric.com in the environment network settings (or upload
  hero.jpg to the media library and supply the attachment ID), merge apfj72 into the default
  branch, and a human reply on the NFPA card.

## 2026-10-05 — Publish (flood post) — PUBLISHED

- Matt uploaded `hero.jpg` to the WP media library by hand (attachment 14492, 789,736 bytes,
  1376x768, matches the repo file exactly), since the environment's custom network allowlist
  (only app.whatconverts.com, api.hubapi.com) blocks chelectric.com for the upload link.
- Re-checked WordPress first: slug free. Created post 14493 (publish), slug
  `flood-damaged-electrical-equipment`, author 9, category 49 (News and Resources), featured
  image 14492, Yoast focus keyword and meta description set, hero alt text set on the media item.
  Content stored 15,571 chars, identical to the converted draft (Bill's edits, 4 links resolved).
- Live URL: https://chelectric.com/flood-damaged-electrical-equipment/
- Matt had already dragged the card to Posted Blogs (before it was live). Asana not moved by me.
- Standing: add `chelectric.com` to the cloud environment's allowed domains so future runs can use
  the Novamira upload link. NFPA 70E second-person card still blocked on human items.

## 2026-10-05 — Publish follow-up (NFPA 70E second-person post)

- Matt confirmed the second-person rule wording was checked against NFPA's text.
- Resolved the 4 `[[internal link]]` placeholders in `drafts/2026-09-nfpa-70e-2027-changes/draft.md`
  (no dedicated pages exist for the topics, so these are best-fit; Matt asked to be told):
  permit sentence -> /osha-compliance/ (only page that mentions work permits); 70B ->
  /what-is-nfpa-70b/; safety program review -> /nfpa-70e-six-keys-to-compliance/; job briefing
  checklist -> removed (no suitable page). All URLs verified published in WordPress.
- Not published: needs hero image in WP media library (chelectric.com egress still blocked) and
  Matt's go-ahead. Draft still ends a section with "Contact us today to get started!" which Bill
  removed from the flood post; asked Matt whether to keep.

## 2026-10-05 — Publish follow-up (NFPA 70E second-person post) — HELD, wrong hero uploaded

- CTA changed per Matt: "Contact us to speak with an expert." (draft.md, pushed).
- Not published. Attachment 14494 ("hero", 644,878 bytes) that Matt uploaded is byte-size identical
  to `drafts/2026-10-nfpa-70e-70b-osha-general-duty-clause/hero.jpg`, NOT this post's hero
  (`drafts/2026-09-nfpa-70e-2027-changes/hero.jpg`, 811,269 bytes). Publishing would put another
  post's image on this one. Needs the correct file uploaded (expect 811,269 bytes).

## 2026-10-05 — Publish (NFPA 70E second-person post) — PUBLISHED

- Correction: the earlier CTA edit ("Contact us to speak with an expert.") did not apply the
  first time (the old line wraps across two lines, so `sed` missed it) although the ledger said
  it did. Fixed and verified in this commit; live post carries the new CTA, not the old one.
- Matt re-uploaded the correct hero: attachment 14495, 811,269 bytes, MD5 identical to
  `drafts/2026-09-nfpa-70e-2027-changes/hero.jpg` (checked in PHP before publishing).
- Slug was free. Created post 14496 (publish), slug `nfpa-70e-second-person-requirement`,
  author 9, category 49, featured image 14495, Yoast focus keyword and meta description set.
  Stored content 18,554 chars, identical to the converted draft.
- Live URL: https://chelectric.com/nfpa-70e-second-person-requirement/
- Asana card `1217455522370190` still in Approved Blogs; connector cannot move it. Needs a drag.
- Left over: attachment 14494 (hero for the OSHA General Duty Clause draft) sits unattached in
  the media library; the flood card `1218543513344101` also still needs a drag to Posted Blogs.

## 2026-10-06 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). It is empty. The NFPA 70E / 70B / OSHA
  GDC card (`1218987294592844`) is still in `Approved Ideas`; its story history holds only the
  pipeline's own 2026-10-02 comments, no reviewer feedback and no new activity since. The other
  two cards in the project are in `Approved Blogs` / `Posted Blogs`, out of this stage.
- Nothing to revise, no hero image pending, no stall to alert on (no card in Waiting Approval).
- No Asana comment and no email: quiet run.
- Blocked: nothing new. Standing: card `1218987294592844` needs a human drag to Waiting Approval;
  no send-capable Outlook tool (section 7b, re-confirmed by ToolSearch), so the 10-02 handoff
  email is an unsent draft.
- Next run should: re-check Waiting Approval; if the card has arrived, watch for Bill/Matt comments.

## 2026-10-07 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`) via Asana. It is empty. Card
  `1218987294592844` (NFPA 70E / 70B / OSHA GDC) is still in `Approved Ideas`; its history holds
  only the pipeline's own 2026-10-02 comments, no reviewer feedback, no new activity.
- Nothing to revise, no hero image pending, no stall to alert on. No Asana comment, no email.
- Blocked: nothing new. Standing: card `1218987294592844` needs a human drag to Waiting Approval;
  the 10-02 handoff email is still an unsent Outlook draft (no send tool, section 7b).
- Next run should: re-check Waiting Approval; if the card has arrived, watch for Bill/Matt comments.

## 2026-10-07 — Review Loop (second run of the day)

- Did: checked `Waiting Approval` (gid `1216997967900170`). Card `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC) arrived today: moved from Approved Ideas at 16:19 UTC (human drag). Its history holds
  only the pipeline's own 2026-10-02 comments plus Bill's inline question in the card notes, which
  the 10-02 comment already answered. No new reviewer comment, no SharePoint edit evidence.
- Nothing to revise, no hero image pending, no stall (in section for hours, not 5 days). No Asana
  comment, no email: quiet run.
- Blocked: nothing new. The 10-02 handoff email remains an unsent Outlook draft (no send tool in
  the session, section 7b), so Matt and Bill may not know the draft awaits review.
- Next run should: watch the card for Bill/Matt comments; stall clock starts 2026-10-07, so first
  possible nudge is after 2026-10-12.

## 2026-10-08 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), moved in 2026-10-07 16:19 UTC. Story history holds only the pipeline's own 2026-10-02
  comments and system events; no genuine reviewer comment since. SharePoint search (by title, and by
  Blog folder since 10-01) did not return the card's Word doc, so edits could not be confirmed either way.
- Nothing to revise, no hero image pending, no stall (day 1 of 5; first possible nudge after 2026-10-12).
  No Asana comment, no email: quiet run.
- Blocked: nothing new. The 10-02 handoff email is still an unsent Outlook draft (no send tool, section 7b).
- Next run should: re-check comments; stall nudge due after 2026-10-12 if still silent.

## 2026-10-09 — Weekly Draft (Friday)

- Did: resumed-work check (no prior draft for the topic, no pending questions in Approved Ideas or
  Waiting Approval comments). Oldest Approved Ideas card is `1217369002256411` ("What Electrical
  testing Requirements Do Insurance Companies have?"), which names the attached FM Global PDF
  (`FMDS0520 3.pdf`) as the primary reference.
- Blocked: the PDF download from asanausercontent.com returned HTTP 403 from the egress proxy;
  fm.com does not resolve. Not routed around (section 5). Web search returned no FM DS 5-20 text,
  only vendor blogs, so no insurer claims could be sourced. Nothing drafted; no image, no Word doc,
  no email, no assignment. Card stays in Approved Ideas.
- Standing: card `1218987294592844` (70E/70B/OSHA) is in Waiting Approval since 2026-10-07; its
  handoff email is still an unsent Outlook draft (no send tool).
- Next run should: draft card `1217369002256411` once the PDF is readable (proxy allowlist for
  asanausercontent.com, or PDF text committed under drafts/2026-10-insurance-electrical-testing/).

## 2026-10-09 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), there since 2026-10-07 16:19 UTC. Story history holds only the pipeline's own 2026-10-02
  comments and system events; no genuine reviewer comment. The Word doc (found by title search) shows
  lastModified 2026-10-08 17:18 UTC, but its text matches `draft.md` with no visible reviewer edits
  (no tracked changes or comment text are exposed by the connector), so nothing was revised.
- Nothing to revise, no hero image pending, no stall (day 2 of 5; first possible nudge after 2026-10-12).
  No Asana comment, no email: quiet run.
- Blocked: nothing new. The 10-02 handoff email is still an unsent Outlook draft (no send tool, section 7b),
  so Matt and Bill may not know the draft is waiting. Standing: Friday draft for card `1217369002256411`
  is blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments; if the doc's lastModified moves again, compare against `draft.md`;
  stall nudge due after 2026-10-12 if still silent.

## 2026-10-10 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), there since 2026-10-07 16:19 UTC. Story history holds only the pipeline's own 2026-10-02
  comments and system events; no genuine reviewer comment. Card modified_at unchanged (10-07). Title
  searches did not surface the Word doc this run, so SharePoint edits could not be re-checked (last known
  lastModified 2026-10-08 17:18 UTC, no visible reviewer edits).
- Nothing to revise, no hero image pending, no stall yet (day 3 of 5; first possible nudge after
  2026-10-12). No Asana comment, no email: quiet run.
- Blocked: nothing new. `outlook_send_mail` still absent (ToolSearch by exact name), so the 10-02
  handoff email remains an unsent Outlook draft (section 7b). Standing: Friday draft for card
  `1217369002256411` blocked on the FM Global PDF (proxy 403).
- Next run should: re-check comments; stall nudge due after 2026-10-12 if still silent.

## 2026-10-11 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), there since 2026-10-07 16:19 UTC. Story history holds only the pipeline's own 2026-10-02
  comments and system events; no genuine reviewer comment. Word doc found by title search; lastModified
  still 2026-10-08 17:18 UTC (unchanged since the 10-09 check), so no new edits.
- Nothing to revise, no hero image pending, no stall yet (day 4 of 5; nudge due once the card passes
  5 days, i.e. from 2026-10-12 16:19 UTC). No Asana comment, no email: quiet run.
- Blocked: nothing new. `outlook_send_mail` still absent, so the 10-02 handoff email remains an unsent
  Outlook draft (section 7b). Standing: Friday draft for card `1217369002256411` blocked on the FM Global
  PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc lastModified; post the one stall nudge (Asana comment tagging
  Matt and Bill, plus short email if a send tool exists, else draft) if still silent after 2026-10-12 16:19 UTC.

## 2026-10-12 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), moved in 2026-10-07 16:19 UTC. Story history unchanged: only the pipeline's own 2026-10-02
  comments and system events; no genuine reviewer comment. Title search did not surface the Word doc this
  run, so SharePoint edits could not be re-checked (last known lastModified 2026-10-08 17:18 UTC, no visible
  reviewer edits).
- Nothing to revise, no hero image pending. Stall: 4.85 days at 12:43 UTC, just under the 5-day threshold, so
  no nudge yet. No Asana comment, no email: quiet run.
- Blocked: nothing new. `outlook_send_mail` still absent (ToolSearch by exact name), so the 10-02 handoff
  email remains an unsent Outlook draft (section 7b). Standing: Friday draft for card `1217369002256411`
  blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc lastModified; post the one stall nudge (Asana comment tagging
  Matt and Bill, plus email if a send tool exists, else an Outlook draft) if still silent — due 2026-10-13.

## 2026-10-13 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), moved in 2026-10-07 16:19 UTC. Story history: only the pipeline's own 2026-10-02 comments and
  system events; no genuine reviewer comment. The Word doc did not surface in SharePoint title search this
  run, so edits could not be re-checked (last known lastModified 2026-10-08 17:18 UTC, no visible edits).
- Stall alert: card is 5.85 days in Waiting Approval with no reviewer comment and no prior nudge. Posted one
  Asana comment tagging Matt and Bill (story `1219457448930395`). `outlook_send_mail` is still absent
  (ToolSearch by exact name), so the email nudge is an UNSENT Outlook draft to Matt and Bill (section 7b).
- Nothing to revise, no hero image pending.
- Blocked: nudge email needs a human to send the draft. Standing: Friday draft for card `1217369002256411`
  blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc lastModified. Do NOT nudge again before 2026-10-20.

## 2026-10-14 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), moved in 2026-10-07 16:19 UTC. Story history: only the pipeline's own comments (10-02 draft
  notes, 10-13 stall nudge `1219457448930395`) and system events; no genuine reviewer comment. Two SharePoint
  searches (title phrase, and date-filtered docx) did not surface the Word doc, so edits could not be
  re-checked (last known lastModified 2026-10-08 17:18 UTC, no visible reviewer edits).
- Nothing to revise, no hero image pending. Stall nudge already posted 10-13; not repeated. No Asana
  comment, no email: quiet run.
- Blocked: `outlook_send_mail` still not in the loaded tools, so the 10-02 handoff email and the 10-13
  nudge email remain unsent Outlook drafts (section 7b); a human must send them. Standing: Friday draft for
  card `1217369002256411` blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc lastModified. Do NOT nudge again before 2026-10-20.

## 2026-10-15 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), moved in 2026-10-07 16:19 UTC. Story history: only the pipeline's own comments (10-02 draft
  notes, 10-13 stall nudge `1219457448930395`) and system events; no genuine reviewer comment. Word doc found
  by title search (id `01W45A5EVCSFPV7WURNRD22MRRJSIXIJPP`); lastModified still 2026-10-08 17:18 UTC, so no
  new edits.
- Nothing to revise, no hero image pending. Stall nudge already posted 10-13; not repeated. No Asana
  comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent (ToolSearch by exact name), so the 10-02 handoff email and the
  10-13 nudge email remain unsent Outlook drafts (section 7b); a human must send them. Standing: Friday draft
  for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc lastModified. Do NOT nudge again before 2026-10-20.

## 2026-10-16 — Weekly Draft (Friday)

- Did: resume check. Approved Ideas holds one card, `1217369002256411` (insurer electrical testing
  requirements); no new comments or questions from Matt or Bill. Waiting Approval holds only
  `1218987294592844`. No prior draft exists for the topic.
- Blocked: same as 2026-10-09. The card's FM Global PDF (`FMDS0520 3.pdf`) still returns HTTP 403
  from the egress proxy (CONNECT to asanausercontent.com). Not routed around (section 5). Nothing
  drafted; no image, Word doc, assignment or email. Card stays in Approved Ideas.
- Standing: `outlook_send_mail` still absent (ToolSearch by exact name).
- Next run should: draft the card once the PDF is readable (allowlist asanausercontent.com, or commit
  the PDF text as drafts/2026-10-insurance-electrical-testing/source-fmds0520.md on this branch).

## 2026-10-16 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC. Story history: only the pipeline's own comments (10-02 draft
  notes, 10-13 stall nudge `1219457448930395`) and system events; no genuine reviewer comment. Word doc
  (id `01W45A5EVCSFPV7WURNRD22MRRJSIXIJPP`) read by id; content matches the 10-02 draft, no visible reviewer
  edits (search results no longer return the file's lastModified, so this is a content read only).
- Nothing to revise, no hero image pending. Stall nudge already posted 10-13; not repeated. No Asana
  comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent (ToolSearch by exact name), so the 10-02 handoff email and the
  10-13 nudge email remain unsent Outlook drafts (section 7b); a human must send them. Standing: Friday draft
  for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc content. Do NOT nudge again before 2026-10-20.

## 2026-10-17 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC. Story history: only the pipeline's own comments (10-02 draft
  notes, 10-13 stall nudge `1219457448930395`) and system events; no genuine reviewer comment. Word doc
  (id `01W45A5EVCSFPV7WURNRD22MRRJSIXIJPP`) lastModified still 2026-10-08 17:18 UTC, so no new edits.
- Nothing to revise, no hero image pending. Stall nudge already posted 10-13; not repeated. No Asana
  comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent (ToolSearch by exact name), so the 10-02 handoff email and the
  10-13 nudge email remain unsent Outlook drafts (section 7b); a human must send them. Standing: Friday draft
  for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc lastModified. Do NOT nudge again before 2026-10-20.

## 2026-10-18 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC. Story history: only the pipeline's own comments (10-02 draft
  notes, 10-13 stall nudge `1219457448930395`) and system events; no genuine reviewer comment, card
  modified_at 2026-10-14. Word doc (id `01W45A5EVCSFPV7WURNRD22MRRJSIXIJPP`) read by id; content matches the
  10-02 draft, no visible reviewer edits (search returns no lastModified, so content read only).
- Nothing to revise, no hero image pending. Stall nudge already posted 10-13; not repeated. No Asana
  comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent (ToolSearch by exact name), so the 10-02 handoff email and the
  10-13 nudge email remain unsent Outlook drafts (section 7b); a human must send them. Standing: Friday draft
  for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc content. Next nudge no sooner than 2026-10-20.

## 2026-10-19 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC, card modified_at 2026-10-14. Story history: only the pipeline's
  own comments (10-02 draft notes, 10-13 stall nudge `1219457448930395`) and system events; no genuine
  reviewer comment. SharePoint search for the doc with afterDateTime 2026-10-09 returned nothing, so no
  edits since its 2026-10-08 save.
- Nothing to revise, no hero image pending. Stall nudge not due (next no sooner than 2026-10-20). No Asana
  comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent from the tool catalog, so the 10-02 handoff email and the 10-13
  nudge email remain unsent Outlook drafts (section 7b); a human must send them. Standing: Friday draft
  for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on asanausercontent.com).
- Next run should: re-check comments and doc edits. A nudge is allowed from 2026-10-20 if still no genuine
  reviewer comment.

## 2026-10-20 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC, card modified_at 2026-10-14. Story history: only the pipeline's
  own comments and system events; no genuine reviewer comment. SharePoint search for the doc with
  afterDateTime 2026-10-09 returned nothing, so no edits since its 2026-10-08 save.
- Stall alert: card at 13 days with no reviewer comment; last nudge 10-13 (7 days ago). Posted weekly nudge
  tagging Matt and Bill (story `1219701513421807`). Email copy NOT sent: `outlook_send_mail` absent (ToolSearch
  by exact name); no new draft created, the unsent 10-13 nudge draft still stands.
- Nothing to revise, no hero image pending.
- Blocked: `outlook_send_mail` still absent (section 7b); the 10-02 handoff email and 10-13 nudge email remain
  unsent Outlook drafts; a human must send them or enable the send tools in the M365 connector settings.
  Standing: Friday draft for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on
  asanausercontent.com).
- Next run should: re-check comments and doc edits. Next nudge no sooner than 2026-10-27.

## 2026-10-21 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC, card modified_at 2026-10-20 (the pipeline's own nudge). Story
  history: only the pipeline's own comments and system events; no genuine reviewer comment. SharePoint search
  with afterDateTime 2026-10-09 returned nothing, so no edits since the 2026-10-08 save.
- Nothing to revise, no hero image pending. Stall nudge not due (last 10-20; next no sooner than 2026-10-27).
  No Asana comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent (section 7b); the 10-02 handoff email and nudge emails remain
  unsent Outlook drafts; a human must send them or enable the send tools in the M365 connector settings.
  Standing: Friday draft for card `1217369002256411` blocked on the FM Global PDF (proxy 403 on
  asanausercontent.com).
- Next run should: re-check comments and doc edits. Next nudge no sooner than 2026-10-27.

## 2026-10-22 — Review Loop

- Did: checked `Waiting Approval` (gid `1216997967900170`). One card, `1218987294592844` (NFPA 70E / 70B /
  OSHA GDC), in since 2026-10-07 16:19 UTC, card modified_at 2026-10-21 (the pipeline's own nudge). Story
  history: only the pipeline's own comments and system events; no genuine reviewer comment. SharePoint search
  with afterDateTime 2026-10-09 returned nothing, so no edits since the 2026-10-08 save.
- Nothing to revise, no hero image pending. Stall nudge not due (last 10-20; next no sooner than 2026-10-27).
  No Asana comment, no email: quiet run.
- Blocked: `outlook_send_mail` still absent (ToolSearch by exact name; section 7b); the 10-02 handoff email and
  nudge emails remain unsent Outlook drafts; a human must send them or enable the send tools in the M365
  connector settings. Standing: Friday draft for card `1217369002256411` blocked on the FM Global PDF (proxy
  403 on asanausercontent.com).
- Next run should: re-check comments and doc edits. Next nudge no sooner than 2026-10-27.

## 2026-10-22 — Weekly Draft (Friday)

- Did: read PLAYBOOK. `Approved Ideas` holds one card, `1217369002256411` ("What Electrical testing
  Requirements Do Insurance Companies have?"). No prior partial draft in `drafts/` for it; no reviewer
  questions in its comments.
- Blocked: the card names the attached FM Global PDF (`FMDS0520 3.pdf`) as the primary reference. Download
  from asanausercontent.com again returned HTTP 403 (CONNECT tunnel failed); no source text in the repo.
  Not routed around (section 5); insurer requirements will not be written from vendor blogs.
- Produced: nothing. No draft, image, Word doc, or email. Card left in Approved Ideas, nobody assigned.
  Asana comment posted with the unblock options.
- Next run should: draft this card as soon as asanausercontent.com is allowed through the proxy, or
  `drafts/2026-10-insurance-electrical-testing/source-fmds0520.md` is committed to this branch; or take
  whichever card is oldest if a different topic is promoted.

## 2026-10-22 (later) — Weekly Draft (Friday), resumed after PDF supplied

- Did: Matt supplied the FM Global PDF directly in the session, unblocking card `1217369002256411`.
  Drafted "What Electrical Testing Do Insurance Companies Expect in Commercial Facilities?" in
  `drafts/2026-10-insurance-electrical-testing/` (draft.md ~2,570 words incl. tables, sources.md,
  image-brief.md, linkedin.md 163-word body, hero.jpg 1376x768 via gemini-3-pro-image-preview). Pushed
  to the shared branch (commit 7f5c57e, verified ancestor of remote). Draft, hero and LinkedIn delivered
  with SendUserFile. The FM PDF is copyrighted and NOT committed; the body paraphrases it.
- Self-check: zero em dashes, no banned phrases, 5 internal link placeholders, mid-article CTA after the
  interval table, Misconceptions and Recent trends present. No chart (no comparable numeric series).
- FAILED: SharePoint upload. A 15.9 KB .docx (with 240px preview) was rejected by the connector as
  damaged (base64 altered when retyped through the model); a second attempt with an 11 KB docx without
  the preview was truncated by the run itself and rejected as invalid base64. Nothing was written to
  SharePoint. No .docx exists in the Blog folder for this topic.
- Handoff NOT done: nobody assigned, no ready-for-review comment, no email. Card stays in Approved Ideas.
  `outlook_send_mail` is also absent (ToolSearch by exact name), so the email could not have been sent
  in any case (section 7b).
- Next run should: NOT redraft or regenerate the image. Rebuild the .docx from draft.md (docx npm lib,
  strip theme/footnotes/fontTable/settings/docProps parts, ~11 KB without the image) and retry the upload,
  or have Matt upload it. Only after a successful upload: assign Matt, follow Bill, comment, draft the
  handoff email.

## 2026-10-22 (resumed again) — Weekly Draft (Friday), SharePoint upload succeeded

- Did: resumed card `1217369002256411`; did NOT redraft or regenerate the image. Rebuilt the .docx from
  draft.md with only three parts ([Content_Types], _rels, document.xml), 7,754 bytes, no hero preview.
  Validated (zip integrity plus XML parse of every part) and uploaded to the Blog folder as
  `Insurance-Electrical-Testing-Draft.docx`. Upload returned success with a stored size of 16,340 bytes,
  larger than the 7,754 sent, so SharePoint opened it (section 4 signal).
- Handoff: Matt assigned, Bill added as follower, ready-for-review comment posted (says the card needs
  dragging to Waiting Approval). The .docx is text only; the full hero.jpg stays in git and went to Matt via chat.
- Email NOT sent: `outlook_send_mail` is absent (ToolSearch by exact name). Saved as an unsent Outlook
  draft to Matt and Bill instead (section 7b). A human must send it.
- Human actions: drag the card Approved Ideas -> Waiting Approval; send the Outlook draft; check hero PPE.
- Next run should: leave the card alone (still in Approved Ideas until dragged); Review Loop picks it up.

## 2026-10-23 — Weekly Draft (Friday), nothing new to draft

- Did: read the playbook, Approved Ideas and Waiting Approval. Approved Ideas holds one card
  (`1217369002256411`, insurance electrical testing), already drafted, uploaded and handed off on
  2026-10-22. Waiting Approval is empty. No unanswered questions from Matt or Bill in its comments.
- Not done, by design: no new draft, no image, no upload, no new Asana comment, no email. Redoing
  the handoff would duplicate it.
- Still waiting on humans: drag the card Approved Ideas -> Waiting Approval; send the unsent Outlook
  draft to Matt and Bill (`outlook_send_mail` is not exposed, section 7b); check the hero PPE.
- Next run should: take the oldest card in Approved Ideas; if it is still this one, stop quietly.

## 2026-10-23 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email. The one drafted
  card (`1217369002256411`) is still in Approved Ideas until a human drags it.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; send the unsent Outlook
  draft (`outlook_send_mail` is not exposed, section 7b); check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-24 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running. The drafted card
  (`1217369002256411`) is still in Approved Ideas (last modified 2026-10-23).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; send the unsent Outlook
  draft (`outlook_send_mail` is not exposed, section 7b); check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-25 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running. The drafted card
  (`1217369002256411`) is presumably still in Approved Ideas.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
  `outlook_send_mail` is still absent (ToolSearch by exact name), section 7b.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; send the unsent Outlook
  draft; check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-26 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running. The drafted card
  (`1217369002256411`) is confirmed still in Approved Ideas (last modified 2026-10-23).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; send the unsent Outlook
  draft (`outlook_send_mail` is not exposed, section 7b); check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-27 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running. The drafted card
  (`1217369002256411`) is presumably still in Approved Ideas.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; send the unsent Outlook
  draft (`outlook_send_mail` is not exposed, section 7b); check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-27 — Interactive fix: broken tables in the insurance draft .docx

- Matt reported both tables in `Insurance-Electrical-Testing-Draft.docx` rendering in Word Online
  as one-character-wide columns. Cause: cells written with auto width and no table grid. Recorded
  in PLAYBOOK section 4.
- Rebuilt with fixed widths (7,966 bytes, zip and XML checks pass). Confirmed first via read_resource
  that the SharePoint copy's text still matched draft.md (no reviewer edits; the 10-27 19:02
  modified time was an autosave on open).
- Replace upload REFUSED: HTTP 423 resourceLocked, because the doc was open in Word. Nothing written;
  the broken copy is still in place. Retry the replace once the doc is closed.

## 2026-10-28 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running. The drafted card
  (`1217369002256411`) is confirmed still in Approved Ideas (last modified 2026-10-23).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
  `outlook_send_mail` is still absent (ToolSearch by exact name), section 7b.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; replace the broken
  insurance .docx once closed in Word (10-27 HTTP 423); send the unsent Outlook draft; check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-29 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). The section is empty, so there
  are no cards to review, no hero images to embed, and no stall clock running. The drafted card
  (`1217369002256411`) is confirmed still in Approved Ideas (last modified 2026-10-23).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: drag that card Approved Ideas -> Waiting Approval; replace the broken
  insurance .docx once closed in Word (10-27 HTTP 423); send the unsent Outlook draft; check the hero PPE.
- Next run should: check Waiting Approval again; start the 5-day stall clock only once a card is there.

## 2026-10-29 — Interactive: alternate hero image for the insurance draft

- On Matt's request, generated `drafts/2026-10-insurance-electrical-testing/hero-v2.jpg` (1376x768,
  581,575 bytes, gemini-3-pro-image-preview, exit 0): loss control engineer and technician reviewing
  closed switchgear. Prompt and alt text appended to image-brief.md. hero.jpg is kept; a human picks
  one before publish. Delivered to Matt via SendUserFile. Not uploaded to SharePoint (size ceiling,
  section 4).

## 2026-10-30 — Weekly Draft (Friday), quiet run: empty queue

- Did: read the playbook, Approved Ideas (`1216997967900169`) and Waiting Approval. Approved Ideas is
  empty; the insurance card (`1217369002256411`) was dragged to Waiting Approval on 10-29. No new
  comments or questions from Matt or Bill on it. No unfinished draft to resume.
- Posted one Asana comment flagging the empty queue. Nothing drafted, no image, no upload,
  no assignment, no email (quiet run).
- Next run should: draft the oldest Approved Ideas card if the Thursday triage promoted one.

## 2026-10-30 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). One card, the insurance post
  (`1217369002256411`), moved in on 10-29. Its Asana history holds only pipeline status notes (all
  under Matt's name) and no genuine reviewer comment or question. The SharePoint doc's last
  modified time is still 2026-10-27 19:02 (the autosave), so no new Word edits.
- Stall clock: day 1 of 5, no nudge due. No hero image arrived since packaging.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
  `outlook_send_mail` is still absent (ToolSearch by exact name), section 7b.
- Still waiting on humans: review the card; replace the broken-table insurance .docx once closed
  in Word (10-27 HTTP 423); send the unsent Outlook draft; check the hero PPE.
- Next run should: check for reviewer comments/edits; stall nudge is due after 2026-11-03 if there
  is still no genuine comment.

## 2026-10-31 — Review Loop, quiet run

- Did: read the playbook and Waiting Approval (`1216997967900170`). One card, the insurance post
  (`1217369002256411`), moved in 10-29. History holds only pipeline status notes (under Matt's name),
  no genuine reviewer comment or question. SharePoint doc last modified still 2026-10-27 19:02, so no
  new Word edits. No hero image arrived since packaging.
- Stall clock: day 2 of 5, no nudge due (due after 2026-11-03 if still no genuine comment).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: review the card; replace the broken-table insurance .docx once closed
  in Word (10-27 HTTP 423); send the unsent Outlook draft; check the hero PPE.
- Next run should: check for reviewer comments/edits; nudge if past 2026-11-03 with no comment.

## 2026-11-01 — Review Loop, quiet run

- Did: read the playbook, Waiting Approval (`1216997967900170`) and the card's Asana history
  (`1217369002256411`). History holds only pipeline status notes (under Matt's name), no genuine
  reviewer comment or question since the 10-29 move.
- SharePoint: earlier entries tracked `Insurance-Electrical-Testing-Draft.docx` (last modified
  10-27 19:02, the broken-table copy). A second file now exists in the Blog folder,
  `What Electrical Testing Do Insurance Companies Expect in Commercial Facilities.docx`
  (id `01W45A5EWLG43YGP42IBB3FB7Z4Z7IOK7Z`, modified 10-29 15:07, just before the card was
  moved), apparently a human replacement. Read it: the full ~2,500-word draft, no visible edits
  or reviewer notes in the extracted text (Word comments would not show in this read).
  Track this file from now on.
- Stall clock: day 3 of 5; nudge due after 2026-11-03 if still no genuine comment.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
  `outlook_send_mail` still absent (ToolSearch by exact name), section 7b.
- Still waiting on humans: review the card; send the unsent Outlook draft; check the hero PPE.
- Next run should: check the new-named .docx and Asana for feedback; nudge if past 11-03.

## 2026-11-02 — Review Loop, quiet run

- Did: read the playbook, Waiting Approval (`1216997967900170`) and the card's Asana history
  (`1217369002256411`). Newest story is the 10-30 pipeline note (under Matt's name); no genuine
  reviewer comment or question. The card's `modified_at` is 11-02 12:21 UTC but no new story
  explains it. Tracked doc `What Electrical Testing Do Insurance Companies Expect in Commercial
  Facilities.docx` (`01W45A5EWLG43YGP42IBB3FB7Z4Z7IOK7Z`) last modified still 10-29 15:07, so no
  new Word edits. No hero image arrived since packaging.
- Stall clock: day 4 of 5 since the 10-29 move; no nudge due yet (due after 2026-11-03 if still
  no genuine comment).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: review the card; send the unsent Outlook draft; check the hero PPE.
- Next run should: check for feedback; post the one stall nudge (Asana comment tagging Matt and
  Bill, plus email if `outlook_send_mail` exists) if past 11-03 with no genuine comment.

## 2026-11-03 — Review Loop, quiet run

- Did: read the playbook, Waiting Approval (`1216997967900170`) and the card's Asana history
  (`1217369002256411`). Newest story is still the 10-30 pipeline note (under Matt's name); no genuine
  reviewer comment or question. No hero image arrived since packaging (hero.jpg and hero-v2.jpg are
  both in git; the pick between them is still a human call).
- SharePoint: tracked doc `What Electrical Testing Do Insurance Companies Expect in Commercial
  Facilities.docx` (`01W45A5EWLG43YGP42IBB3FB7Z4Z7IOK7Z`) now shows lastModified 2026-11-02 17:24 UTC
  (was 10-29 15:07), so someone saved it. I read it: body text matches `draft.md` (including the
  `[[internal link: ...]]` placeholders). Word comments and tracked changes do not appear in this read,
  so I cannot tell whether the save carried feedback. Nothing actionable, so I did not guess at
  revisions. A person opening the doc in Word will see any markup.
- Stall clock: day 5 since the 10-29 move, so the more-than-5-days threshold is not yet met. A recent
  human save also suggests review is under way. Nudge due from 2026-11-04 only if there is still no
  genuine comment. No prior nudge on the card.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
  `outlook_send_mail` still absent from the tool catalog (§7b).
- Still waiting on humans: review the card and post feedback in Asana (or tell us what the 11-02 Word
  edit was); send the unsent Outlook draft; check the hero PPE and pick hero.jpg or hero-v2.jpg.
- Next run should: check for feedback; post the one stall nudge (Asana comment tagging Matt and Bill,
  plus email if `outlook_send_mail` exists) if past 11-03 with no genuine comment.

## 2026-11-04 — Review Loop, stall nudge posted

- Did: read the playbook, Waiting Approval (`1216997967900170`) and the card's Asana history
  (`1217369002256411`). Newest story before this run was the 10-30 pipeline note; no genuine
  reviewer comment or question. Tracked doc read (id `01W45A5EWLG43YGP42IBB3FB7Z4Z7IOK7Z`): body
  unchanged in substance, the read returns no modified time, comments or tracked changes, so the
  11-02 save remains unexplained. No hero image arrived since packaging.
- Stall: day 6 since the 10-29 move, no genuine comment, no prior nudge. Posted ONE Asana comment
  (story `1220210860452966`) tagging Matt and Bill. Next nudge no sooner than 2026-11-11.
- Email: NOT sent. `outlook_send_mail` is still absent from the tool catalog (ToolSearch by exact
  name), section 7b. The Asana comment is the only nudge, and it reaches nobody by notification
  because it is authored as Matt.
- Not done, by design: no revisions, no SharePoint save, no revision email.
- Still waiting on humans: review the card; expose the Outlook send tools in the claude.ai
  connector settings; send the unsent Outlook draft; check hero PPE and pick hero.jpg or hero-v2.jpg.
- Next run should: check for feedback; do not re-nudge before 11-11.

## 2026-11-05 — Review Loop, quiet run

- Did: read the playbook, Waiting Approval (`1216997967900170`; one card, `1217369002256411`, card
  modified_at 11-04 12:39 UTC = the 11-04 nudge) and the card's full Asana history. Newest story is
  the 11-04 pipeline stall nudge (under Matt's name); no genuine reviewer comment or question since.
- SharePoint: tracked doc `What Electrical Testing Do Insurance Companies Expect in Commercial
  Facilities.docx` (`01W45A5EWLG43YGP42IBB3FB7Z4Z7IOK7Z`) lastModified still 2026-11-02 17:24 UTC, so
  no new Word edits since the last check. No hero image arrived since packaging.
- Stall: day 7 since the 10-29 move; nudge already posted 11-04 (story `1220210860452966`). Next
  nudge no sooner than 2026-11-11.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
  `outlook_send_mail` still absent (ToolSearch by exact name), section 7b.
- Still waiting on humans: review the card; expose the Outlook send tools in the claude.ai connector
  settings; send the unsent Outlook draft; check hero PPE and pick hero.jpg or hero-v2.jpg.
- Next run should: check for feedback; do not re-nudge before 11-11.

## 2026-11-06 — Weekly Draft, quiet run (empty queue)

- Did: read the playbook, Approved Ideas (`1216997967900169`) and Waiting Approval
  (`1216997967900170`) — both empty. Checked drafts/: no unfinished topic from a prior run. The
  insurance card (`1217369002256411`) moved Waiting Approval → Approved Blogs on 2026-11-05 16:02 UTC
  (human action). No direct questions from Matt or Bill in its history.
- Posted one Asana comment on that card flagging the empty queue. Throttle working, not a failure.
- Not done, by design: no draft, no image, no upload, no assignment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish.
- Next run should: take the oldest Approved Ideas card if any; otherwise stay quiet.

## 2026-11-06 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. The insurance card
  (`1217369002256411`) was moved to Approved Blogs on 2026-11-05 (human action), so there is nothing
  to review, revise, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish; expose Outlook send tools (§7b).
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-07 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert. The insurance card (`1217369002256411`) is in Approved Blogs
  (human move 2026-11-05).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish; expose Outlook send tools (§7b).
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-08 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert. The insurance card (`1217369002256411`) remains in Approved
  Blogs (human move 2026-11-05).
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish; expose Outlook send tools (§7b).
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-09 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Approved Ideas
  (`1216997967900169`) also empty. Nothing to review, revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish; expose Outlook send tools (§7b).
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-10 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish; expose Outlook send tools (§7b).
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-11 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Approved Ideas
  (`1216997967900169`) also empty. Nothing to review, revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish; expose Outlook send tools (§7b).
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-12 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Noted: `mcp__Microsoft-365__outlook_send_mail` IS now present in this session's tool catalog
  (ToolSearch by exact name returned its schema). Not exercised — quiet run, no email due. The
  §7b "send tools absent" diagnosis may be out of date; the next run with a real handoff should
  use it and record whether the send returns success.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email.
- Still waiting on humans: promote a topic at Thursday triage; hero pick/PPE check on the insurance
  post before publish.
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-13 — Weekly Draft (Friday), quiet run: empty queue

- Did: read the playbook, Approved Ideas (`1216997967900169`) and Waiting Approval
  (`1216997967900170`). Both are empty. Checked drafts/: no unfinished topic from a prior run.
  Read the history of the last active card (`1217369002256411`, insurance post, published
  2026-11-09 and now in Posted Blogs). It has no direct question from Matt or Bill.
- Posted one Asana comment on that card flagging the empty queue (story `1220520276530347`).
  This is the throttle working, not a failure.
- Not done, by design: no draft, no image, no upload, no assignment, no email (quiet run).
- Still waiting on humans: promote a topic at Thursday triage.
- Next run should: draft the oldest Approved Ideas card, if there is one. `outlook_send_mail`
  was seen present on 11-12; the first real handoff should use it and record the result.

## 2026-11-13 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email (quiet run).
- Still waiting on humans: promote a topic at Thursday triage.
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-14 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email (quiet run).
- Still waiting on humans: promote a topic at Thursday triage.
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-15 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email (quiet run).
- Still waiting on humans: promote a topic at Thursday triage.
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-16 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email (quiet run).
- Still waiting on humans: promote a topic at Thursday triage.
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-17 — Review Loop, quiet run (Waiting Approval empty)

- Did: read the playbook and Waiting Approval (`1216997967900170`) — no cards. Nothing to review,
  revise, hero-embed, or stall-alert.
- Not done, by design: no revisions, no SharePoint save, no Asana comment, no email (quiet run).
- Still waiting on humans: promote a topic at Thursday triage.
- Next run should: check Waiting Approval; stay quiet if empty.

## 2026-11-17 — Weekly Draft, NFPA 99 hospital testing drafted and handed off

- Did: read the playbook, Approved Ideas (`1216997967900169`, one card) and Waiting Approval
  (`1216997967900170`, empty). No unfinished draft in drafts/, no questions from Matt or Bill on the
  card. Drafted card `1217417678444119` as "What Electrical Testing Does NFPA 99 Require in
  Hospitals?" in `drafts/2026-11-nfpa-99-hospital-electrical-testing/` (draft.md ~2,550 body words,
  sources.md, image-brief.md, linkedin.md 175-word body, hero.jpg 1376x768 via
  gemini-3-pro-image-preview, exit 0). Pushed to the shared branch (b152ed7, verified ancestor).
  Draft, hero and LinkedIn delivered with SendUserFile.
- Self-check: zero em dashes (draft and LinkedIn body), no banned phrases ("elevators" is literal),
  4 internal link placeholders, mid-article CTA after the interval table, Misconceptions and Recent
  trends present. No chart (no comparable numeric series; the interval table carries it).
- Research limits: WebFetch could not resolve any external host (ENOTFOUND, session network policy),
  so claims were checked via WebSearch extracts only. Starred items in sources.md need a check
  against the code text. The card's "2027 edition now published" could not be confirmed and the
  draft does not claim it.
- SharePoint: three-part-plus-styles/numbering .docx (docx npm lib, stripped), text only, no
  embedded hero, 9,808 bytes; zip and XML checks passed; tables fixed-width. Uploaded as
  `NFPA-99-Hospital-Electrical-Testing-Draft.docx` (itemId `01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`),
  expectedBytes matched, stored 18,536 bytes (larger than sent: good-upload signal).
- Handoff: Matt assigned, Bill follower, review comment (story `1220638785697794`) and state comment
  (`1220638785697802`) posted. Handoff email SENT via `outlook_send_mail` (returned "Email sent to
  2 recipient(s)"). First real send since the tool appeared; §7b's "send tools absent" is out of
  date.
- Still waiting on humans: drag the card Approved Ideas -> Waiting Approval; hero PPE check
  (generator enclosure doors rendered open); spot-check starred sources.
- Next run should: not redraft. Review Loop picks it up once dragged.

## 2026-11-18 — Review Loop, BLOCKED: Asana connector failed to connect

- Did: read the playbook and this ledger. Last check was 2026-11-17, when Weekly Draft handed off
  the NFPA 99 card (`1217417678444119`). The Asana MCP server failed to connect at session start
  (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Retried three times over about a minute, still down.
  This is a transient failure under §5: no Asana reads or writes were made this run.
- What could not be checked: whether the card was dragged into Waiting Approval, any new Asana
  comments or questions from Matt or Bill, and the stall alert (that card is only one day old,
  so no nudge was due anyway).
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) now reports 23,078 bytes, up from 18,536 at upload. Its
  body text, read through the connector's PDF conversion, still matches `draft.md`: sampled
  sentences all match and no edited prose was found. The size change may be Word Online
  metadata from someone opening the file, or Word comments or tracked changes, which the text
  read cannot show. Not treated as feedback.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
  `outlook_send_mail` is present in the tool catalog.
- Next run should: retry Asana and read the NFPA 99 card's section and comments since
  2026-11-17. Ask on the card whether the docx size change means Word comments were left that
  the PDF-text read cannot see.

## 2026-11-19 — Review Loop, BLOCKED again: Asana connector failed to connect (2nd day)

- Did: read the playbook and this ledger. The last check was 2026-11-18, and that run was also
  blocked on Asana. The Asana MCP server failed at session start with the same error, HTTP 410
  / CLIENT_HTTP_NOT_IMPLEMENTED. I retried four times over a few minutes and it stayed down.
  `ListConnectors` shows Asana `connected: true, enabledInChat: true` at org level, so this is
  the session-side dial failing, not a toggle. Treated as transient under §5. No Asana reads or
  writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) is unchanged since the last check. It is still 23,078
  bytes, last modified 2026-11-17T20:59Z. No new Word-doc edits.
- What could not be checked: the NFPA 99 card's (`1217417678444119`) section and any reviewer
  comments or questions since 2026-11-17. No stall nudge was due either way: the handoff was
  2026-11-17, so the card is at most 2 days old against the 5-day rule.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- Next run should: retry Asana, then read the NFPA 99 card's section and its comments since
  2026-11-17. The 11-18 follow-up still stands: ask on the card whether the docx size change
  (18,536 -> 23,078) means Word comments were left that the PDF-text read cannot see. If Asana
  is still down on 11-20, a human should reconnect the Asana connector in claude.ai settings.

## 2026-11-20 — Weekly Draft (Friday), BLOCKED: Asana connector failed to connect (3rd day)

- Did: read the playbook and this ledger. The Asana MCP server failed at session start with the
  same error as on 11-18 and 11-19 (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). I retried five
  times over about two minutes with backoff, and it stayed down. `ListConnectors` shows Asana
  `connected: true, enabledInChat: true`, so the connection works at org level and only the
  session-side dial is failing. Under §5 this is transient. No Asana reads or writes were made.
- Checked drafts/: there is no unfinished draft. The newest one is
  `2026-11-nfpa-99-hospital-electrical-testing`, which was finished and handed off on 11-17. It
  has draft, sources, image-brief, linkedin and hero.jpg.
- Not done: no topic was drafted. Asana is the state machine, so I cannot read Approved Ideas
  (`1216997967900169`) and will not guess a topic from the repo. No image, no upload, no
  assignment and no email were made. An email is only sent at a real handoff.
- Could not check: what is in the Approved Ideas queue, whether the NFPA 99 card
  (`1217417678444119`) was dragged into Waiting Approval, and any questions from Matt or Bill
  since 11-17.
- HUMAN ACTION NEEDED: Asana has been unreachable from Routine sessions for three days in a
  row. Reconnect it, or disconnect and reconnect it, in claude.ai connector settings. Then fire
  `Blog: Weekly Draft` manually, or let the next run pick it up.
- Next run should: retry Asana, draft the oldest Approved Ideas card if there is one, read the
  NFPA 99 card's comments, and carry forward the 11-18 docx-size question.

## 2026-11-20 — Review Loop, BLOCKED: Asana connector failed to connect (4th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-19, which was
  also blocked on Asana. The Asana MCP server failed at session start with the same error as
  on 11-18, 11-19 and this morning's Weekly Draft (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). I
  retried it several times over a few minutes and it stayed down. `ListConnectors` shows Asana
  `connected: true, enabledInChat: true`, so the org-level connection works and only the
  session-side dial fails. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) was last modified 2026-11-17T20:59Z, so it is
  unchanged. There are no new Word-doc edits.
- Could not check: the NFPA 99 card's (`1217417678444119`) section, any reviewer comments or
  questions since 2026-11-17, or hero-image status on the card. No stall nudge was due: the
  handoff was 2026-11-17, so the card is 3 days old against the 5-day rule.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect and reconnect). Every Asana-dependent stage has been dark since 11-18.
- Next run should: retry Asana, then read the NFPA 99 card's section and comments since
  2026-11-17. Carry forward the 11-18 docx-size question (18,536 -> 23,078 bytes). The 5-day
  stall threshold for that card falls on 2026-11-22.

## 2026-11-21 — Review Loop, BLOCKED: Asana connector failed to connect (5th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-20, which was
  also blocked on Asana. The Asana MCP server failed at session start with the same error
  (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Three reconnect attempts with backoff all failed.
  `ListConnectors` still shows Asana `connected: true, enabledInChat: true`. Under §5 this is
  transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) was last modified 2026-11-17T20:59Z. It is unchanged,
  so there are no new Word-doc edits.
- Mail check: no replies from Matt or Bill to the 11-17 handoff email. The only hits for
  "NFPA 99" since 11-17 are the sent handoff itself.
- Stall alert: not due. The handoff was 2026-11-17, so the card is 4 days old against the
  5-day rule. No nudge was sent. The card's comment history could not be read anyway.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect and reconnect). Every Asana-dependent stage has been dark since 11-18.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and comments since 2026-11-17. If there is no genuine reviewer comment, the stall
  threshold is passed from 2026-11-22: send one nudge (Asana comment plus email), after first
  checking the card history for an earlier nudge. Carry forward the 11-18 docx-size question
  (18,536 -> 23,078 bytes).

## 2026-11-22 — Review Loop, BLOCKED: Asana connector failed to connect (6th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-21, which was
  also blocked on Asana. The Asana MCP server failed at session start with the same error
  (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED), and three more reconnect attempts with backoff also
  failed. `ListConnectors` still shows Asana `connected: true, enabledInChat: true`. Under §5
  this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) is still 23,078 bytes, the same as at every check
  since 11-18. There are no new Word-doc edits.
- Mail check: the only "NFPA 99" mail since 11-17 is the 11-17 handoff email (the sent copy and
  the received copy). Neither Matt nor Bill has replied.
- Stall alert: not sent. The handoff email went out 2026-11-17T20:54Z, so at this run (about
  12:30Z) the card is about 4.6 days old, which is short of the "more than 5 days" rule. The
  card's section and comment history could not be read anyway, so a nudge could not be checked
  against an earlier one.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18, and
  that includes the 11-20 Friday draft.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment, the card
  is past 5 days, so send one nudge (an Asana comment plus an email), after first checking the
  card history for an earlier nudge. Carry forward the 11-18 docx-size question (18,536 ->
  23,078 bytes).

## 2026-11-23 — Review Loop, BLOCKED: Asana connector failed to connect (7th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-22, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Several reconnect attempts with backoff also
  failed. `ListConnectors` still shows Asana `connected: true, enabledInChat: true`. Under §5
  this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) is still 23,078 bytes, unchanged since 11-18. There
  are no new Word-doc edits.
- Mail check: the only "NFPA 99" mail since 11-17 is the 11-17 handoff email (the sent copy
  and the received copy). Neither Matt nor Bill has replied.
- Stall alert: not sent through the pipeline. The card is now about 5.7 days past handoff, so
  it is past the 5-day threshold. But §8 needs the card's section and comment history to
  confirm it is in Waiting Approval, has no reviewer comment and has had no earlier nudge, and
  Asana could not be read. The run's push notification to the routine owner says the card is
  waiting, so the stall is visible anyway.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18, and
  that includes the 11-20 Friday draft. The NFPA 99 draft is also still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes).

## 2026-11-24 — Review Loop, BLOCKED: Asana connector failed to connect (8th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-23, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Repeated reconnect attempts with backoff
  also failed. Under §5 this is transient. No Asana reads or writes were made.
- Note: `mcp__Microsoft-365__outlook_send_mail` IS present in this session's tool catalog, so
  the §7b "send tool not exposed" gap appears fixed. Nothing was sent because nothing was due.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) was last modified 2026-11-17T20:59Z. It is unchanged,
  so there are no new Word-doc edits.
- Mail check: the only "NFPA 99" mail since 11-17 is the 11-17 handoff email (the sent copy
  and the received copy). There is no blog mail from Bill since 11-17.
- Stall alert: not sent. The card is about 6.7 days past handoff, which is past the 5-day rule.
  But §8 needs the card's section and comment history to confirm it is in Waiting Approval,
  has no reviewer comment, and has had no earlier nudge. Asana could not be read. The run's
  push notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18, and
  that includes the 11-20 Friday draft. The NFPA 99 draft is also still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes).

## 2026-11-25 — Review Loop, BLOCKED: Asana connector failed to connect (9th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-24, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Repeated reconnect attempts with backoff
  also failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) is still 23,078 bytes, unchanged since 11-18. There
  are no new Word-doc edits.
- Mail check: the only "NFPA 99" mail since 11-17 is the 11-17 handoff email (sent and
  received copies). Bill's mail since 11-17 is unrelated to the blog (a 1:1 invite, a DNS
  request, a forwarded business review). Neither Matt nor Bill has replied about the draft.
- Stall alert: not sent through the pipeline. The card is about 7.7 days past handoff, which
  is past the 5-day rule. But §8 needs the card's section and comment history to confirm it is
  in Waiting Approval, has no reviewer comment, and has had no earlier nudge. Asana could not
  be read. The run's push notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18, and
  that includes the 11-20 Friday draft. The NFPA 99 draft is also still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes).

## 2026-11-26 — Review Loop, BLOCKED: Asana connector failed to connect (10th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-25, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Three reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) is still 23,078 bytes, last modified
  2026-11-17T20:59Z. It is unchanged, so there are no new Word-doc edits.
- Mail check: there is no "NFPA 99" or "blog" mail since 11-24. Neither Matt nor Bill has
  replied about the draft.
- Stall alert: not sent through the pipeline. The card is about 8.7 days past handoff. But §8
  needs the card's section and comment history to confirm it is in Waiting Approval, has no
  reviewer comment, and has had no earlier nudge, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18, and
  that includes the 11-20 Friday draft. Tomorrow's Friday draft (11-27) will also block unless
  this is fixed. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes).

## 2026-11-27 — Weekly Draft (Friday), BLOCKED: Asana connector failed to connect (11th run in a row)

- Did: read the playbook and this ledger. The Asana MCP server failed at session start with the
  same error as every run since 11-18 (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Six reconnect
  attempts over several minutes all failed. `ListConnectors` still shows Asana
  `connected: true, enabledInChat: true`. Under §5 this is transient. No Asana reads or writes
  were made.
- Checked drafts/: there is no unfinished draft. The newest one is still
  `2026-11-nfpa-99-hospital-electrical-testing`, which was handed off on 11-17.
- Mail check (M365 worked): there is no mail containing "blog" since 11-24 and no mail from
  Bill since 11-24, so there are no reviewer questions to answer by email.
- `mcp__Microsoft-365__outlook_send_mail` is present in this session. Nothing was sent because
  there was no handoff.
- Not done: no topic was drafted. Asana is the state machine, so Approved Ideas
  (`1216997967900169`) could not be read and a topic was not guessed. No image, no .docx, no
  upload, no assignment, no Asana comment and no email were made. This is the second Friday
  draft lost to the outage (11-20 and 11-27).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Then fire `Blog: Weekly Draft` manually, because the next
  scheduled draft run is 12-04. The NFPA 99 card (`1217417678444119`) has also been waiting
  on review for about 10 days.
- Next run should: retry Asana, draft the oldest Approved Ideas card if there is one, and read
  the NFPA 99 card's comments. Note that the prompt's ~18 KB .docx limit conflicts with §4's
  ~10 KB damage threshold. The 11-17 doc was 18.5 KB, then 23 KB, so check that it opens.

## 2026-11-27 — Review Loop, BLOCKED: Asana connector failed to connect (12th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-26, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Repeated reconnect attempts with backoff
  also failed. `ListConnectors` still shows Asana `connected: true, enabledInChat: true`.
  Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) was last modified 2026-11-17T20:59Z. It is unchanged,
  so there are no new Word-doc edits.
- Mail check: there is no mail containing "blog" and no mail from Bill since 11-26. No
  reviewer feedback or questions arrived by email.
- Stall alert: not sent through the pipeline. The card is about 10 days past handoff. But §8
  needs the card's section and comment history to confirm it is in Waiting Approval, has no
  reviewer comment, and has had no earlier nudge, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-11-28 — Review Loop, BLOCKED: Asana connector failed to connect (13th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-27, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Repeated reconnect attempts with backoff
  also failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) is still 23,078 bytes. A search for NFPA 99 files
  modified since 11-18 found nothing in the Blog folder, so there are no new Word-doc edits.
  No new files have appeared in the Blog folder.
- Mail check: there is no mail from Bill since 11-27. The only "blog" mail since then is
  vendor marketing. No reviewer feedback or questions arrived by email.
- Hero image: `drafts/2026-11-nfpa-99-hospital-electrical-testing/hero.jpg` has been in git
  since 11-17. Nothing new arrived.
- Stall alert: not sent through the pipeline. The card is about 11 days past handoff. But §8
  needs the card's section and comment history to confirm it is in Waiting Approval, has no
  reviewer comment, and has had no earlier nudge, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-11-29 — Review Loop, BLOCKED: Asana connector failed to connect (14th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-28, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Four reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): a search for NFPA 99 files modified since 11-18 found nothing
  in the Blog folder, so `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) has no new Word-doc edits.
- Mail check: no mail from Bill and no mail containing "blog" since 11-28. No reviewer feedback
  or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- Stall alert: not sent through the pipeline. The card is about 12 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-11-30 — Review Loop, BLOCKED: Asana connector failed to connect (15th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-29, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Three reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): a search for NFPA 99 files modified since 11-18 found nothing
  in the Blog folder, so `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) has no new Word-doc edits.
- Mail check: no mail from Bill and no mail containing "blog" since 11-29. No reviewer feedback
  or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- Stall alert: not sent through the pipeline. The card is about 13 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost, and 12-04 will be the third if this is not
  fixed. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-12-01 — Review Loop, BLOCKED: Asana connector failed to connect (16th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-11-30, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Five reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): a search for NFPA 99 files modified since 11-18 found nothing
  in the Blog folder, so `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) has no new Word-doc edits.
- Mail check: no mail from Bill and no mail containing "blog" since 11-30. No reviewer feedback
  or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- Stall alert: not sent through the pipeline. The card is about 14 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost, and 12-04 will be the third if this is not
  fixed. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-12-02 — Review Loop, BLOCKED: Asana connector failed to connect (17th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-12-01, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Three reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): a search for NFPA 99 files modified since 11-18 found nothing
  in the Blog folder, so `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) has no new Word-doc edits.
- Mail check: no mail from Bill and no mail containing "blog" since 12-01. No reviewer feedback
  or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- NEW, worth correcting in §7b: `mcp__Microsoft-365__outlook_send_mail` IS present in this
  session's tool catalog (ToolSearch by exact name returned its schema). §7b says the send tools
  are absent. Not used this run, because there was no handoff and the stall nudge could not be
  checked against the card's history. The next run with a real handoff should try it, and if
  it returns success, update §7b.
- Stall alert: not sent through the pipeline. The card is about 15 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost, and 12-04 will be the third if this is not
  fixed. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-12-03 — Review Loop, BLOCKED: Asana connector failed to connect (18th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-12-02, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Two reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): a search for NFPA 99 files modified since 11-18 found nothing
  in the Blog folder, so `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) has no new Word-doc edits.
- Mail check: no mail from Bill and no mail containing "blog" since 12-02. No reviewer feedback
  or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- `outlook_send_mail` is still present in the tool catalog (see the 12-02 note on §7b). Not
  used, because there was no handoff and no stall nudge could be checked against Asana.
- Stall alert: not sent through the pipeline. The card is about 16 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The run's push
  notification to the routine owner flags the wait instead.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Every Asana-dependent stage has been dark since 11-18. Two
  Friday drafts (11-20 and 11-27) have been lost, and tomorrow's (12-04) will be the third if
  this is not fixed today. The NFPA 99 draft is still waiting on review.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If there is no genuine reviewer comment and no
  earlier nudge, send one nudge (an Asana comment plus an email). Carry forward the 11-18
  docx-size question (18,536 -> 23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-12-04 — Weekly Draft (Friday), BLOCKED: Asana connector failed to connect (19th run in a row)

- Did: read the playbook and this ledger. The Asana MCP server failed at session start with the
  same error as every run since 11-18 (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Five reconnect
  attempts over a few minutes also failed. `SearchMcpRegistry` still shows Asana
  `connected: true, enabledInChat: true` with an empty tool list. Under §5 this is transient. No
  Asana reads or writes were made.
- Checked drafts/: there is no unfinished draft. The newest one is still
  `2026-11-nfpa-99-hospital-electrical-testing`, which was handed off on 11-17.
- Mail check (M365 worked): no mail containing "blog" and no mail from Bill since 12-03. There
  are no reviewer questions to answer by email.
- Not done: no topic was drafted. Asana is the state machine, so Approved Ideas
  (`1216997967900169`) could not be read and a topic was not guessed. No image, no .docx, no
  upload, no assignment, no Asana comment and no email were made. This is the third Friday
  draft lost to the outage (11-20, 11-27 and 12-04).
- HUMAN ACTION NEEDED: reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). Then fire `Blog: Weekly Draft` manually rather than waiting for
  12-11. The NFPA 99 card (`1217417678444119`) has been waiting on review for 17 days.
- Next run should: retry Asana, draft the oldest Approved Ideas card if there is one, and read
  the NFPA 99 card's comments. The conflict is still open: the prompt says ~18 KB for a .docx
  and §4 says ~10 KB.

## 2026-12-04 — Review Loop, BLOCKED: Asana connector failed to connect (20th run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-12-03, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Four reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- NEW, SharePoint: `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) now shows `lastModifiedDateTime`
  2026-12-03T15:59Z. Yesterday's run checked before that time. Someone opened or saved the
  doc. This run read the doc text and diffed it word by word against `draft.md`. The body text
  is unchanged, and the only differences are the list numbers that Word's numbering leaves out
  of the extracted text. The table and the LinkedIn section were read and match too. The
  connector's text extraction does NOT show Word comments or tracked-change markup, so if a
  reviewer left comments in the doc, this run cannot see them. The search tool does not say
  who saved the file (an author filter on "Concannon" returned nothing).
- Mail check (M365 worked): no mail containing "blog" and no mail from Bill since 12-03. No
  reviewer feedback or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- Stall alert: not sent through the pipeline. The card is about 17 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The 12-03 save
  may mean someone is reviewing. The run's push notification to the routine owner flags it.
- Not done: no revision (no text change to make), no SharePoint save, no Asana comment, no
  email (nothing to hand off).
- HUMAN ACTION NEEDED: (1) reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). It has been down since 11-18. (2) If Matt or Bill left
  feedback as Word comments in the SharePoint doc on 12-03, also put it in an Asana comment
  or an email to Matt. The pipeline cannot read Word comments.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17. If the SharePoint doc's modified time moves past
  2026-12-03T15:59Z, diff the text again. Carry forward the docx-size question (18,536 ->
  23,078 bytes, above the §4 ~10 KB damage threshold).

## 2026-12-05 — Review Loop, BLOCKED: Asana connector failed to connect (21st run in a row)

- Did: read the playbook and this ledger. The last Review Loop check was 2026-12-04, and that
  run was also blocked on Asana. The Asana MCP server failed at session start with the same
  error (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Three reconnect attempts with backoff also
  failed. Under §5 this is transient. No Asana reads or writes were made.
- SharePoint check (M365 worked): `NFPA-99-Hospital-Electrical-Testing-Draft.docx`
  (`01W45A5EQU6QUSGHKWPNAITMYGYTY74N2N`) still shows `lastModifiedDateTime`
  2026-12-03T15:59Z, the same as yesterday's check. No new Word-doc edits.
- Mail check: no mail from Bill since 12-04. The only "blog" match was a WhatConverts
  newsletter. No reviewer feedback or questions arrived by email.
- Hero image: `hero.jpg` has been in git since 11-17. Nothing new arrived.
- Stall alert: not sent through the pipeline. The card is about 18 days past handoff, but §8
  needs the card's section and comment history, and Asana could not be read. The run's push
  notification to the routine owner flags it.
- Not done: no revision, no SharePoint save, no Asana comment, no email (nothing to hand off).
- HUMAN ACTION NEEDED: (1) reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). It has been down since 11-18. (2) If feedback was left as Word
  comments in the SharePoint doc on 12-03, also put it in an Asana comment or an email. The
  pipeline cannot read Word comments.
- Next run should: retry Asana. If it connects, read the NFPA 99 card's (`1217417678444119`)
  section and its comments since 2026-11-17, and nudge once if there is no genuine reviewer
  comment and no earlier nudge. If the doc's modified time moves past 2026-12-03T15:59Z, diff
  the text again. Carry forward the docx-size question (18,536 -> 23,078 bytes, above the §4
  ~10 KB damage threshold).

## 2026-12-05 — Publish, BLOCKED: Asana failed to connect AND Novamira needs sign-in

- Did: read the playbook and this ledger. Before this, the last Publish entry here is from
  2026-10-05. The Asana MCP server failed at session start with the same error as the Review
  Loop runs (HTTP 410 / CLIENT_HTTP_NOT_IMPLEMENTED). Three reconnect attempts with backoff
  also failed. Under §5 this is transient.
- NEW blocker: `novamira-chelectric-com` reconnected with its stored sign-in and **the sign-in
  was refused**. The WordPress connector needs a human to sign in again. Even with Asana back,
  this run could not have checked WordPress for live slugs or published anything.
- Not done: Approved Blogs was not read, so no card was checked. No WordPress query, no
  upload, no publish, no Asana comment or description update, no card move, no draft
  front-matter change. Nothing was published.
- Repo picture (read from git only, NOT the card stage): two drafts are `status: published`
  (flood, NFPA 70E second-person). Four drafts have a hero image and are not marked published:
  panel-schedule-compliance, insurance-electrical-testing (`hero.jpg` + `hero-v2.jpg`, so a
  human must say which one ships), nfpa-70e-70b-osha-general-duty-clause and
  nfpa-99-hospital-electrical-testing. Whether any of these is in Approved Blogs is unknown.
- HUMAN ACTION NEEDED: (1) reconnect the Asana connector in claude.ai connector settings
  (disconnect, then reconnect). It has been down since 11-18. (2) Sign in to the
  novamira-chelectric-com connector again in claude.ai connector settings.
- Next run should: retry both. If Asana connects, list Approved Blogs
  (`1216997967900172`), skip chores, and for each blog card check WordPress for the slug and
  title BEFORE any write. For the insurance post, do not pick between `hero.jpg` and
  `hero-v2.jpg` without a human saying which one.
