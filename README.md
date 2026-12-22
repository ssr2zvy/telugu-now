# telugu-now

Telugu audio and reading app with no English on the learning screens, leading with the thesis that translating between languages to learn words makes it slower to expand vocabulary in the long run. Uses native speech corpora, a custom Telugu morphological parser, pixel-level glyph segmentation, and two-stage forced audio alignment. Users cycle through observations from curated datasets, and the learner must either type the audio played on the screen or speak the text displayed. The questions are followed by an answer page which gives either the correct audio or transcribed text. 

```mermaid
flowchart LR
  Raw["FLEURS · Shrutilipi · IndicVoices"] --> ETL["Python ETL<br/>data-transform/"]
  ETL --> Corpus["SQLite + SHA-256<br/>Tigris S3 Catalogs"]
  Corpus --> Server["Node / Hono API<br/>upa/server/"]
  Server --> Parser["Telugu Parser Worker<br/>221k Lexicon · 3,181 Rules · 1,275-Node DAG"]
  Server --> Align["Two-Stage Forced Alignment<br/>libespeak-ng (ctypes) + MFCC / DTW"]
  Server --> UI["Zero-English React / Canvas UI<br/>Abugida Vowel/Consonant Segmentation · Waveform Magnifier"]
```

---

## Standout Features

- **Visually separates vowels and consonants that Telugu script merges together**
  - [telugu-gradient-renderer.ts](upa/frontend/src/observation/telugu-gradient-renderer.ts) renders bare and modified glyphs at 2× scale, splits the base consonant from attached vowel strokes with geodesic distance transforms and connected components (`principalBase`), and loads precomputed RLE font masks built at compile time ([generate-telugu-alignments.mjs](upa/scripts/generate-telugu-alignments.mjs)).
  - Telugu is an abugida: vowel signs (`గుణింతాలు`) and consonant conjuncts (`వత్తులు`) attach to a base consonant, and OpenType fuses them into a single glyph so CSS can't color them separately without breaking ligatures. Learning screens also stay Telugu-only so English doesn't distract from reading and listening.

  ![Zero-English reader with abugida glyph rendering](docs/screenshots/01-hero-desktop.png)

- **Fine-grained pause, zoom, checkpoints, and playback down to single words or syllables**
  - [AudioScrubber.tsx](upa/frontend/src/observation/audio/AudioScrubber.tsx), [magnifier-waveform.ts](upa/frontend/src/observation/audio/magnifier-waveform.ts), [bookmarks.ts](upa/frontend/src/observation/audio/bookmarks.ts), [PlaybackSpeedPopover.tsx](upa/frontend/src/observation/audio/PlaybackSpeedPopover.tsx), and [useAudioPlayer.ts](upa/frontend/src/observation/audio/useAudioPlayer.ts) extract 160 peaks/sec waveform data and max-pool it into a 0.25–2s hold-to-zoom magnifier lens. It also handles timestamp bookmarks, playback speed, audio prewarming, and silent lead-in protection for recordings.
  - Standard HTML `<audio>` scrubbers are too coarse to replay one fast syllable inside a long sentence. Fake decorative waveforms also make it hard to tell where silence ends and speech starts, so silence stays flat here.

  ![Zoomed waveform magnifier lens with bookmark and speed controls on mobile](docs/screenshots/01-hero-mobile.png)

- **Double-click any word or letter to isolate its audio from messy real-world sentences**
  - [alignment-engine.py](upa/server/src/services/alignment-engine.py) calls `libespeak-ng` through Python `ctypes` phoneme callbacks to synthesize a reference utterance, then runs two-pass MFCC + Dynamic Time Warping against the real recording (10 ms hop for sentence-to-word boundaries, 5 ms hop for word-to-grapheme slices). Double-tapping checks offscreen Canvas alpha pixels ([visible-glyph-hit-testing.ts](upa/frontend/src/observation/visible-glyph-hit-testing.ts)) to open Word Profile ([WordProfile.tsx](upa/frontend/src/observation/word/WordProfile.tsx)) and Letter Profile ([LetterProfile.tsx](upa/frontend/src/observation/word/LetterProfile.tsx)).
  - Real native speech has uneven pacing, background noise, and words running together, so running a neural ASR model on every clip is heavy. On the UI side, overhanging Telugu vowel signs spill into neighboring `DOMRect` boxes, so normal DOM hit-testing picks the wrong character.

  ![Isolated Letter Profile showing single-letter audio scrubber for డు](docs/screenshots/02-letter-alignment.png)

- **Learn word meanings visually without English using AI image generation and licensed web image search**
  - [WordProfile.tsx](upa/frontend/src/observation/word/WordProfile.tsx) and [word-image-service.ts](upa/server/src/services/word-image-service.ts) pair every word with two visual lookup paths: context-aware AI image generation via Pollinations ([pollinations-service.ts](upa/server/src/services/pollinations-service.ts), coalescing concurrent duplicate requests by SHA-256 prompt key with a retry buffer so storage failures do not trigger a second API call) and streaming Creative Commons (`CC BY 4.0` and `CC BY-SA 4.0`) web image search via Serper ([serper-image-search-service.ts](upa/server/src/services/serper-image-search-service.ts)). The SERP pipeline runs DNS and IP SSRF checks, parses source pages with Cheerio to verify CC 4.0 licenses, streams accepted results over NDJSON, and persists rejected URLs and pagination cursors in content-hashed local galleries ([word-image-store.ts](upa/server/src/services/word-image-store.ts)).
  - Showing English dictionary definitions pulls learners back into translating instead of reading directly in Telugu. Pairing words with generated illustrations or vetted Creative Commons photos conveys concrete meaning visually while keeping learning screens 100% Telugu-only.

  ![Word Profile showing Telugu word paired with generated visual meaning illustration](docs/screenshots/02b-word-visual-meaning.png)

- **Progresses through related words and grammatical concepts automatically**
  - A stdlib-only Python parser ([core_parser/parser.py](data-transform/scripts/parse-core/parser/core_parser/parser.py), [corpus_analyze_end_peel.py](data-transform/scripts/build-grammar/parser/corpus_analyze_end_peel.py), [build_grammar.py](data-transform/scripts/build-grammar/build_grammar.py)) peels right-edge modifiers off spoken words and checks them against a 221,895-word lexicon ([lexicon_full.txt](data-transform/scripts/build-grammar/parser/lexicon_full.txt)) and 3,181-rule recursive grammar ([grammar.json](data-transform/scripts/build-grammar/parser/grammar.json)). Mastery walks a 1,275-node, 3-core DAG ([graph.json](data-transform/scripts/parse-core/graph.json)) that moves up after 3 consecutive correct answers per object ([parsing/state.ts](upa/server/src/parsing/state.ts)), using normal-CDF (`erfcApprox`) complexity sampling ([selection-engine.ts](upa/server/src/services/selection-engine.ts)) and a shared parse cache ([ParserDetailPage.tsx](upa/frontend/src/settings/pages/ParserDetailPage.tsx)). Modifier Mode ([ModifierView.tsx](upa/frontend/src/modifiers/ModifierView.tsx), [modifiers/routes.ts](upa/server/src/modifiers/routes.ts), [modifiers/import.ts](upa/server/src/modifiers/import.ts)) adds a 173-entry (321-example) Unicode transformation catalog ([catalog-v43.json](upa/shared/modifiers/catalog-v43.json)) for drilling `base + modifier → result` directly.
  - Telugu stacks suffixes and modifiers onto roots, so plain dictionary lookups or word-frequency lists miss how words actually relate. Parsing real corpus words directly lets progression track real grammar without external NLP binaries or API calls.

  ![All-time parser search cache and Core 1-3 mastery progress](docs/screenshots/04-parser-mastery.png)
  ![Modifier Mode transformation card](docs/screenshots/03-modifier-mode.png)

- **Pulls messy native audio from curated speech datasets**
  - Python ETL scripts ([prepare.py](data-transform/scripts/create-tigris-schema/prepare.py), [extract-sample-data/](data-transform/scripts/extract-sample-data), [corpus-availability.ts](upa/server/src/services/corpus-availability.ts)) take raw `FLEURS`, `Shrutilipi`, and `IndicVoices` files, drop bad transcripts and audio, score grapheme complexity, and write atomic SQLite + SHA-256 Tigris S3 catalogs. In-app diagnostics show the live Guider/Searcher/Parser prefetch chain, slot preparation state, event logs, and dataset row counts ([CurrentSearch.tsx](upa/frontend/src/settings/pages/CurrentSearch.tsx), [QueueViewPage.tsx](upa/frontend/src/settings/pages/QueueViewPage.tsx), [DataSourcesPage.tsx](upa/frontend/src/settings/pages/DataSourcesPage.tsx)).
  - Raw public speech datasets have mismatched formats, corrupt audio, and noisy transcripts. Fetching them on demand causes lag and broken clips mid-session, so they have to be cleaned, indexed, and prefetched ahead of time.

  ![Live prefetch chain search and FLEURS corpus details](docs/screenshots/05-live-pipeline-and-etl.png)

- **Native Telugu typing and text editing on desktop and mobile without breaking ligatures**
  - [GoogleTeluguKeyboard.tsx](upa/frontend/src/observation/GoogleTeluguKeyboard.tsx) and [useKeyboardSelection.tsx](upa/frontend/src/observation/useKeyboardSelection.tsx) turn off native WebKit touch editing and implement custom grapheme-aware selection, drag handles, and a floating caret lens, while stripping ~15 unassigned Unicode code points from Google's InScript layout. [keyboard-text-layout.ts](upa/frontend/src/observation/keyboard-text-layout.ts) measures shaped Telugu text by binary-searching `Range.getClientRects()` over the visible viewport and measuring selection ranges as a whole.
  - Wrapping Telugu characters in `<span>` tags breaks OpenType ligatures. Native mobile WebKit editing also fights custom virtual keyboards and splits multi-codepoint Telugu clusters on cursor moves and backspace.

  ![Custom Telugu InScript keyboard and text editor](docs/screenshots/06-telugu-keyboard-editor.png)
