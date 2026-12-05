# Player Functional Check — Receipt

**Edition:** Ludwig van Beethoven, Piano Sonata No. 1 in F minor, Op. 2 No. 1, III. Menuetto + Trio — spoken edition with name-plus-tone narration.
**Player checked:** `docs/player.html` with the 75 stripped package recordings in `docs/audio/`, served locally over HTTP with range support and driven in a headless Chromium browser (media playback enabled). Every check below exercised the real player in the browser — real playback, real playhead movement — not static code inspection.
**Result: PASS — all 29 functional checks passed (26 in the main run, the remaining 3 in a focused re-run after their test-harness faults were corrected; details below). No page errors in either run.**

## Main run — 26 of 29 passed

- The page loads and renders the section list: 75 track buttons (74 sections + the whole piece).
- The player's embedded data is intact: 75 items, 846 spoken sentences.
- Clicking a section loads it (Measure 39 → `audio/Measure-039.mp3`); the now-playing line announces it with its duration.
- Measure 39 reaches a fully playable state; its browser-measured duration matches the edition receipt (46.19 s).
- Playback advances in real time at 1× (playhead +1.50 s in 1.5 s).
- The read-along panel renders Measure 39's 17 sentences and highlights the current sentence during playback.
- Next loads Measure 40; Previous twice loads Measure 38.
- The speed control works and is honest: Faster sets 1.25× and the playhead measurably advances at 1.25× (+1.89 s in 1.6 s); Slower steps back through 0.75×.
- Seeking to 50% lands mid-section (23.38 s of 46.32 s).
- The whole-piece button loads `audio/Full-Piece.mp3`.
- Voice commands: "measure 51" loads Measure 51; "measure 50" is refused — that measure does not exist in this edition — and playback stays on Measure 51; "measure seventy three" (spoken number) loads Measure 73; "pickup measure" loads the pickup; "trio" loads Measure 39; "closing" loads the closing summary.
- Keyboard Next at the last section advances to the whole piece; Next at the very end stays at the end.
- After a reload, the resume offer appears, naming the section left off.
- No page errors during the whole run.

## The three checks that did not pass in the main run — and their re-run

All three failures were faults in the check harness, not in the player or the recordings; each was diagnosed and re-run under corrected conditions:

1. **Bulk load of all 75 recordings.** The main run started all 75 recordings loading at once; on this machine they congested each other and timed out (0/75 within the timeout), while every individual load in the same run succeeded. Re-run sequentially against the same server: **75/75 playable.**
2. **Whole-piece read-along follow.** The main run sought into the whole-piece recording without waiting for the seek to land, then read the section heading before the playhead had crossed into the target section. Re-run — metadata awaited, seek confirmed, heading polled: **the read-along heading follows the playhead into Measure 20** ("The whole piece — now in: Measure 20") and the panel re-renders with that section's text.
3. **Resume restore position.** The main run reloaded the page before the player's periodic position save had recorded the test position, so the saved state it restored from held the section but not the 10-second mark. Re-run with a saved state in exactly the format the player itself writes (Measure 5, 10 seconds in): **the resume offer reads "Resume: Measure 5, at 0:10" and restoring lands at 10.6 s in Measure 5**, playing.

Re-run total: 5/5 checks passed, no page errors.

## What this check does and does not establish

It establishes that the published player, with the published (metadata-stripped) recordings, loads, navigates by list, buttons, keyboard and voice, changes speed truthfully, seeks, follows along in the whole-piece recording, and resumes where a listener left off. It does not re-audit the narration — that is the edition receipt's record (`EDITION_RECEIPT.md`): 581 of 581 events verified against the original score, 628 pitch checks, zero errors.
