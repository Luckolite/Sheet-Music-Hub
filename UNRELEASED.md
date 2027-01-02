# Unreleased changes

- Hub 0.4.0.2 reads tempo numbers from printed PDFs when the beat symbol and equals sign confirm a metronome mark. Playback follows changes at the start of a system even when a heading shifts the mark to the right. Recognition revision 252 keeps thirteen earlier worker profiles, including revision 251.

- Hub 0.4.0.1 uses the same reference shapes as Android and Score-Reader to recognize time signatures and printed “tr” markings consistently across platforms. Recognition revision 251 retains twelve earlier worker profiles, including revision 250.

- Hub 0.4.0 improves how the desktop worker reads repeat signs, key changes and tempo markings on printed and photographed scores. It keeps bracketed parts together and distinguishes overlapping chord notes from time signatures and artificial harmonics.
- The worker also recognizes more percussion crosses, grace notes and rests under beams. Recognition revision 250 keeps guide version 327, audio version 115 and eleven earlier worker profiles for Google Play and personal builds.

- Hub 0.3.0.8 improves how the desktop worker reads time signatures, distinguishes rests from faint flags and keeps ensemble parts aligned when barlines are obscured. Recognition revision 248 retains guide version 327, audio version 115 and ten earlier worker profiles for Google Play and personal builds.

- Hub 0.3.0.7 sends smaller library inventories when little has changed. With compatible devices, it can reuse existing media and resume interrupted transfers.
- The 0.3.0.7 desktop worker pairs staves more accurately on scanned pages, reads closely spaced flats and rests, and rejects false measures in photo margins. Recognition revision 247 keeps guide version 327 and audio version 115. The installed Hub retains nine earlier worker profiles, including the Google Play and personal app versions.

- Hub 0.3.0.6 improves recognition of alto and tenor clefs in printed staff headers. The desktop worker preserves the current recognition and guide contracts and compatibility with earlier app versions.
- Hub 0.3.0.5 improves recognition of chords, shared stems, accidentals and beams on printed scores. The desktop worker retains compatibility with earlier app versions, including recognition revision 245.
- Hub 0.3.0.4 keeps braces with the correct staff groups when a scan contains two facing pages. The page worker reuses identical image tiles and avoids repeated staff and beam searches.
- Hub 0.3.0.3 improves how the reader follows sloping staff lines and distinguishes rests from nearby chord notes.

- Hub 0.3.0.2 speeds up library sync by checking shared files once per sync and reusing the transfer plan. Music Sheets 1.19.76 sends smaller inventories and skips unnecessary work for unchanged songs.

- Recognition 239 improves staff assignment for shared ledger notes, opposing stems, inset and differently scaled staves, and cropped, skewed or faded staff rules. It also preserves separate systems on shaded pages and checks that covered barlines have independent geometric support.
- The installed Hub 0.2.5.7 (2026-12-24) is paired with recognition 239, Guide 321 and Audio 114. It retains the qualified Play and Dev compatibility bundles.
- Passed 84 Hub self-tests, nine packaged compatibility pages and three installed-worker smoke pages. Running Hub and worker hashes, capabilities and processing logs match. [Standalone reader source](https://github.com/Luckolite/Sheet-Music-Recognition/commit/c165ca5f1b3b4be46a51cda32fbf004474c6a4d9).

- Recognition 235 recovers solo common-time changes, compact tenor clefs, and broken octave markings, and removes false closing rests.
- Recognition 234 reads pedal changes, interrupted lines, same-page continuations, and printed sostenuto or abbreviated signs for MusicXML export.
- Playback audio 111 retunes Choir and Choir Ah and varies repeated entrances and release lengths for all seven recorded choirs.

- Playback audio 110 adds vibraphone and refreshes harp, cello, chamber strings, clarinet, bassoon and two choir voices from the selected SoundFont banks. Android and desktop use matching recordings, and both regenerate outdated playback caches.

## Score reading and compatibility (2026-12-17)

- The reader follows printed ties across barlines between matching notes. It checks for intervening rests and key changes to avoid joining separate attacks.
- It also follows slurs across stems, keeps accents on the correct voice and reads natural signs in paired staves.
- The page reader can recover broken beams across chords and recognize triplet numbers joined to slurs. It checks timing against the other staff before shortening an opening bar.
- The Hub can read a natural followed by a flat on the same note and preserve Roman numeral markings both above and below one note.
- Hub versions follow Score-Reader. Extra Hub releases between reader versions use a fourth number, such as 0.2.4.1.

## Library sync and recovery (2026-12-14)

- An older device can restore missing track or recording files without replacing a newer title, timestamp or saved track path. Deleted items stay deleted.
- Interrupted transfers clean up partial attachments. The desktop dashboard avoids rebuilding unchanged lists, and corrected app update labels refresh while the Hub is running.
- The installed desktop update keeps the existing page worker. All 82 Hub self-tests passed, along with 12 synthetic page checks across the supported configurations.

## Locked sheets and singing voices (2026-12-14)

- The installed Hub prepares English lyric drafts for locked sheets when computer processing is enabled. It skips excluded pages and preserves reviewed lyrics.
- Singing playback holds vowels through short runs and filters out dynamics. It also corrects early key changes and extra notes or pauses near grace notes.
- Music Sheets 1.19.31 (1126) is available through Library and the Hub. The installed worker uses recognition 185, Guide 318 and Audio 109.
- [Score Reader lyric alignment](https://github.com/Luckolite/Score-Reader/commit/fa74438f06ae5d44413eb6d9bf23c5677915fb29)

## Hub 1.6.227 desktop deployment (2026-12-09)

- Reduce repeated work while reading dense scores, including meter OCR, tuplets, rests, and phrase markings.
- Music Sheets 1.19.7 (1102) is available from Library and Sheet Hub. The desktop worker uses recognition 178, Guide 318, and Audio 109.
- Verified the signed Android upgrade, the served APK, and the running Hub offer. The paired desktop worker passed packaged score checks and all 77 Hub self-tests.
- [Standalone interpreter changes](https://github.com/Luckolite/Sheet-Music-Recognition/commit/9d7cc838).

## Hub 1.6.226 desktop deployment (2026-12-05)

- The installed Hub uses recognition 178, Guide 318, and Audio 109. Its Android update offer serves Music Sheets 1.19.4 (1099).
- Improve recognition on tilted, curved, and shadowed pages. Preserve staff ownership, accidental carry, tuplets, rests, grace notes, dynamics, and phrase markings on dense scores.
- Preserve printed repeat signs in MusicXML and keep triplet numerals out of fingering annotations.
- Verified the signed Library APK upgrade in the Android emulator, the Library download, and the Hub offer. The matching packaged reader passed 77 Hub self-tests and packaged page smoke checks.
- The standalone recognition update passed CI on Windows and Linux. [Source verification](https://github.com/Luckolite/Sheet-Music-Recognition/actions/runs/47551018754)

An earlier local desktop deployment was Hub 1.6.214 with the matching page worker. The worker uses recognition 170, Guide 311, and audio 106 (2026-11-25).

- Preserve printed fingerings with wrapped triplets and restore downstem quartet timing.
- Music Sheets 1.18.602 (1075) adds notation marks and growing playback to the live Sheet Reader and reduces peak memory during Android OCR.
- The signed APK passed release lint and the live Library download and Hub update offer match its bytes. The packaged Hub and worker passed their self-tests and synthetic score processing.
- The [standalone recognition changes](https://github.com/Luckolite/Sheet-Music-Recognition/commit/c2a828f758970479d7d8e75d141ece91ff5bd883) are on main.

The previous local desktop deployment was Hub 1.6.213 with the matching page worker. The worker uses recognition 168, Guide 311, and audio 106 (2026-11-25).

- Restore printed fingerings obscured by staff rules, preserve fingerings beside grouped endpoints, and recover beamed and ledger-note rhythms.
- Reuse page-level beam, rest, and tuplet work. The Android app also reduces segmentation and OCR work.
- Music Sheets 1.18.600 (1073) adds the live Sheet Reader scanner and reduces repeated or crowded notation labels.
- The signed APK launched on the Galaxy tablet. The Library download and Hub update offer match the APK. Packaged compatibility checks cover both previous Library contracts, Play, Dev, and the current worker.
- The [standalone recognition and reader changes](https://github.com/Luckolite/Sheet-Music-Recognition/commit/137c119d9d55495c0c5fae3ca465653981f4da6e) are on main.

The previous local desktop deployment was Hub 1.6.212 with the matching page worker. The worker uses recognition 164, Guide 309, and audio 106 (2026-11-24).

- Recover missing notes in beamed octave and ledger groups, retain printed measure boundaries, and preserve flats, slurs, and fingerings on their written notes.
- Guide 309 carries printed fingering groups, bow placement, and Fr.–M connectors into MusicXML while the Hub retains the previous Library, Play, and Dev worker contracts.
- Passed 72 Hub self-tests and twelve packaged compatibility pages. Music Sheets 1.18.599 (1072) installed and launched on the emulator. The live Library download and Hub update offer match the signed APK.
- The [standalone recognition updates](https://github.com/Luckolite/Sheet-Music-Recognition/commit/9efd049596b765e9a6a3b301b54c2813f238f5d0) are on main.

The previous local desktop deployment was Hub 1.6.211 with the matching page worker. The worker uses recognition 163, Guide 308, and audio 106 (2026-11-23).

- Keep long printed octave lines with the correct notes through intervening notation and stop at the printed end.
- Music Sheets 1.18.598 (1071) makes note letters and finger numbers easier to read and saves note edits and labels together.
- The signed APK launched on the emulator. Library and Hub serve the same APK. Passed 72 Hub self-tests, nine packaged compatibility pages, and three installed-worker smoke pages.
- The [standalone octave-line update](https://github.com/Luckolite/Sheet-Music-Recognition/actions/runs/44980792907) passed Windows and Linux CI.

Earlier local desktop deployment was Hub 1.6.210 with the matching page worker. The worker uses recognition 162, Guide 308, and audio 106 (2026-11-21).

- Keep dotted octave lines attached to the correct staff through slur crossings and end them at the printed hook.
- Keep parenthesized fingerings out of playback, recover barlines near fingering guides, and preserve wrapped 6/4 bars. Ignore harmonic stems where they resemble barlines.
- The preceding Hub 1.6.209 and recognition 161 update corrected a tempo marking that played as a note, a false natural, and a chord symbol that triggered a false forte.
- Music Sheets 1.18.596 (1069) opened on the tablet emulator. The live Library download and Hub offer match the signed APK.
- Passed 72 Hub self-tests, nine packaged compatibility pages, and three installed-worker smoke pages. The [standalone interpreter update](https://github.com/Luckolite/Sheet-Music-Recognition/actions/runs/44978713793) passed Windows and Linux CI.

Earlier local desktop deployment was Hub 1.6.208 with the matching page worker. The worker uses recognition 160, Guide 308, and audio 106 (2026-11-19).

- Recognize larger coda signs and distinguish the To Coda instruction from its destination. Play single-note tremolo when a score jump clips its interval.
- Retry repeated audio failures less often while the inputs stay the same. Retry promptly when the inputs change.
- Passed 72 Hub self-tests, nine packaged compatibility pages, and three installed-worker smoke pages.
- Music Sheets 1.18.593 (1066) installed and opened on the tablet emulator. An authenticated automatic sync completed during receiver cooldown. The Library download and live Hub offer match the signed APK.
- The standalone coda fixes passed Windows and Linux CI. [Standalone coda fixes](https://github.com/Luckolite/Sheet-Music-Recognition/commit/35332380db29101f7b73e67749f826aa9a753412)

Earlier local desktop deployment was Hub 1.6.207 with the reviewed page worker. The worker uses recognition 159, Guide 308, and audio 106 (2026-11-19).

- Reuse raster checksums, staff and header geometry, and tremolo and barline evidence. Reduce unnecessary OCR setup on the Windows worker.
- Passed 72 Hub self-tests, nine packaged compatibility pages, and three installed-worker smoke pages. Both retained scores reproduced byte for byte.
- Music Sheets 1.18.590 (1063) launched on the tablet emulator. The Library download and Hub update offer match the signed APK and installed decoder.
- The [standalone optimization batch](https://github.com/Luckolite/Sheet-Music-Recognition/commit/e5b64243) is on main.

Earlier local desktop deployment was Hub 1.6.206 with the reviewed page worker. The worker uses recognition 159, Guide 308, and audio 106 (2026-11-18).

- Share raster checksums and reduce repeated glyph, rest, slur, and tie scans. The worker reuses meter masks and dynamic glyph crops.
- Passed 72 Hub self-tests, nine packaged compatibility pages, and three installed-worker smoke pages. Both retained scores reproduced byte for byte.
- Music Sheets 1.18.589 (1062) launched on the tablet emulator. The Library download and Hub update offer match the signed APK and installed decoder.
- The [standalone optimization batch](https://github.com/Luckolite/Sheet-Music-Recognition/commit/11e258263744ac5c045197083e2b9b09ece65d6b) is on main.

Earlier local desktop deployment was Hub 1.6.205 and the matching page worker from [Score Reader 0.1.7](https://github.com/Luckolite/Sheet-Music-Recognition/releases/tag/v0.1.7). The worker uses recognition 159, Guide 308, and audio 106 (2026-11-18).

- Reuse raster and geometry work across recognition passes, including on pages with dense notation.
- Passed 72 Hub self-tests, nine packaged compatibility pages, and three installed-worker smoke pages. Both retained dense pages reproduced their scores byte for byte.
- Music Sheets 1.18.588 (1061) launched on the tablet emulator. The Library download and Hub update offer match the signed APK and its decoder matches the installed worker.

Earlier local desktop deployment was Hub 1.6.204 and the matching page worker with recognition 159, Guide 308, and audio 106 (2026-11-18).

- Reduce repeated raster work for staff rules, slurs, rests, octave signs, pedals, dynamics, and hairpins.
- Passed 72 Hub self-tests, three current-worker smoke pages, nine Play/Dev/candidate compatibility pages, and three installed-worker smoke pages. Both retained dense pages reproduced their scores byte for byte.
- Music Sheets 1.18.584 (1057) cold-launched on the tablet emulator. The live Library download and Hub update offer match the signed APK and the paired decoder was verified.
- The [standalone optimization batch](https://github.com/Luckolite/Sheet-Music-Recognition/commit/071fde365780206bad8bd531114575b1904ff8f2) passed Linux and Windows CI.

Earlier local desktop deployment was Hub 1.6.203 with the matching page worker and the same processing formats (2026-11-18).

- Reuse staff geometry and reduce repeated raster work for ties, barlines, rests, tremolos, articulations, and tuplets.
- Passed 72 Hub self-tests, nine compatibility smoke pages, and three smoke pages through the installed pair. Two retained dense-page replays produced byte-identical scores.
- Music Sheets 1.18.583 (1056) installed and cold-launched on the tablet emulator. The active Library download matches the signed APK and its decoder fingerprint matches the packaged worker.
- The [standalone optimization batch](https://github.com/Luckolite/Sheet-Music-Recognition/commit/acfd8bc8b0df85c14326223153453b1f07338309) is published.

Earlier local desktop deployment was Hub 1.6.199 with recognition 158, Guide 308, and audio 106 (2026-11-17).

- Improved printed measure timing, fingerings, harmonics, and double-sharp and natural-sharp recognition. Guide 308 carries owned natural-sharp notation through processing and MusicXML export.
- Passed 72 Hub self-tests, nine packaged checks across the current, prior Library, and Play compatibility contracts, plus three isolated installed-worker smoke pages.
- Music Sheets 1.18.580 (1053) installed in place and cold-launched on the Android emulator. The live Library download and Hub update offer match the signed APK.
- The [standalone recognition fixes](https://github.com/Luckolite/Sheet-Music-Recognition/commit/a60e59daecebb299ddaba92af9d6ed2b555164f9) are published.

Earlier local desktop deployment was Hub 1.6.196 with the matching recognition 154 page worker (2026-11-13).

- Reduced raster work for grace hooks, long slurs, separated rests, and outlined beams.
- Passed 72 Hub self-tests and 12 packaged page checks across current, previous Library, and Play contracts.
- Music Sheets 1.18.577 (1050) installed and launched on the Android emulator. Library HTTPS and the live Hub offer serve the same signed APK.

Earlier local desktop deployment: Hub 1.6.195 with the matching recognition 153 page worker (2026-11-13).

- Reduced raster work during staff, notehead, stem, and tuplet recognition. Guide 302 and audio 105 use their existing formats.
- Passed 72 Hub self-tests and 12 packaged smoke pages, including the previous Library and Play contracts.
- Music Sheets 1.18.576 (1049) installed and launched on the Android emulator. The Library APK and Hub offer match the signed build.

Earlier local desktop deployment: Hub 1.6.194 with the matching recognition 152 page worker (2026-11-13).

- Reduced repeated raster and staff-rule work during tie, slur, slide, beam, dynamics and articulation recognition. Printed common time, upper ledger noteheads and broken octave digits with a printed hook are also better recognized. Guide 302 and audio 105 retain their existing record layouts.
- The desktop pair passed 72 Hub self-tests and 12 packaged smoke pages. The worker retains exact support for the preceding personal Library release and the published Play contract.
- Music Sheets 1.18.575 (1048) installed and launched on the Android emulator. The Library HTTPS download and the Hub APK offer match the signed build.

Earlier local desktop deployment: Hub 1.6.187 with the matching recognition 144 page/audio worker (2026-11-10).

- Sheet Reader and the Hub audio worker use the printed opening beat unit when an older saved BPM matches the printed number. In 6/8, a printed eighth-note tempo no longer plays as a dotted-quarter tempo. The Hub revisits earlier generated audio for scores with saved BPM.
- Verified with 72 Hub self-tests and nine packaged compatibility pages. Music Sheets 1.18.561 is available through Library Host.

Earlier local desktop deployment: Hub 1.6.182 with the matching recognition 140 page/audio worker (2026-11-08).

- Personal Music Sheets can transcribe a local audio track into a melody-and-chord lead sheet using SheetSage on the paired desktop Hub. The encrypted transfer verifies audio and PDF hashes; generated pages append through the app's source-identity and state transaction guards.
- An optional dedicated WSL2/Docker CPU worker runs separately from the OMR worker. Setup pins the upstream container digest and verifies all seven model assets against original upstream checksums, using a pinned public mirror because the original S3 model URLs return HTTP 403. The models remain external, under their upstream noncommercial license.
- Hub transfer tests cover malformed requests, audio corruption and an unavailable worker. A real synthetic-audio transcription generated a visually checked PDF. Guide 299, recognition 140 and audio 102 remain unchanged; no Hub tag or public release is created.

- Decoder-only paper correction estimates smooth brightness and contrast for shadowed or tinted pages. Original segmentation, tab preparation, OCR and source annotation provenance remain separate. Clean pages bypass correction. Guide 299 and audio 102 retain their record layouts.
- The new Apache-2.0 model is pinned to SHA-256 `dc27aec9f1d29cc423510277992523991fbbb568770a3acf73875107476ab460`. Original training architecture, augmentation, export recipe, corpus checksums and bounded synthetic evaluation are included in the [published interpreter source](https://github.com/Luckolite/Sheet-Music-Recognition/commit/8d6faa57658616b5da8fcc4ace4599e8366f6e20). Real photographed/scanned score accuracy remains unverified.
- Qualification passed 71 Hub self-tests and nine packaged synthetic pages across candidate 140, published personal 139 and Google Play 119. Each retained four notes and unchanged PDF bytes. Independently pinned 138 and 136 profiles remain qualified. Two fresh shaded procedural pages activate correction while retaining all four expected notes; three clean retained pages preserve every score field, source-clock field and all 752 notes.
- Music Sheets 1.18.543 (code 1016) is published through Windows Library Host with the established signing identity. Catalog, served APK and Hub update offer agree on SHA-256 `14c386996050a3b6352009935598b58aae952f9eb8a363c5b96201d546c7cd61`. Android focused tests and lint passed, two actual bundled-model emulator tests passed, and the optimized release installed in place and launched. No physical-phone installation is claimed.
- The final standalone qualification covers 15,469 existing Java cases plus two new raster-boundary cases, using the full suite and the corrected cache-expectation rerun; Python ran 1,072 cases with 45 optional skips. PNG/PDF pitch-duration, MIDI/MusicXML/MP3 smoke passed. These exercised inputs do not establish general recognition accuracy.
- No Hub tag, prerelease, draft release or GitHub release was created. Existing tagged downloads remain unchanged.

- Installed Hub/worker hashes and live revision140 page publications verify the deployment. All2,053 original media payload hashes, configuration bytes and Hub creation time are preserved. The previous verified139 pair remains available.

Earlier local desktop deployment: Hub 1.6.178 with the matching recognition 137 page/audio worker (2026-11-05).

- Recognition fixes compact ties, split-system tie ownership, short slurs next to beams, and an opening whole-measure rest printed under the meter. Fractional metronome values are read at the written pulse. The conversion exporter uses the exact quarter-note tempo when the requested pulse would require a repeating decimal.
- Guide 299 and audio 101 use the existing record layouts. The paired build passed 71 Hub self-tests and 12 packaged synthetic pages across current recognition 137, prior personal/Dev 136, and Google Play 119. Each page retained four notes and unchanged PDF bytes.
- Installed Hub and worker executable hashes match staging. The live processing log records successful revision 137 page publications. The older Dev 135 and 129 bundles were carried forward with every file hash verified and both qualified by the live registry. The previous verified Hub/worker pair is retained.
- The [reviewed standalone interpreter changes](https://github.com/Luckolite/Sheet-Music-Recognition/commit/08f8d983a403b7aea1e12eab2c670ba31f65704f) are published on main.
- Music Sheets 1.18.537 (code 1010) is published through Windows Library Host with the existing signing identity. The live catalog, served APK and Hub update manifest agree on SHA-256 `06609822db1d46991eef6ab68a30e880e2c29fa852ad3292a052be8d31d6ad8f`. Offline lint and packaging passed, and the emulator installed the update in place and launched it.

Earlier local desktop deployment: Hub 1.6.177 with the matching recognition 136 page/audio worker (2026-11-01):

- Seven recognition/playback families are corrected: repeated key-signature flats retain header ownership; intrinsic octave treble clefs retain their octave; ledger/octave-bracket strokes no longer become tenutos; accents retain their physical staff; complete printed phrase curves retain endpoint ownership; complete cross-staff double beams retain written values; opposed-stem cross-staff voices retain independent written sustain. Earlier timing fixes remain in place. These are general geometry/ownership repairs with unchanged model weights.
- Guide 299/audio 101 and record layouts remain unchanged. Current 136 serves personal/Dev 1.18.534 (code 1007); separately pinned compatibility workers retain 135, 129 and Play 119. Each app receives its exact contract; results are never relabelled.
- Validation: 15,453 standalone Java tests qualified using the complete suite plus reviewed affected-test reruns; 1,065 Python tests ran with 45 skipped; authored PNG/PDF pitch-duration, MIDI/MusicXML/MP3 smoke passed. Android qualification covers 17,074 cases with 12 skipped, no failures and zero lint errors. The matched desktop pair passed 71 Hub self-tests and 13 relevant packaged authored pages (three fresh current pages, ten reused compatibility pages), each with four notes and unchanged PDF bytes.
- Fresh normal page producers and the normal playback consumer verified the seven repair families, all 2,170 source owners, 59 bars, 74 independent attack checks and the three-beat pickup. Installed capabilities, exact artifact hashes and fresh automatic 136 page publications verify the deployed pair. These checks cover the exercised inputs, not general recognition accuracy.
- Configuration, shortcut and Hub creation time were preserved. All 3,628 pre-existing library files remain present: 3,627 payloads are byte-identical; only the generated cache-version index intentionally advanced to 136. The previous verified Hub/worker fallback remains available.
- Android 1.18.534 (code 1007) is published through Windows Library Host with the existing signing identity. The live catalog, downloaded APK and Hub update source/manifest match SHA-256 `10511cdbd5ea7b21e0b1349e50db4ba96722c6271005367d726bb9cfba7a346d`. The installed emulator passed version, Guide/audio ABI, prior-135 cache rejection/current-136 acceptance, tempo conversion and normal launch checks; no physical-phone installation or heard-playback validation is claimed.
- The reviewed [standalone interpreter source](https://github.com/Luckolite/Sheet-Music-Interpreter/commit/549bd6d593337f1a67c1e75a6a9b1e2019cef5c6) is committed on main. The GPL renderer and its corresponding-source packets are unchanged.
- Decoder source fingerprint: `e01d30b9c63a209f5f7d0795fc6ef50dbd9f173873c3c2d6f18135aff64a0b04`; packaged decoder JAR SHA-256: `32b8d11a1cbe9384506f2f08b6c1b4a6874e2589117e5fa70aa1d6a34e60667e`; audio source fingerprint: `e2592e2143a17cfd168013692cb91b2ee3536a595eeb2183b80f060578ca8ca9`.

No Hub tag, GitHub release, prerelease, draft release or replacement download asset is created. Existing public 1.6.159 downloads remain tied to their original build. Android Library publication was verified separately and does not create a Hub release.

Earlier local desktop deployment: Hub 1.6.176 with the matching recognition 135 page/audio worker (2026-10-31):

- Grand-staff boundaries retain independently owned contacting heads and beams; closed meter counters no longer create empty musical bars; connected beam shoulders no longer become augmentation dots. Normal playback and re-engraving convert the saved tempo to the quarter-note clock only once, preserving printed pulse units and later tempo ratios.
- Guide 299/audio 101, model weights and record layouts remain unchanged. The current desktop core uses 135 and supports personal/Dev 1.18.532 (code 1005). Separately pinned compatibility workers retain the previous personal/Dev 1.18.531 contract 129 and Google Play 1.0.6 contract 119. Results are never relabelled between contracts.
- Validation passed 71 Hub self-tests and 12 packaged authored pages: three parallel current pages plus nine pages across the current 135, personal 129 and Play 119 contracts. Every authored page retained four notes and unchanged PDF bytes. Installed capabilities, exact artifact hashes and fresh automatic 135 page publications verify the deployed pair; these checks do not certify every library page or a new phone installation.
- Configuration, shortcut, Hub creation time and the prior 175/129 fallback were preserved. All 3,187 pre-existing library files remain present: 3,186 payloads are byte-identical; only the generated cache-version index intentionally advanced 129→135. New processing cache files are retained separately. The prior APK 531 remains retained for rollback.
- Android 1.18.532 (code 1005) is published through Windows Library Host with the existing signing identity. The live catalog, downloaded APK and Hub update source/manifest match SHA-256 `e8611c427f7ddf779e8bcce7d132ace5162694d62cd1dc2c940248c4fc262663`. Android emulator verification passed; no physical-phone installation or validation is claimed.
- The reviewed [standalone interpreter source](https://github.com/Luckolite/Sheet-Music-Interpreter/commit/ff3342ef97c911a5f8a9b0384ca299c3aacd39ee) is published on main. The GPL renderer and its corresponding-source packets are unchanged.
- Decoder source fingerprint: `02b4056a05af385080594076ed67729f77d1703966ba42c9bb4dad4877398616`; packaged decoder JAR SHA-256: `200fce0c378c5e73db232592dc0606f1bf22cee762e84e88a17b8f1bbddcec8f`; audio source fingerprint: `6c4634911d56531ac6db8b00c306d2e0be9809538cd29e513e388b70046c0316`.

No Hub tag, GitHub release, prerelease, draft release or replacement download asset is created. Existing public 1.6.159 downloads remain tied to their original build. Android Library publication was verified separately and does not create a Hub release.

Earlier local desktop deployment: Hub 1.6.172 corrects app-version readiness reporting and restores the published personal/Dev worker (2026-10-29):

- The published personal/Dev 1.18.524 APK (code997) actually uses recognition120, verified from its compiled APK and matching source. The previous recognition124 association described the desktop source candidate, not the installed APK. A separately built and pinned120 worker now accompanies Play119 and the current124 candidate without relabelling their results.
- Each app receives processing counts, active workers, retries and failures for its own exact contract. Aggregate desktop counts no longer appear as readiness for another app. Optional contract metadata lets newer apps reject a stale first report after upgrading.
- Android source labels completion as "ready on Hub" and explains that transfer and local preparation may still remain. Those Android changes require the next app update; a Hub update alone cannot change installed app wording.
- Paired updates require both published profiles, `compat/google-play` and `compat/personal-dev`. Explicit qualified roots take precedence and component pins are checked before staged data is replaced. Existing public downloads remain unchanged; no tag or GitHub release is created.
- Validation: 69 Hub self-tests, 15 Android status tests, 13 staging controls, offline Android production Java compilation, and 12 packaged authored pages passed. The installed workers qualify119/120/124 and actual120 pages publish into their own lane. Configuration, shortcut and all2,037 original-file metadata entries were preserved. Phone receipt/usability is a separate check and was not claimed from desktop publication.
- Deployment now recognizes the running installed Hub by pinned bytes when Windows exposes an MSIX-redirected path. An explicitly reused prepared worker is fully compared against staging before retrying; the previous verified pair remains available.

Earlier local desktop deployment: internal Hub 1.6.170 introduced independent app contracts (2026-10-29):

- Google Play 1.0.6 uses its qualified recognition119 worker; the desktop source candidate uses recognition124. Both use Guide299/audio101. The published personal/Dev APK uses120 and therefore also needs its own matching worker, added in172. Authenticated peers retain independent cache contracts, exact worker selection, publication checks and audio completion state. Shared originals and library settings stay in the existing library.
- Hub updates preserve `MusicSheetsNativePage/compat/google-play`; advancing Dev no longer replaces Play's processing contract. Missing or mismatched workers affect their own contract while other supported apps continue. One shared worker limit and fair scheduling cover both apps.
- Validation passed all 68 Hub self-tests, including TLS transfers in both sync directions/orders and restart, plus three normal packaged pages and three pages through each actual app worker. Every authored page retained four notes and unchanged PDF bytes. Live worker qualification confirms both revisions; configuration, shortcut and all 1,890 original-file metadata entries are preserved.
- No Android APK, Play submission, Hub tag or GitHub release is created. Existing public downloads remain tied to their original builds.

Current local desktop deployment: internal Hub 1.6.169 with the matched recognition124 page/audio worker pair (2026-10-28):

- Includes the qualified recognition progress through literal bow-tip and pen-stroke ownership, the retained faded-flag/tremolo packet, and precise device/worker compatibility diagnostics. Existing refusal gates remain; Guide299/audio101 layouts and model weights are unchanged.
- The matching pair passed all 65 Hub self-tests and three parallel authored page smokes with four notes per page and unchanged source PDFs. The [public interpreter source](https://github.com/Luckolite/Sheet-Music-Interpreter/commit/3f365f1d57fa33b7fa277ef861a190620ea4a4b8) passed Windows/Linux CI; all 753 mapped app sources matched reviewed provenance.
- Installed capabilities and exact executable/JAR hashes match the staged pair. Fresh recognition124 capability, page-start and page-publication logs confirm live processing resumed after the prior revision mismatch. Configuration bytes, original library-file metadata, the existing Desktop shortcut and executable creation time are preserved. The previous pair is retained for rollback.
- Decoder source fingerprint: `e6dd280dc0b269e1441bfbc3384844ee305849d83c6fa68762463747d7f8c92d`; decoder JAR SHA-256: `e3390110aaf9fb662851252e47131190f53d90875951c1eb19d79299280f9368`; audio source fingerprint: `6b004edc8d1eb1820a41ec9687fabb60d240bac50ccaec86d7ff593f7e109e37`.

This desktop deployment does not publish an Android APK/Library update or close the remaining recognition audit. Repeated abrupt TLS disconnects remain unqualified for a protocol change without a live reproduction. No Hub tag or GitHub release is created; existing public downloads remain unchanged.

Earlier compatible Android update: Music Sheets 1.18.520 (code 993), paired with internal Hub 1.6.165:

- Ships the reviewed measure-editor warning fixes, converted-sheet refresh, source-beam frame/endpoint recognition, and literal Current-rest playback clock handling. Unqualified faint-beam, tuplet and typed-writer experiments remain outside this update.
- Guide299 and active conversion/baseline producer2 layouts are unchanged. Recognition116 refreshes earlier interpretations; audio99 invalidates completed desktop jobs before the corrected rest-aware clock is resolved. Model weights and the adopted native renderer bundle are unchanged.
- The matched build passed 64 Hub self-tests (including real WAV and cross-process cache identity) and three parallel authored page smokes with four notes per page and unchanged PDFs. Live capabilities, executable/JAR hashes and the fresh processing log verify the installed pair. Existing Hub configuration and Desktop file creation time are preserved.
- Decoder source fingerprint: `86c72cc71a2b98cef037e8d3d6787eede308c171f6c9eb811da9cbcab71093d2`; decoder JAR SHA-256: `5970e47e406a996afe45b9bbd9fdbdf00895089d04f32282c197f900d302a91f`. Audio source fingerprint: `a4fb23981dadc1cfcf900cab2ae662b54b019b5317e94a9ca7d76fa629383959`.
- The stable-signed APK is published through Windows Library Host; its actual download and the Desktop APK offer match SHA-256 `b94cdfcff458ac7d11677aa60730ac3342a36a6af196184104e17a98380094ef`. Android verification passed 233 targeted unit tests, 4,737 arc-layout controls and lint with zero errors; prior unchanged emulator and browser proofs were reused. This task does not claim a new phone installation.
- App source: `09661162ce10ee87a4abeeae1041253eac336cf2`; standalone interpreter: `56128749953b9a202fd1a736736e19e8e29aca4e` with all 676 mapped-source checks passing. The reviewed rest batch passed 14,253 Java tests, 1,030 Python tests (45 skipped), and authored PNG/PDF playback/export smoke checks; cache-epoch follow-up tests passed separately.

These checks cover the exercised inputs and compatibility contracts, not general recognition accuracy. No Hub tag or GitHub release is created. Existing public downloads remain unchanged.

Earlier paired update with Music Sheets 1.18.519 (code 992) and internal Hub 1.6.164:


- Identical source-beam groups and detached columns shared by retained page views are coalesced without changing physical group identity or note-origin occurrences. Contradictory same-ID groups still refuse. The standalone interpreter counterpart is committed on main.
- The matched decoder/page/audio worker pair was rebuilt from shipped 1.18.518 plus the qualified beam-joining repair. Guide 299, recognition 115 and audio 98 retain their existing record and performance contracts; model weights are unchanged.
- All 64 Hub self-tests and three authored parallel page smokes passed. Current source fingerprint: `cd404b86b4ea44aa7555ca76f426042e5dec66213d4bd1b104fa1530d779ada0`; decoder JAR SHA-256: `f0426eab5e333522e4a619c139b5c97c6ebe43516bcd2010d0b5805f69be8bc0`. Audio source fingerprint: `55a0e35e552b2cbbdbe836f5a7fd6698b2787f8ddfc3e55a87d01765de75242f`.
- Desktop Hub/worker deployment is verified by exact executable/JAR checksums, live capabilities and a fresh processing-log capability record. The existing Desktop filename, creation time, icon resources, configuration and library data are preserved; the prior verified pair is retained.
- The signed Android update is published through Windows Library Host. Its live catalog and downloaded APK match SHA-256 `a8420fd09d7626ce70414d81ada76bb1feeba41298bd0ab9727236f940c3faf0` with the existing signing identity. Render revision 43 and the qualified GPL renderer source remain unchanged.

These checks qualify the exercised input and transport contracts, not whole-library recognition accuracy. No Hub tag or GitHub release is created.

Earlier renderer-only Android update: Music Sheets 1.18.518 (code 991), with the internal Hub 1.6.163 pair:

- The signed Android update is published through Windows Library Host. Its live catalog and downloaded APK match SHA-256 `eb23fec6f20bfd88f02e5e511a73cc15c959b76c2eaa96cb95d2f36d4fe44af0`; the signing identity is unchanged.
- Render revision 43 preserves each pitch-specific scoop, plop and falloff on its exact chord head through native import, MusicXML export, archive/reopen, style edits and excerpt cloning. Persistence uses canonical native Note nesting, with no custom score-format tag. Missing, contradictory and ambiguous ownership remains a refusal.
- The owner repair passed 244 procedural assertions, six earlier native regressions, two browser Worker cases and rendered original PDF checks. A separate private generated-score scope check verified exact native/MusicXML/SVG/PDF chord-line ownership across export and archive roundtrips. Other pre-existing notation differences remain outside this repair; this does not close a whole-score accuracy contract.
- Converted-sheet refresh regenerates MusicXML from retained typed source before native reimport. Ownerless external native archives are not guessed or claimed automatically migrated. The [corresponding GPL source and self-contained originals](source/webmscore/unreleased/chordline-note-ownership/README.md) are pinned by source commit `abc6336c6fdb202cedf7726099f90ebb4ba674f4`.
- The deployed Hub/page/audio worker pair remains 1.6.163 with Guide 299, recognition 115 and audio 98. Its existing 64-self-test and three-page packaged smoke qualification remains applicable; this renderer update requires no worker rebuild or minimum-app compatibility change.

No Hub tag, GitHub release or replacement of existing release assets is created.

Earlier paired updates prepared with Music Sheets 1.18.517 and internal Hub 1.6.163:

- Guide format 299, recognition revision 115 and audio format 98 agree across the app, Hub, page worker and audio renderer, retaining historical guide 260-298 support. Current records preserve complete source-beam ownership, typed tremolo clock policies and source-clock/context observations without treating missing or contrary evidence as a timing policy.
- The reviewed decoder includes exact parenthesized-group ownership and current notation/record compatibility. A supplied-measure blank/no-staff page retains matching source-context counts across local and desktop transport. Model weights remain unchanged.
- The matched build passed 64 Hub self-tests, including real WAV output and cross-process audio/cache checks. The packaged page worker processed three authored synthetic pages in parallel, with four notes each and unchanged source PDFs. Real desktop JSON adapter controls preserve chord/beam links, hooks, detached columns and explicit unknown owners.
- Current-layout fixtures and cache-identity checks retain historical wire goldens. Decoder fingerprint: `87757758d47788b5dec5e545f8817d2b094adad37797f320961f38ebcd71c16f`; packaged decoder JAR SHA-256: `6341eb2ecbb8d0eddd7153eb84028df15ad36e50ee83bbacef3b8544e8a5d1fb`.
- The Hub and matching page/audio workers were deployed together after signed Android and emulator verification. Live capabilities, exact executable/JAR checksums and the fresh processing-log capability record confirm Guide 299/recognition 115/audio 98. The Desktop filename, creation time, exact icon resources and configuration are preserved, library storage remains available, and the previous verified pair is retained for fallback.
- The matching Music Sheets 1.18.517 Android update (code 990) is published through Windows Library Host. The live catalog and downloaded signed APK match SHA-256 4e516f0c03eb567b1176b2d973f75edd839c963a858dd265b8b903977b01ff7d; the existing signing identity is preserved. The APK is distributed through Library Host rather than Hub release assets.
- The [GPL renderer source adoption](source/webmscore/adoptions/printed-chordline-shapes-20261024.json) separately records the compiled straight scoop/plop importer and six original native edit/save/reopen/export cases plus two browser Worker cases. It remains separate from the Apache-2.0 standalone interpreter.

These checks qualify the exercised inputs and transport contracts; they do not establish whole-library recognition accuracy. No Hub tag or public release is created.

Earlier paired updates prepared with Music Sheets 1.18.516 and internal Hub 1.6.162:

- Guide format 295, recognition revision 112, and audio format 97 agree across the app, Hub, page worker, and audio renderer. The page worker retains historical guide formats 260–294.
- Current records retain printed cue sizes, multi-rest identity, and exact note ownership for natural harmonics and qualitative outgoing falloffs. The accumulated recognition fixes preserve the reviewed source evidence and existing model weights.
- The matched build passed all 60 Hub self-tests, including real WAV generation, custom recordings, and cross-process audio cache identity. The packaged page worker processed three parallel authored synthetic pages, with four notes each and unchanged source PDFs.
- The Hub and page worker were deployed together. Live capabilities and the processing log confirm guide 295/recognition 112/audio 97 and the verified decoder build. Existing library settings and the Desktop Hub file identity were preserved; the previous verified pair remains available for fallback.

These checks qualify the matched build on the exercised inputs; they do not establish general note-recognition accuracy.

Earlier paired updates prepared with Music Sheets 1.18.513 and internal Hub 1.6.161:

- Recognition revision 86, guide format 291, and audio format 97 remain aligned across the app, Hub, and page worker.
- Labelled graphical bends retain quarter-tone amounts and return strokes. Explicit whammy-bar arrows preserve pitch direction; up/down strums order chord attacks by string. Native PDF text keeps separate chord frets from becoming a false tall numeric compound.
- Attack-local up-bow and down-bow directions survive recognition, retained conversion, rendering, and MusicXML export without becoming persistent playback state. Guide 291 validates these directions while preserving historical guide layouts.
- Literal-rest breath ownership and finite staff boundaries prevent displaced release marks; sparse hollow-note checks reject staff-closed slur pockets while preserving independently proved hollow heads.
- The Android update integrates Studio recording and review improvements, retained meter previews, compact Tracks sizing, and Rainfall theme retirement with preference migration.
- Reviewed recognition fixes preserve printed meter, key-header, tenuto, arpeggio, and rest ownership; finite beamed figures no longer produce false quarter rests.
- Exact beam arithmetic now supports Android 8 without changing signed rounding or overflow behavior.
- Current-format synthetic fixtures and cache-identity checks cover the matched Hub/worker pair while retaining historical wire-format tests.
- The matched pair passed 57 Hub self-tests, three parallel synthetic pages, and four original gesture PDF imports. All 34 bundled interpreter modules match reviewed source. Live capabilities and processing logs confirm guide 291/recognition 86/audio 97; the signed Android update is verified in Windows Library Host.

These changes are separate from the existing [1.6.159 public downloads](RELEASE.md). Existing release tags and assets remain unchanged.
