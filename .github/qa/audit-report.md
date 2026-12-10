# es-ES terminology audit — 2026-12-10

**60 mapped es-ES strings (of 250) checked across 37 of 54 concepts (check_term on all 54: 54 found — 7 only when looked up by name, see note; 0 have allowed/forbidden variants); 54 unique texts validated in `validate_translation` (1 call): 0 forbidden, 0 info. Findings: 10 term-mismatch strings (7 concepts' wording differs from approved), 0 forbidden/info, ontology re-keyed (see Status changes), 0 English label changes by ID, 0 availability findings. 0 target labels proposed, 10 candidates submitted (8 added, 2 repeats).**

> **Heads-up — Black Ice ontology was re-keyed.** None of the 35 conceptIds in the previous baseline refer to the same concept any more (e.g. `feat_00000010` was Melody Generator, now Piano Roll). The current ontology has 54 concepts, all `approved`, and es-es availability is `not_set` for all but 4. Because matching is by conceptId, every concept below is "new" and nothing is reported as a status/label change; baseline was rewritten from scratch (old `en_previous_terms` were not carried over because IDs were reused by different concepts). A terminologist should confirm this re-key is intended.

## New since last audit

All 54 current concepts are new by ID (see heads-up). Findings that were not in the previous report:

- Term mismatches against **approved** terms — 10 strings (details under Term match):
  - `feat_00000012` Sample Library: "biblioteca de samples" vs approved "librería de samples" — 4 strings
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
  - `feat_00000039` Track Metadata Editor: "metadatos de pista" vs approved "editor de metadatos del tema" (note: "metadatos de la pista" is a rejected lane-sense rendering) — 2 strings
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
    - `export:export.distribution_cta` (`locales/*/export.json:24`)
      - en-US: "Release with One-Click Distribution"
      - es-ES: "Distribuir con un clic" (expected: "distribución en un clic"; verb CTA — judgment call)
  - `feat_00000014` Arrangement Timeline: "de arreglos" vs approved "del arreglo" (note: weak evidence for the combined phrase) — 1 string
    - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`)
      - en-US: "Arrangement Timeline"
      - es-ES: "Línea de tiempo de arreglos" (expected: "línea de tiempo del arreglo")
  - `plan_00000025` Free Trial: "Probar gratis" vs approved "prueba gratuita" (market profile: trial → prueba gratuita; "gratis" only for no-cost access) — 1 string, judgment call on CTA wording
    - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`)
      - en-US: "Start Free Trial"
      - es-ES: "Probar gratis" (expected term: "prueba gratuita")
- Song-sense "pista" (market profile: finished song → "tema"; "pista" = editor lane only; concept `proj_00000004` Track = lane, "Never track" for songs) — 3 strings, judgment call
  - `export:export.dialog_title` (`locales/*/export.json:12`)
    - en-US: "Export your track"
    - es-ES: "Exporta tu pista"
  - `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`)
    - en-US: "Your track is louder than most streaming platforms allow. It may be turned down on playback."
    - es-ES: "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming. Es posible que le bajen el volumen al reproducirla."
  - `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`)
    - en-US: "Make your first tracks"
    - es-ES: "Crea tus primeras pistas"
- 10 new-concept candidates submitted (8 added) — see below.

## Resolved since last audit

Previous findings no longer present (reasons are my judgment; reviewers may disagree):

- `onboarding:plan_features.punch_in_recording` (feat_00000266, case-only mismatch): Black Ice term is now "grabación con punch-in" (matches es-ES "Grabación con punch-in").
- Availability findings for `dashboard:nav.chord_progression`, `onboarding:plan_features.chord_progression_generator`, `onboarding:plan_features.comments_markers`, `onboarding:plan_features.version_history`, `onboarding:plan_selection.audience_tab_studio`, `onboarding:plans.studio_starter_name`, `onboarding:plan_features.feature_includes_studio_pro`, `onboarding:plans.studio_pro_name`, `onboarding:plan_features.feature_includes_studio_pro_all`, `onboarding:plans.studio_max_name`: es-es availability is now `not_set` (or `available` for Version History); no `planned`/`not_available` concept remains. Note this follows the ontology re-key, so it may reflect lost data rather than a real change.
- `dashboard:nav.chord_progression` ("Chord Progression") no longer maps to any concept (previous judgment-call mapping to Chord Progression Generator dropped; the label is a short nav form).
- `feat_00000267` status change (Arrangement Timeline, pending → approved): ID no longer exists; superseded by `feat_00000014` (see Term match).
- Previously-unmapped concepts `feat_00000269` Stem Separation, `feat_00000270` Smart Mix Assistant, `feat_00000271` Lyric Assistant are no longer in the ontology.
- Carried-over observation about `feat_00000010` en_previous_terms: moot (ID reused by Piano Roll).

## Status changes

- Ontology re-keyed: 0 of 35 baseline conceptIds map to the same concept; 54 current concepts all treated as "new concept". All are `approved`. Name-level differences vs the old snapshot (informational, not per-ID changes): es-es availability `available`/`planned` → `not_set` for most concepts; es-es terms changed for Sample Library (biblioteca → librería), Arrangement Timeline (de arreglos → del arreglo), One-Click Distribution (con → en), Track Metadata Editor (de pista → del tema), Jam Session (jam session → Jam Session), Comments & Markers / Shared Projects / Virtual Instruments (singular → plural labels); MP3 Export and WAV/FLAC Export no longer exist as concepts (submitted as candidates); Studio Starter/Pro/Max availability `planned` → `not_set`.
- No string uses a retired label from the old baseline ("Melody Composer" does not appear in en-US).

## Term match

Mismatches against approved terms are listed in full under "New since last audit" (10 strings across `feat_00000012`, `feat_00000039`, `feat_00000019`, `feat_00000014`, `plan_00000025`). The other 50 mapped strings match.

## Forbidden variants

None. 0 `forbidden`, 0 `info` (54 texts scanned). No concept has allowed/forbidden variants defined.

## Market availability

No `planned` / `not_available` concepts in es-es. Unknown (`not_set`) availability — listed once, not flagged per string: all concepts except Virtual Synths, Track Metadata Editor, Version History, Additional User Seats (`available`). Notably, no es-es concept is marked `not_available`, so the market profile's rule "never promote Distribution, region-licensed sound packs or AI Style Transfer unless marked available" cannot be confirmed: `feat_00000019` One-Click Distribution and `ai t_00000002` Style Transfer are `not_set` in es-es while en-us marks them `available`. Strings: `onboarding:plan_features.one_click_distribution` (174), `onboarding:plan_features.style_transfer` (171), `export:export.distribution_cta` (24), `export:export.loudness_*` n/a.

## Target labels proposed

None. Every concept returned an es-es term. No `propose_translation` calls.

## New-concept candidates

Response: `added: 8`, `counted_as_repeats: 2`, `hidden_previously_rejected: 0`, `resurfaced_for_review: 0`, no errors.

| en-US term | es-ES wording | frequency |
|---|---|---|
| Sound Design | Diseño de sonido | 3 |
| Metronome | Metrónomo | 2 |
| Key | Tonalidad | 4 |
| MP3 Export | Exportación MP3 | 2 |
| WAV/FLAC Export | Exportación WAV/FLAC | 2 |
| Stems | stems | 3 |
| Mixer | Mezclador | 1 |
| Loop | Bucle | 1 |
| Time Signature | Compás | 1 |
| Plugins | plugins | 1 |

## Other observations

- 7 concepts (`add-_00000001..3`, `ai t_00000001..4`) have IDs containing a space or hyphen-underscore that `check_term` does not resolve by ID; they were checked by name instead. Worth fixing in Black Ice.
- `onboarding:plan_features.mastering_chain` and others unchanged from prior observations.
- Not mapped, per market profile: "Mixer"→"Mezclador", "Loop"→"Bucle" (profile says keep English "loop(s)").

## Affected string IDs

1. Needs a string fix
```
dashboard:nav.sample_library  feat_00000012  term-match
export:export.metadata_cta  feat_00000039  term-match
onboarding:plan_features.arrangement_timeline  feat_00000014  term-match
onboarding:plan_features.one_click_distribution  feat_00000019  term-match
onboarding:plan_features.sample_library_100gb  feat_00000012  term-match
onboarding:plan_features.sample_library_200gb  feat_00000012  term-match
onboarding:plan_features.sample_library_20gb  feat_00000012  term-match
onboarding:plan_features.track_metadata_editor  feat_00000039  term-match
```
2. Needs a product or terminology decision
```
export:export.dialog_title  proj_00000004  song-sense-pista
export:export.distribution_cta  feat_00000019  term-match (verb CTA), availability-unknown
export:export.loudness_too_loud_warning  proj_00000004  song-sense-pista
onboarding:plan_features.one_click_distribution  feat_00000019  availability-unknown
onboarding:plan_features.style_transfer  ai t_00000002  availability-unknown
onboarding:plan_selection.cta_start_trial  plan_00000025  term-match (CTA wording)
onboarding:plans.creator_starter_tagline  proj_00000004  song-sense-pista
```
3. Changed in Black Ice, strings already in sync
```
None.
```
