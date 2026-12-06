# Data catch-up: Greensboro, Stokes, Vance, Chatham (Dec 6, 2026)

Mode: pair. This is everything that has to be archived, reviewed or retrieved to make the site current as of Sun,
Dec 6, 2026. Everything here is in `data/` (not human-led), except the Stokes vocabulary question in 2a, which is
Domain (`src/DcLedger.Domain/Enums.cs`, human-led).

## Where things stand

- **Stale on the live site:** Greensboro (last checked Nov 17), Stokes and Vance (both Nov 15). A manual check stays
  fresh for 7 days (`Freshness.ManualStaleAfter`), so **the flags clear only when a person checks each one and
  commits `last_manual_check_utc`**. No PR can clear them without that check, and the timestamp must never be set
  ahead of time (data/README.md, "Entering a manual jurisdiction").
- **Nothing from the Nov 25 worklist was merged.** `main` is still at `bd10d68` (Nov 24), and the last
  `archive-document` run was Nov 17.
- **Ingest is healthy.** The last runs were green on Dec 6, and Chatham has two open review issues: #169 (Nov 30) and
  #173 (Dec 7).
- **Keeping them fresh:** Vance's extension expires Dec 13 and Greensboro votes Dec 15, so plan a second round of
  checks around Dec 12–14, which also keeps the 7-day window from lapsing.

## What this PR already does

| File | State |
|---|---|
| `data/events/chatham-board-of-commissioners-2026-11-30.yaml` + its document | From #169, with real ingest hashes. **`title` is `TODO(human)`**; validation fails until it's filled |
| `data/events/chatham-board-of-commissioners-2026-12-07.yaml` + its document | From #173. **Publish-or-not decision and `title` are `TODO(human)`** |
| `data/jurisdictions/{greensboro,stokes,vance}.yaml` | A `TODO(human)` comment where `last_manual_check_utc` gets stamped |
| this file | The worklist below |

---

## 0. Archive batch (one sitting, about 10 minutes)

These hosts served the archive workflow before, or have never been tried. The fetcher enforces robots.txt itself, so
a refusal simply fails the run: then save the page in a browser and use `--file`. Run with your own `gh` (or from
Actions → archive-document), then paste each printed `documents/` record into this branch.

```sh
w() { gh workflow run archive-document.yml -R TooSmoove/dcledger -f url="$1" -f source-type="$2"; }
# Stokes, Nov 23 agreement (2a)
w "https://www.wxii12.com/article/stokes-county-data-center-agreement/74514276" news
w "https://www.wunc.org/2026-11-23/stokes-county-commissioners-approve-15-year-agreement-for-project-delta" news
# Stokes: the county's own notice of the updated agreement, as republished on EIN Presswire (Nov 19). See the 2a note
w "https://www.einnews.com/pr_news/957606518/updated-project-delta-development-agreement" official
# Stokes: county public-notice page (Dec 7 organizational meeting). robots.txt for co.stokes.nc.us is unverified
w "https://www.co.stokes.nc.us/departments/public_notices.php" official
# Vance: re-archive the extension story to capture "The extension will expire Dec. 13." (3a)
w "https://wizs.com/vance-commissioners-vote-to-extend-data-center-moratorium/" news
# Greensboro: Dec 15 vote on widening the moratorium (1b)
w "https://www.wfae.org/2026-12-02/greensboro-considers-expanding-data-center-moratorium" news
```

`TODO(human)`: the EIN copy is the county's text on a third party's host. Decide whether `source_type: official` is
honest for it, or whether it's `news` with a comment saying whose words it carries. It's the first republished
official copy in the ledger, so the choice sets the precedent.

---

## 1. Greensboro: stale since Nov 17

**1a. Manual check (clears the flag).** eSCRIBE City Council calendar, next 30 days, in a browser. Then stamp
`last_manual_check_utc` (the `TODO(human)` in `data/jurisdictions/greensboro.yaml`).

**1b. Dec 15 meeting: vote on widening the moratorium.** WFDD/WFAE (Dec 2) reports a proposal to extend the moratorium
to all data centers regardless of power demand, for another six months, with a council vote on Dec 15.
- **Event:** the Dec 15 City Council meeting should already be on the eSCRIBE calendar. Its `Meeting.aspx?Id=…` gives
  `platform_meeting_id`. If the agenda is posted, save it in a browser (`--file`, official) and record the event as
  `confirmed_official`. If not yet, the WFAE story supports a `reported_news` event that you raise to
  `confirmed_official` once the agenda is up (usually the week before).
- `TODO(human)`: is a Dec 15 vote to *widen and extend* a moratorium `next_on: 2026-12-15` on
  `greensboro-moratorium-2026-08-18`? ADR-0010 says only a date a document in that action's `document_ids` states, and
  a news report's date keeps the action `reported_news`. That action is `confirmed_official`, so the event alone is
  probably the right record until an official document gives the date. Your call.
- Extending past 61 days total requires a G.S. 160D-601 published notice 10–25 days before the hearing. Search
  NCNotices.com for "Greensboro" + "moratorium": a notice is an official document that states the date.

**1c. Still open from #112:** the adopted 180-day ordinance. Look again while you're in eSCRIBE.

---

## 2. Stokes County: stale since Nov 15

**2a. Nov 23, 2026: 15-year Project Delta development agreement (new decision).** Approved 3-2 per WXII and the
Winston-Salem Journal; WUNC/WFAE give no tally.
- **Blocked on vocabulary (Domain, yours):** `action_type` is `moratorium | rezoning | text_amendment | resolution`.
  A development agreement (G.S. 160D Art. 10) is adopted by ordinance. Is it a fifth token, or does the adopting
  instrument decide it? What would a reader filtering by `action_type` expect? Until you decide, the record can't be
  written.
- Draft, once the token exists and the batch in section 0 has run:

```yaml
# WXII (archived <sha:wxii>…): commissioners voted 3-2 on Monday, Nov 23, 2026, to approve a 15-year agreement with
# Engineered Land Solutions for Project Delta. WUNC (archived <sha:wunc>…) reports the same approval, no tally.
# votes from news, as for stokes-rezoning-2026-09-14: confirm against the minutes on Granicus, then switch to
# confirmed_official and raise sequence.
id: stokes-<token>-2026-11-23
jurisdiction_id: stokes
action_type: <token>
outcome: adopted
decided_on: 2026-11-23
votes: "3-2"
label: reported_news
document_ids:
  - <sha:wxii>
  - <sha:wunc>
```

**2b. July 13 text amendments (missing record).** SCSJ's July 14 release says the board approved, 3-2, text amendments
adding data centers as an allowed use in M-2 Heavy Manufacturing Conditional Zoning districts. The July 13 minutes are
already archived (`4509029d…`). Read the Action agenda for that item and record `stokes-text-amendment-2026-07-13`
from them (`confirmed_official`, votes as the minutes print them).

**2c. Sept 14 rezoning minutes.** On Granicus, if posted: `--file`, add to `stokes-rezoning-2026-09-14`,
`confirmed_official`, `sequence: 1`.

**2d. Manual check (clears the flag).** Granicus, in a browser, next 30 days: the **Dec 7, 2 p.m. organizational
meeting** (county public-notice page) and the December regular meetings. Record an event only if an agenda has a
data-center item. Then stamp `last_manual_check_utc`.

**2e. Lawsuit note.** The second suit over the Sept rezoning (WFDD/WFAE, Nov 13) needs the complaint itself archived
before it can be a jurisdiction `note`. News alone isn't enough. Skip until it's posted.

---

## 3. Vance County: stale since Nov 15

**3a. `expires_on` for the Nov 13 extension.** After the section 0 re-archive, check the new WIZS copy for "The
extension will expire Dec. 13." If it's there, add the new document to `vance-moratorium-2026-11-13` with
`expires_on: 2026-12-13`, `status: in_effect`, `sequence: 1`, and quote the sentence in the comment. (It's the
article's stated date, so no counting.) The old copy `07c581be…` may already contain it: check that first and skip
the re-archive if it does.

**3b. What happens by Dec 13.** The new board is seated Dec 7. Look at the Dec 7 packet ("MASTER-File" PDF) for a
further extension, or for the NFocus text amendment (UDO Section 5). A further extension past 90 days total needs a
160D-601 notice, so search NCNotices.com and the Henderson Daily Dispatch legal notices for "Vance" + "moratorium".
- A further extension is its own action. Set `successor_id` on `vance-moratorium-2026-11-13` (and on 09-14, once
  minutes support `superseded`).
- If nothing is adopted and Dec 13 passes, set `status: expired` on the Nov 13 action. `TODO(human)`: sourced to
  what? Only a document stating the end date (3a) supports it. ADR-0010's "passed date" handling may already cover
  this without an edit, so check before writing anything.

**3c. Nov 13 minutes.** These are probably approved Dec 7. Once posted: `--file`, then `confirmed_official` and raise
`sequence` (owner decision, Nov 17).

**3d. Manual check (clears the flag).** vancecounty.org board page, in a browser, next 30 days. Stamp
`last_manual_check_utc`.

---

## 4. Chatham County: not stale, but behind

- **#169 / Nov 30 hearing.** In this PR; needs the title (`TODO(human)`). The N&O (Nov 30) previewed the hearing on
  the new data center rules. Whether the board *adopted* anything that night is unconfirmed: no report found as of
  Dec 6. If it adopted, the moratorium's own early-termination clause ends it: set `chatham-moratorium-2026-02-11` to
  `status: expired`, sourced to the adoption, and raise `sequence`.
- **#173 / Dec 7, case 26-0702 (Contract).** In this PR; publish-or-not decision (`TODO(human)`), and it's tomorrow.
- **Oct 29 outcomes (26-0656, 26-0655).** WRAL and the N&O report both passed unanimously. Archive the Legistar
  action-detail pages (the workflow works for Legistar) and record them with
  `event_id: chatham-board-of-commissioners-2026-10-29`. Still open from Nov 25: are these `text_amendment` /
  `resolution` decisions with `outcome: adopted`, or procedural votes the ledger skips? `next_on: 2026-11-30` fits
  whichever you record (the hearing date is in the agenda item).

---

## Order of work

1. **Tonight:** #173 (Dec 7 is tomorrow), then the #169 title. Push, and CI goes green.
2. **Section 0 archive batch.**
3. **The three manual checks:** stamp the timestamps, merge. **The stale flags drop on the next publish.**
4. Stokes vocabulary decision, then the Nov 23 action.
5. Vance `expires_on`, then Greensboro Dec 15 event.
6. Stokes July 13 text amendment; Chatham Oct 29 actions.
7. **Dec 12–14:** second round of manual checks (Vance's Dec 13, Greensboro's Dec 15).
