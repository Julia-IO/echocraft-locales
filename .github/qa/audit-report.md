# es-ES terminology audit — 2026-12-10

**92 mapped es-ES strings (of 250) checked across 43 of 55 concepts (`check_term` on all 55: 55 found — 4 only when looked up by name, because their IDs contain a space; 0 have allowed/forbidden variants). 86 unique texts validated in `validate_translation` (1 call): 0 forbidden, 0 info. Findings: 10 term-mismatch strings (5 concepts), 3 song-sense "track" strings, 11 availability strings (6 concepts), 0 forbidden/info, 0 stale English labels. Black Ice ontology re-keyed since the baseline (see heads-up). 0 target labels proposed, 6 candidates submitted (6 added, 0 repeats).**

> **Heads-up — conceptIds do not match the baseline.** None of the 35 IDs in `main`'s baseline refer to the same concept any more (e.g. `feat_00000010` was Melody Generator, now Piano Roll; Melody Generator is now `ai t_00000001`). Matching by ID is impossible, so concepts were matched to the baseline **by English name** for the status/term/availability comparison below, and the baseline was rewritten under the current IDs. Only four labels could be carried over as retired English labels (name-matched: "Melody Composer", "Shared Project", "Comment & Marker", "Virtual Instrument"). A terminologist should confirm the re-key is intended. Also: four concept IDs contain a space (`ai t_0000000N`, `add-_0000000N`) and `check_term` finds them only by name.
>
> Related: open PR #51 (same-day audit on branch `audit/es-ES-2026-12-10`) ran against an earlier ontology state (availability mostly `not_set`, 54 concepts). This run sees 55 concepts with availability populated, so it additionally reports availability findings and the Free Trial mismatch.

## New since last audit

Compared with `main`'s report (2026-11-09). All concepts are "new" by ID; name-matched changes are under Status changes.

- **Term mismatches against approved terms — 10 strings** (details under Term match): Sample Library ×4, Track Metadata Editor ×2, One-Click Distribution ×2, Arrangement Timeline ×1, Free Trial ×1.
- **Availability `not_available` — 11 strings** (details under Market availability): Studio Pro, Studio Max, Jam Session, Loudness Analyzer, One-Click Distribution, Track Metadata Editor. Studio Pro/Max were `planned` before; the other four were `available`.
- **Song-sense "track" rendered as "pista" — 3 strings** (details under Terminology decisions).
- **New candidates submitted — 6**: Key, Sound Design, Metronome, Stem Export, MP3 Export, WAV/FLAC Export.

## Resolved since last audit

- `onboarding:plan_features.chord_progression_generator`, `dashboard:nav.chord_progression` — availability was `planned`; Chord Progression Generator is now `available`.
- `onboarding:plan_features.comments_markers` — was `not_available`; now `available`.
- `onboarding:plan_features.version_history` — was `planned`; now `available`.
- `onboarding:plans.studio_starter_name`, `onboarding:plan_features.feature_includes_studio_pro`, `onboarding:plan_selection.audience_tab_studio` — Studio Starter and the Studio family were `planned`; now `available`.
- `onboarding:plan_features.scale_assistant`, `dashboard:nav.ai_composition`, `dashboard:studio.ai_composition_label`, `sample:sample_strings.track_type_midi_description` — availability was `not_set`; now `available`.
- `onboarding:plan_features.punch_in_recording` — case-only mismatch; the approved term is now "grabación con punch-in" and the string matches.
- `onboarding:plan_features.arrangement_timeline` — was "in sync" after a status change; it is now a term mismatch again (see Term match).
- Stem Separation, Smart Mix Assistant, Lyric Assistant (concepts with no es-es term) no longer exist in the ontology. Judgment call; no strings were affected.

## Status changes

Name-matched against the baseline (IDs unusable). Strings listed are the ones the concept maps to.

Term changed in Black Ice:

- Sample Library: "biblioteca de samples" (pending) → "librería de samples" (approved). Strings still use the old term; see Term match.
- Arrangement Timeline: "línea de tiempo de arreglos" → "línea de tiempo del arreglo". Strings still use the old term; see Term match.
- One-Click Distribution: "distribución con un clic" → "distribución en un clic", and `available` → `not_available`. See Term match.
- Track Metadata Editor: "editor de metadatos de pista" → "editor de metadatos del tema", and `available` → `not_available`. See Term match.
- Punch-In Recording: "grabación con Punch-In" → "grabación con punch-in" (case only). String already matches: `onboarding:plan_features.punch_in_recording`.
- Comments & Markers (was Comment & Marker): "comentario y marcador" → "comentarios y marcadores", `not_available` → `available`. String in sync: `onboarding:plan_features.comments_markers`.
- Shared Projects (was Shared Project): "proyecto compartido" → "proyectos compartidos". String in sync: `onboarding:plan_features.shared_projects`.
- Virtual Instruments (was Virtual Instrument): "instrumento virtual" → "instrumentos virtuales". Strings in sync: `onboarding:plan_features.virtual_instruments_10`, `onboarding:plan_features.virtual_instruments_40`.

Availability changed (es-es term unchanged):

- Studio Pro `planned` → `not_available`: `onboarding:plans.studio_pro_name`, `onboarding:plan_features.feature_includes_studio_pro_all`.
- Studio Max `planned` → `not_available`: `onboarding:plans.studio_max_name`.
- Jam Session `available` → `not_available`: `onboarding:plan_features.real_time_jam_sessions`, `onboarding:plan_features.unlimited_jam_sessions`.
- Loudness Analyzer `available` → `not_available`: `export:export.loudness_check_title`, `onboarding:plan_features.loudness_analyzer`.
- Studio Starter `planned` → `available`: `onboarding:plans.studio_starter_name`, `onboarding:plan_features.feature_includes_studio_pro`.
- Studio (plan family) `planned` → `available`: `onboarding:plan_selection.audience_tab_studio`.
- Chord Progression Generator `planned` → `available`: `onboarding:plan_features.chord_progression_generator`.
- Version History `planned` → `available`: `onboarding:plan_features.version_history`.
- Scale Assistant `not_set` → `available`: `onboarding:plan_features.scale_assistant`.
- AI Composition `not_set` → `available`: `dashboard:nav.ai_composition`, `dashboard:studio.ai_composition_label`, `sample:sample_strings.track_type_midi_description`.

Status `pending` → `approved` (term and availability unchanged, strings in sync): MIDI Editor `onboarding:plan_features.midi_editor`; Pattern Sequencer `onboarding:plan_features.pattern_sequencer`; Piano Roll `onboarding:plan_features.piano_roll`; Effects Rack `onboarding:plan_features.effects_rack`; Melody Generator `dashboard:nav.melody_generator`, `onboarding:plan_features.melody_generator`, `sample:sample_strings.field_key_helper`; Mastering Chain `export:export.mastering_chain_toggle`, `onboarding:plan_features.mastering_chain`; Style Transfer `onboarding:plan_features.style_transfer`; Creator Starter `onboarding:plans.creator_starter_name`, `onboarding:plan_features.feature_includes_starter`, `onboarding:plan_features.feature_includes_studio_starter`; Creator Pro `onboarding:plans.creator_pro_name`, `onboarding:plan_features.feature_includes_creator_pro`; Creator Max `onboarding:plans.creator_max_name`, `onboarding:plan_features.feature_includes_creator_max`; Creator (family) `onboarding:plan_selection.audience_tab_creator`.

New concepts (not in the baseline by name), reported once: Extra Sample Storage, Chord Detection (`pending`, `not_set`), Free Trial, Additional User Seats, Instrument Presets, Track, Learning, Sound Pack, Drum Pattern Generator, Instruments, Pattern, Take, EQ & Compression, Virtual Synths, Recording, Export, Distribution, Creation, Collaboration, Audio Comping, Drum Machines, Mixing & Mastering, Chord Explorer, Interactive Lessons, Project. Removed from the ontology since the baseline: MP3 Export, WAV/FLAC Export, Stem Separation, Smart Mix Assistant, Lyric Assistant.

## English label changes

None by ID. By name, three labels differ from the baseline: "Shared Project" → "Shared Projects", "Comment & Marker" → "Comments & Markers", "Virtual Instrument" → "Virtual Instruments". All strings already use the current label (in sync, none stale). es-es term changes are listed above; whether the es-es term should follow is a terminologist's call.

## Term match

Approved terms; the es-ES wording differs.

- `feat_00000012` Sample Library: "biblioteca de samples" vs approved "librería de samples" — 4 strings. The note says "biblioteca" is more correct but rarer; reviewer should confirm before editing.
  - `dashboard:nav.sample_library` (`locales/*/dashboard.json:13`)
    - en-US: "Sample Library"
    - es-ES: "Biblioteca de samples" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_20gb` (`locales/*/onboarding.json:161`)
    - en-US: "Sample Library (20 GB)"
    - es-ES: "Biblioteca de samples (20 GB)" (expected: "librería de samples")
  - `onboarding:plan_features.sample_library_100gb` (`locales/*/onboarding.json:162`)
    - en-US: "Sample Library (100 GB)"
    - es-ES: "Biblioteca de samples (100 GB)" (expected: "librería de samples")
  - `onboarding:plan_features.sample_library_200gb` (`locales/*/onboarding.json:163`)
    - en-US: "Sample Library (200 GB)"
    - es-ES: "Biblioteca de samples (200 GB)" (expected: "librería de samples")
- `feat_00000039` Track Metadata Editor: "metadatos de pista" vs approved "editor de metadatos del tema" (the note rejects "metadatos de la pista", the lane sense) — 2 strings
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista" (expected: "editor de metadatos del tema")
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista" (expected: "editor de metadatos del tema")
- `feat_00000019` One-Click Distribution: "con un clic" vs approved "en un clic" — 2 strings
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic" (expected: "distribución en un clic")
  - `export:export.distribution_cta` (`locales/*/export.json:24`) — verb CTA, so judgment call on the exact form
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic" (expected: "distribución en un clic")
- `feat_00000014` Arrangement Timeline: "de arreglos" vs approved "del arreglo" (the note says weak evidence for the phrase) — 1 string
  - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`)
    - en-US: "Arrangement Timeline"
    - es-ES: "Línea de tiempo de arreglos" (expected: "línea de tiempo del arreglo")
- `plan_00000025` Free Trial: "Probar gratis" vs approved "prueba gratuita". The note rejects "prueba gratis", and the market profile says "gratis" is only for no-cost access. Judgment call, because the string is a verb CTA — 1 string
  - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`)
    - en-US: "Start Free Trial"
    - es-ES: "Probar gratis" (expected: "prueba gratuita", e.g. "Empezar prueba gratuita")

## Forbidden variants

None. 0 `forbidden`, 0 `info`. 86 unique texts (92 mapped strings) validated; no concept has allowed or forbidden variants defined. (The tool reported `scanned: 54`.)

## Market availability

`not_available` concepts presented as part of the offer — 11 strings:

- `plan_00000001` Studio Pro — 2 strings
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`)
    - en-US: "Studio Pro"
    - es-ES: "Studio Pro"
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`)
    - en-US: "Everything in Studio Pro, plus:"
    - es-ES: "Todo lo incluido en Studio Pro y además:"
- `plan_00000006` Studio Max — 1 string
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`)
    - en-US: "Studio Max"
    - es-ES: "Studio Max"
- `feat_00000009` Jam Session — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`)
    - en-US: "Real-Time Jam Sessions"
    - es-ES: "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`)
    - en-US: "Unlimited Jam Sessions"
    - es-ES: "Jam sessions ilimitadas"
- `feat_00000017` Loudness Analyzer — 2 strings
  - `export:export.loudness_check_title` (`locales/*/export.json:17`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
- `feat_00000019` One-Click Distribution — 2 strings
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
- `feat_00000039` Track Metadata Editor — 2 strings
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"

Unknown availability (`not_set`), listed once: `ai t_00000005` Chord Detection (`pending`). No strings affected.

## Terminology decisions (song-sense "track")

Concept Track = editor lane → "pista". The market profile says a finished song is "tema", never "pista"/"track". These strings use "track" in the song sense but es-ES says "pista" — 3 strings. Not flagged as term mismatches; the product team should decide.

- `export:export.dialog_title` (`locales/*/export.json:12`)
  - en-US: "Export your track"
  - es-ES: "Exporta tu pista"
- `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`)
  - en-US: "Your track is louder than most streaming platforms allow. It may be turned down on playback."
  - es-ES: "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming."
- `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`)
  - en-US: "Make your first tracks"
  - es-ES: "Crea tus primeras pistas"

## Target labels proposed

None. Every concept returned an es-es term, so `propose_translation` was not called.

## New-concept candidates

Response: `added: 6`, `counted_as_repeats: 0`, `hidden_previously_rejected: 0`, `resurfaced_for_review: 0`, no errors.

- Key — "tonalidad", 4 strings
- Sound Design — "diseño de sonido", 3 strings
- Metronome — "metrónomo", 2 strings (submitted with locale `en-US` instead of `en-us`; the API accepted it)
- Stem Export — "exportar stems", 3 strings (`export.json` notes cite `feat_00000273`, which is not in the ontology)
- MP3 Export — "exportación MP3", 2 strings (judgment call: may be covered by Export; es-ES uses a noun form where the approved Export term is the infinitive "Exportar")
- WAV/FLAC Export — "exportación WAV/FLAC", 2 strings (same caveat)

## Other observations

- `onboarding:plan_features.mastering_chain` (`onboarding.json:166`): matches the approved term; no action.
- `dashboard:nav.chord_progression` (`dashboard.json:16`, "Progresiones de acordes"): left unmapped; the label is shorter than "Chord Progression Generator" (judgment call, carried over).
- `onboarding:profile_setup.field_role_option_sound_designer` (`onboarding.json:86`): "Diseño de sonido" names the discipline, not the role.
- The en-US `_notes` for `onboarding.json` style_transfer say "Do not translate"; the ontology es-es term is translated.

## Affected string IDs

1. Needs a string fix
```
dashboard:nav.sample_library  feat_00000012  term-match
export:export.distribution_cta  feat_00000019  term-match, availability
export:export.metadata_cta  feat_00000039  term-match, availability
onboarding:plan_features.arrangement_timeline  feat_00000014  term-match
onboarding:plan_features.one_click_distribution  feat_00000019  term-match, availability
onboarding:plan_features.sample_library_100gb  feat_00000012  term-match
onboarding:plan_features.sample_library_200gb  feat_00000012  term-match
onboarding:plan_features.sample_library_20gb  feat_00000012  term-match
onboarding:plan_features.track_metadata_editor  feat_00000039  term-match, availability
onboarding:plan_selection.cta_start_trial  plan_00000025  term-match
```
2. Needs a product or terminology decision
```
export:export.dialog_title  proj_00000004  song-sense-track
export:export.loudness_check_title  feat_00000017  availability
export:export.loudness_too_loud_warning  proj_00000004  song-sense-track
onboarding:plan_features.feature_includes_studio_pro_all  plan_00000001  availability
onboarding:plan_features.loudness_analyzer  feat_00000017  availability
onboarding:plan_features.real_time_jam_sessions  feat_00000009  availability
onboarding:plan_features.unlimited_jam_sessions  feat_00000009  availability
onboarding:plans.creator_starter_tagline  proj_00000004  song-sense-track
onboarding:plans.studio_max_name  plan_00000006  availability
onboarding:plans.studio_pro_name  plan_00000001  availability
```
3. Changed in Black Ice, strings already in sync
```
onboarding:plan_features.chord_progression_generator  ai t_00000003  availability-change
onboarding:plan_features.comments_markers  feat_00000044  term+availability-change
onboarding:plan_features.punch_in_recording  feat_00000040  term-change
onboarding:plan_features.scale_assistant  feat_00000048  availability-change
onboarding:plan_features.shared_projects  feat_00000013  term-change
onboarding:plan_features.version_history  feat_00000018  availability-change
onboarding:plan_features.virtual_instruments_10  feat_00000049  term-change
onboarding:plan_features.virtual_instruments_40  feat_00000049  term-change
onboarding:plan_selection.audience_tab_studio  plan_00000026  availability-change
onboarding:plans.studio_starter_name  plan_00000005  availability-change
