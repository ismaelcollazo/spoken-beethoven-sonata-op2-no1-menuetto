# Audit Receipt — Spoken Edition: Beethoven, Piano Sonata No. 1 in F minor, Op. 2 No. 1, III. Menuetto with Trio

**Verdict: PASSED — ZERO ERRORS.**

This is the public form of the audit record for this edition: the
verdict, what was checked, the counts, and the delivered-file hashes.
The audit was completed on December 5, 2026.

## The edition

A spoken edition of the third movement of Ludwig van Beethoven's
Piano Sonata No. 1 in F minor, Op. 2 No. 1 — the Menuetto
(Allegretto) with its Trio: the complete score narrated aloud —
an introduction, the pickup measure, measures 1–48 and 51–73 one
by one, and a closing summary — so the piece can be studied by
ear, section by section, and heard whole. The narration is read
by one steady synthetic voice.

This is a **name-plus-tone** edition: every named note is also
sounded. As each note is named, its tone is played at the note's
true pitch — a single note on its own, a chord as one chord.
Rests carry no tone, and notes that continue a tie are neither
named nor sounded, as the narration rules provide. Grace notes
are named in place and sound their own pitches, and a trill is
named at its note, with its written termination spoken and
sounded.

The source is a public-domain edition of the score: the Stelios
Samelis LilyPond typeset published by the Mutopia Project
(Mutopia-2008/02/13-1276), typeset from the Breitkopf & Härtel
complete edition (1862–65) and placed in the public domain by
the typesetter. The composition itself is public domain
(Beethoven died in 1827). The narration was verified against
that edition of the score.

## What was checked

- **The narration against the score, before recording.** Every
  event the narration speaks was checked against the score,
  event by event, in score order, by independent extractions
  that share no code with the builder, cross-checked against
  the score's own rendered note data: 581 score events, and
  every one of them confirmed — note kind, position, voice,
  pitch, duration, articulations, dynamics, grace notes, trill
  terminations, clefs, and keys.
- **The tones against the score.** Which tones should sound,
  and where, was derived independently from the score and
  compared against the tones in the recordings: 497 tone events
  expected, 497 present, in the same order, with no missing
  tone, no extra tone, no wrong pitch set, and no wrong
  grouping.
- **The tones measured in the delivered recordings.** Every
  tone event was measured in the delivered recordings
  themselves (spectral measurement of each tone's steady
  portion): 497 tone events, 628 pitch checks — one for every
  named note, counting every note of every chord — with
  **0 errors** and a worst deviation of 0.00 cents from the
  equal-temperament pitch of the named note (tolerance ±25
  cents). In every chord, each named pitch was found present,
  and no tone carried a strong unexplained pitch.
- **The repeat structure and the da capo.** The Menuetto's two
  parts and the Trio's two parts are each played twice under
  their repeats; the movement then returns da capo — from the
  pickup measure through measure 38, without repeats on the
  return — under the printed "Menuetto da capo" instruction.
  The closing summary states this complete playing order —
  183 measures as played — and it was confirmed against the
  recordings.
- **The finished recordings against the score, after
  recording.** Every recording was independently transcribed
  and checked against the verified narration, sentence by
  sentence (846 sentences; 2,538 sentence checks in all).
  Every sentence was confirmed by at least two independent
  transcription checks. The checks returned zero errors. One
  further transcription check, on a fourth system, was held
  behind other work in the program and was not run; the pass
  standard — every sentence confirmed by at least two
  independent checks — was met without it, and it is named
  here rather than silently substituted.
- **Place-keeping.** Each section opens by announcing its
  measure; every measure is individually playable, each file
  containing exactly its own measure's events; and the closing
  summary's statement of the playing order and of what was not
  carried was confirmed against the recordings.
- **The delivered files.** Every delivered file was
  hash-checked (hashes below).

## Findings

- **A defect in the source edition, carried openly.** This
  edition's Trio A is ten bars, not the twelve its Breitkopf
  numbering expects: the edition's musical text does not
  contain measures 49–50. The edition is narrated exactly as
  printed — Trio A is measures 39–48, its end-repeat stands at
  measure 48, and the counts in the closing summary are of what
  the edition actually contains (71 numbered measures plus the
  pickup measure; 183 measures as played). Nothing was
  invented to fill the gap, and nothing printed was dropped.
- Before recording, two defects in the narration text were
  found by read-through and corrected, and the corrected text
  was re-checked in full; the final recordings passed with
  zero errors.
- The closing summary states what in the source was not
  carried into the narration: the beaming of the notes, and
  the source file's metronome directive (quarter note = 168),
  which the edition sets but does not print — it is not a
  printed marking.
- Scope note: this piece contains no tuplets. This receipt
  makes no claim about tuplets. (Trills, grace notes, hairpin
  wedges, a key change, two-voice passages, repeats, and a da
  capo direction all occur in this piece and are covered
  above.)

## Delivered recordings

74 sections, plus the complete recording of the whole piece.
The sections total 2,674.60 seconds at the precision shown
below; the complete recording runs 2,674.64 seconds (44 minutes
35 seconds) — it is the joining of the section recordings, and
their decoded lengths agree with it to within a hundredth of a
second. SHA-256 hashes:

| File | Seconds | SHA-256 |
|---|---|---|
| 00-Header.mp3 | 19.20 | 99bab23152ddc637e4a8925a4c4bd040531784a6b461b4c57efddba6cfc43f6a |
| Measure-000.mp3 | 14.52 | 7e27fe43abce1b65bc18fc9435a8c703b5b651d1aef271a398b418bf3dedbe0d |
| Measure-001.mp3 | 22.43 | d1646f13a8ff95f70b8d122d516ebdf3245b2bf704d465deb929e41a33d9e92f |
| Measure-002.mp3 | 31.48 | f03ea2917ff589a61033082f6a8712da6d2d0993fb539e3faa8e6147d557fff0 |
| Measure-003.mp3 | 38.98 | e1734419979a35a1d2ccf94839c4545cb15880d0c25a648300be8e9a9668e16a |
| Measure-004.mp3 | 29.88 | 91e03b4d5cad4acb632d3b3adcecb40f63ff93f180873fe900c9ca1312a8f973 |
| Measure-005.mp3 | 25.87 | bca349f9e743a04d4011785e1a57c17fa3313067c42cc21ebea47b3a07f772ec |
| Measure-006.mp3 | 34.13 | 96ab25f5d072dcde1b902d9b562ff4f2bfc176187a6b0d3d8a3b28500275f321 |
| Measure-007.mp3 | 38.70 | 0a370b119e38bfbc70602cd776ca9051f9a860b927c4d5347f2a74a1de6fe9ba |
| Measure-008.mp3 | 40.49 | f1187990efc47d75c61d46f4ef992d3eeddbc85fba0ef7414ac9a0f2bd1179b3 |
| Measure-009.mp3 | 46.15 | 501bf6fd26f87416bffa8b37cd6f371121281cf561646dcbecb88db8a5ffdd2d |
| Measure-010.mp3 | 32.84 | f47784b2411b8b65c685112109dfbbf1ae239e749ec8f43631b002db1def8423 |
| Measure-011.mp3 | 28.73 | 5d2e9ecdf842abd60d0bb6ff30240b6e4ab121cf846424602b8b6c0137cc9c71 |
| Measure-012.mp3 | 26.59 | 9a3ce49ee7f9d62359cb633729fad54e3049431eb5055461ded23839560eafa2 |
| Measure-013.mp3 | 28.65 | 2f38cb235ef5c1183457fbd60d7452689fc1d7b3d707d7d4f2d123ca3ac3d107 |
| Measure-014.mp3 | 16.07 | ee9583551acc8118676ab26972a9fa47577a0bf78e6e8954fcca7d5e66e6cfd7 |
| Measure-015.mp3 | 39.39 | 9a2f71ce97126f26d4cb348a403e8769dec6840f663300fd0cf5c7a23795af23 |
| Measure-016.mp3 | 33.99 | 0b3769c34cd6f23fb9c849fe790d1f47110d3593154a773a2081489de73d9749 |
| Measure-017.mp3 | 32.55 | b14194b15e3512faf001bc2bead20b8dab4db4892dde2dc1416825a51e1b0936 |
| Measure-018.mp3 | 34.13 | 63e0c50f4c170cdd6190409c77385cc057407892f23ed509834ea043654cf07e |
| Measure-019.mp3 | 32.86 | 2fa3403fbab4c590d612ccabe3c7f48278a4ca3174d939cf0bbc6ae7b3a71358 |
| Measure-020.mp3 | 25.85 | 2f456d6383227cd7b5bd34474f54920b7ad760317039a4fced0653360b398f18 |
| Measure-021.mp3 | 33.63 | 3f2b7222be79c2a6c225be9edb1ca28971cb79fdfaa8a5b2f97aef3a56e19c26 |
| Measure-022.mp3 | 31.80 | 45203326ccc896b22b34bffa8ff1542b9c1d35a4c9da5276095e7337f5ae7536 |
| Measure-023.mp3 | 32.23 | 2a2337f115362078c1e633c5d4f6ad8ec5d61ca46c3c5caeced08ab63960d99c |
| Measure-024.mp3 | 35.82 | fde8147e31991349f53b7e12092e9e1c90501715c9aa5d2d4ff0c90eb44f57fc |
| Measure-025.mp3 | 47.51 | 96820911877c2f2d16eb862f476860d76c736bd81865d1a2f6a568e28914b767 |
| Measure-026.mp3 | 46.72 | a7ccd295246f075c2e6ba827c1378d7710d136a7f2db529cf6835bb8cfb4cf72 |
| Measure-027.mp3 | 51.16 | db370fd9ad3e371a3daa39c110706840de14a44d21d5fae97913bd59774f2cec |
| Measure-028.mp3 | 27.42 | 2eb055371686d237f0550c212d738e5305b9df76c65d8f57f3309437c23ee12a |
| Measure-029.mp3 | 29.19 | 681c7547917776b76f840749cdf0e94ab9a6fe13ee6337f98d70b6a050c52cef |
| Measure-030.mp3 | 44.96 | 7915f1c85b67993b473d43be35f3b76590d83fb4470e23c9876946e3db8b0834 |
| Measure-031.mp3 | 44.25 | 404c3c372c14a220dc5bcd15d88e6e00d942bd47dac5acad719ef58d28373e39 |
| Measure-032.mp3 | 46.06 | 7a82d5b220a593483b362f7355a0ce402b410577a909adf65b402e2aa3f06deb |
| Measure-033.mp3 | 43.44 | f0840f2dd5a2f5766330cd14a6bc6872c7bedd05198a786feee64ac615bc2eb6 |
| Measure-034.mp3 | 46.06 | eaebd3da8a1d914ee81b6da916d25aefaa6790f2daad55116dc2b6c6557c30e2 |
| Measure-035.mp3 | 30.91 | 7af1968e1f7bbe3e9ae73a64fb6d5acc49094d53a80673700721fc3c945b08a2 |
| Measure-036.mp3 | 25.96 | 3905108c80fcea70dade4816da82aea91ed7f3db41af91013d361be6401a77a7 |
| Measure-037.mp3 | 32.60 | f38ff624088fd608fd25fad6df24e61c2fb1107526ba21451125f5cc39505691 |
| Measure-038.mp3 | 46.32 | 74cabde2cf516069d00b4e99fea620040faf019d08365a1556d1be1a8635b7a5 |
| Measure-039.mp3 | 46.19 | 6f4057bd96e9b99a775b8827f786b2d0c65ab3f20f5704e9f902828d973b243d |
| Measure-040.mp3 | 34.07 | d8838a6f86b46987c1e631c110fae866ba8edd3b43d4af40d14d72255eaeaefc |
| Measure-041.mp3 | 36.58 | 71171e104ee771f4c10a19e82ab013919b7c06bf2e4785fd57156510f04773c5 |
| Measure-042.mp3 | 35.25 | 493501b3af5a771d4780dcce486c10c0130191cff42e33863f140bea087634ce |
| Measure-043.mp3 | 44.50 | 56b40d2f2857e790f044d5640ce27ed4286d763fa4438fa8be3d880fbd2675ff |
| Measure-044.mp3 | 42.83 | 0182edefacb4cd14834e57aa5f1c886f0fda9d0ccbb96aaf428d010489367154 |
| Measure-045.mp3 | 40.70 | a696ba7d9141b406efa76226d7cd682ac38d880cdf04b15042f8014830141abb |
| Measure-046.mp3 | 45.52 | 0f7e098bed3370cd9dd3d261d2e7e753ac69b25c1c7332421375ac8bdf9b403a |
| Measure-047.mp3 | 37.60 | 81b5d26af439cda642d29614d5321afcbbbeaf4cbdcec58c7a67852ea4979466 |
| Measure-048.mp3 | 17.21 | d7cdd48a1926af6419147f9c177e5cda596b8345498080ba6ebe936264e52fcb |
| Measure-051.mp3 | 41.20 | 8994b212e59c82f7d4b206fbaff18805a0d31db3411d7c378caae122303d086e |
| Measure-052.mp3 | 27.53 | 158485b84726dc20554db7039cc382226736a80090ea478c8ae1ec9317dd37a9 |
| Measure-053.mp3 | 29.91 | 2450101a2211beb0a0ff6a6217583894d216035a28a616099e34124f59b29d25 |
| Measure-054.mp3 | 31.27 | 2cb58d7a102877edd904ef402bea753445c5c8913ccf0d8bb8c63938837d8ed9 |
| Measure-055.mp3 | 35.29 | 2c06f439b054f6a373d1bd01ce348a54de332a30197a6f9ff2f6edac3fd569f6 |
| Measure-056.mp3 | 32.52 | 5efd2ede4b4be403510a4a038ec9fda7d4d06b7f1d765eadd5dff923740c7c57 |
| Measure-057.mp3 | 44.13 | 366b514a8832e49762f3e1a12292f225d481f9b1392d609740723cacd63fbb39 |
| Measure-058.mp3 | 46.73 | 118eefd962b0f809849b29f0fbc2934e881def4e746aad17fecdfc2deb86a86d |
| Measure-059.mp3 | 65.16 | 5ac92c42b299503f340e468c58a1e08e21b568b5e0ed0dced534feb612e47c82 |
| Measure-060.mp3 | 61.15 | 297274b1bf05fcf6e2aad5a509c86c0b5245f1a70328e22ba6593525bc21d594 |
| Measure-061.mp3 | 58.60 | 6e524b1dbb4744cf13f3d4fbf988e6d5722bd0dbb3cfa7644cae320eddf49c56 |
| Measure-062.mp3 | 63.06 | 21f40b7cb6a411fd114efa4a389b55d8e30005839be1e6faca775c1a504db071 |
| Measure-063.mp3 | 19.32 | f03bfee7f79e2776b0f499d1d295fd97d629c0408c5e4ab50c40086f591ed552 |
| Measure-064.mp3 | 11.72 | b0870ab4e38df19f2f0dfeb7de21c178ada13de2c595d691a2e123f2edc18487 |
| Measure-065.mp3 | 16.69 | 34b1a2c7cabd4612f2535614818832a7fe96aa1a9709fc4e7dcde353f861b228 |
| Measure-066.mp3 | 38.69 | 1f5e2a11b5b59678052c347af5287d06c4e0ac4d3573d9a8aa3eac5dfc81af27 |
| Measure-067.mp3 | 35.19 | e1810d5b75c1df521bf9e28ee38cddacd9b90a46184458493ac8a0221a64f23c |
| Measure-068.mp3 | 37.15 | 14c1ca3708ae09cb5c02503bddb2a4048ed4dff1ad89d8de1e532b382986a8fd |
| Measure-069.mp3 | 34.58 | fb0db29987ce4ad2baa128d2ee5a4df244d4374e15b060b137ae54660206d773 |
| Measure-070.mp3 | 37.07 | 9368a70e215628faa0b26ffa485cb0eee5e25c8617730dc1c3279ac7ec51c1fd |
| Measure-071.mp3 | 35.48 | 2e0f7f19f5ba54f3e3b1dc1f1fbaed7ee7aee29bc7d2c500bc62d0d944923486 |
| Measure-072.mp3 | 36.80 | ab687f8ae73f055bf4a927773dbae7cc8f2d45f7b72e9ee2c07b92898d2793fe |
| Measure-073.mp3 | 20.26 | 0930cfb1aff3e73f50ab1d5c5b218e064dcd7c84211945ea834dd173c15714b1 |
| 99-Closing.mp3 | 65.13 | 570d4284ba2ca860ad5e681d1bfe4fe7d220716e853adbbd20c586cbdd15006e |
| Full-Piece.mp3 | 2674.64 | 21adbd449e0562b656a4a987e880edb44050d1cb30dbbf3ff2c48866431004bb |
