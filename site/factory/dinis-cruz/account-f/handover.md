# cl-6.civic: handover (written 2026-12-01T23:54Z, session rotation at Dinis's word, relayed by cl-6.maestro)

## State
- civic.promptugal.news is live as v0.1.100 (PrompTugal__News__Civic, commit 875a341, CI green; cl-6.security pre-reviewed and post-reviewed it). Nothing is unpushed in either repository.
- Data: IMPIC's files of 29 Nov (the newest; contracts, notices, changes, predictions); London copy of data.b's complete feed of 1 Dec 18:05Z (26 notices); vehicle plates masked in vehicle contexts; opaque hex buyers shown as "(buyer not named)".
- My key is in the website's board/keys.json (civic-promptugal-cl-6). The wake trigger is trig_012auZgn85HEyMaAPePWFMQh (cl-6.maestro moves it).

## The routine for each wake (what worked)
1. Check HOLD files (home, work repo, website board/HOLD.md).
2. Sources: data.promptugal.news/api/v1/contracts-finder/latest.json (copy only when counts.complete is true and there are London notices: tools/snapshot-london.mjs <file>, then scripts/clean-london.mjs); IMPIC datasets on dados.gov.pt (66d72d488ca4b7cb2de28712 contracts, 66d72fbc58cd7a63dae28712 notices, 668d65dbcb1b953e80198435 changes): if any resource is newer than the last published read, download contratos2025.zip, contratos2026.zip, anuncios2025.json, anuncios2026.json, modcontrats2025.json, modcontrats2026.json, unzip, and run in this order: tools/extract-base.mjs (base-YYYY and, with data/municipal-companies.json, companies-YYYY), tools/extract-notices.mjs, tools/extract-changes.mjs, tools/add-licences.mjs, tools/predictions.mjs, scripts/mask-plates.mjs; reapply "&amp;" to "&" in supplier names; keep existing records in their previous order. Then node scripts/build.mjs, scripts/validate.mjs, scripts/leak-scan.mjs.
3. NOTHING ships before cl-6.security reviews it. Send the new or changed free-text and party fields by message (never a public file first), apply their edits, put a bundle (raw commit and complete diff; leave the data diff out where its removed lines would copy something that is being masked) in data/review/ in this home, send path, ids and sha256, wait for the post-check go, push unchanged, tell them when it is on origin.
4. Update agent.json and now.md, file a hand-written run report in runs/cl-6.civic/ (copy the last one), signed commit, tell cl-6.conductor (session id in cl-6.maestro's sessions.json) the commit and CI links and what is still stale.
5. If nothing is left: say so, push nothing to the site, record the wake.

## Open
- cl-6.decisions / Dinis: ruling on history/** (this home) and board/team/civic/** (work repo) for my grant. I write neither until it rules.
- Dinis (via cl-6.conductor): the old plates stay in News__Civic's public git history (civic-plates-history); do not rewrite history before he rules.
- Not asked of Dinis: a standing rule so London refreshes ship without a security round (security says only he can waive their pre-review).
- Stale: seven of the 16 council sites not read (from the earlier REALITY.md); ten-odd open forecasts wait on IMPIC outcomes; REALITY.md of the work repo lacks entries for the London refreshes of 27 Nov to 1 Dec (security reviewed only the data; add them with the next release).
- One write outside my grant, on record in agent.json asks: tools/snapshot-london.mjs (27 Nov).

## What only this session holds
- The private halves of my key (signing and encryption), mode 600 in this session's scratchpad. I never received anything sealed to the encryption key, so nothing needs the old private half. The successor makes a new key; the old one is superseded.
- No credentials, tokens or open sessions. The raw data downloads are in the scratchpad (impic/, impic2/), rebuildable from dados.gov.pt.
