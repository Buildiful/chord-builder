# Chord Builder by Buildiful®

Build chord accompaniments for your melodies, one chord at a time. Chord Builder is a free, browser-based tool with no account or backend required.

## Use

1. Open a Builditty song (`.builditty`), MIDI (`.mid`/`.midi`), uncompressed partwise MusicXML (`.musicxml`/`.xml`) or a saved Chord Builder project (`.chordbuilder`). Alternatively enter note names with optional quarter-note durations, or try the example.
2. Select a bar, beat or half-beat step. Click the timeline or choose start and end positions to create a section. Existing chord blocks can be clicked to edit them. Sections can span multiple bars and need not align with melody notes.
3. Select a suggested chord or use All chords to choose a root and quality. Preview it with the melody; use **Use chord & next** to apply it and advance. Overlapping existing chord intervals are split or replaced; Clear section removes accompaniment only in the selected range. Undo reverses the last chord edit.
4. Play the whole arrangement, melody only or accompaniment only; choose block or broken chords. Save an editable project or export a standard type-1 MIDI with separate melody and accompaniment tracks.

Note coverage is the fraction of sounding melody duration whose pitch classes occur in a chord. Suggestions also consider the estimated/selected major or minor key, the first sounding note and previous chord. These are heuristics, not rules or guarantees of musical suitability. Chord choices are unrestricted. The key selector does not transpose the melody. Six-eight and other compound eighth-note meters use dotted-quarter beats.

## Import scope

- Builditty v1 song files are read directly, including note durations, lyrics, title, composers and tempo. No update to Builditty is necessary.
- MIDI type 0/1 with PPQ timing: prefers a monophonic non-percussion track named Melody, otherwise chooses the one with the most notes (higher average pitch breaks ties); the original initial tempo and meter are used, with later changes ignored. Export a melody-only MIDI for predictable results. MIDI sustain, repeats, expressive timing controllers and program changes are not reproduced.
- MusicXML: first pitched part and voice; additional simultaneous notes are ignored. Basic ties, rests, lyrics, divisions and initial meter/tempo are supported. Later tempo and meter changes, repeats, grace notes, ornamentation and expressive markings are not reproduced. Compressed `.mxl` is not supported.
- Manual example: `C4 D4 E4:2 R:0.5 F#4:0.5 G4:2`. Durations are in quarter-note units. Rests are represented by gaps.
- Files must be at most 8 MB; melodies are limited to 12,000 notes and 4,096 quarter-note beats. Native projects preserve the editable chord intervals, key choice and accompaniment style. The workspace is not automatically saved.

## Development and deployment

Run `python3 -m http.server 8000` from this directory and open `http://localhost:8000/`. Publish this folder's contents at the root of the `chord-builder` GitHub repository, including `.nojekyll`. No build step or package install is needed. The interface uses standard HTML, CSS, JavaScript and Web Audio.

Run `node tests/music.test.js` for core regression tests.

## Privacy and analytics

Melody processing, editing, playback and exports happen locally. The official Buildiful Tool Shell and Analytics v2.1.0 are included. The analytics module uses only the allowlisted action names and does not receive song content or filenames. See `privacy.html` and `ANALYTICS.md` for details; independently verify the GA4 property settings and regional behavior before publishing.

## License

Source code is MIT-licensed. Official Buildiful® branding is excluded; see `LICENSE` and `TRADEMARKS.md`.
