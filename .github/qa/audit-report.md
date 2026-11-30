# es-ES terminology audit — 2026-11-30

**52 mapped es-ES strings checked across 30 of 35 concepts (check_term on all 35: 35 found, 0 have variants defined); all validated in `validate_translation` (52 texts, 1 call): 0 forbidden, 0 info. Findings: 0 term mismatches, 27 status/term/availability changes, 3 new concepts, 3 removed concepts, 0 English label changes, 0 availability issues. 0 target labels proposed, 10 candidates submitted (0 added, 3 repeats, 7 hidden as previously rejected).**

## New since last audit

**Black Ice changes since the 2026-11-09 baseline** (full affected strings under "Status changes"):

- Every concept except `feat_00000001`, `feat_00000004`, `feat_00000005`, `feat_00000009`, `feat_00000013`, `feat_00000267` is now `approved` (many were `pending`); es-es terms are unchanged.
- Availability is now `available` for `prod_00000002` Studio, `plan_00000004/5/6` Studio Starter/Pro/Max, `feat_00000013` Chord Progression Generator, `feat_00000016` Comment & Marker, `feat_00000017` Version History. All 10 availability-flagged strings from the last report are closed.
- New concepts (es-es approved, availability `not_set`): `feat_00000273` Stem Export "exportación de stems" (1 string: `export:export.stems_option`), `feat_00000274` Freeze Track "congelación de pista", `feat_00000275` Tempo Map "mapa de tempo" (no strings affected for the last two; `mix_tools` namespace not in `main`).
- `feat_00000269` Stem Separation, `feat_00000270` Smart Mix Assistant, `feat_00000271` Lyric Assistant now have approved es-es terms (no strings affected).
- Removed from the ontology: `feat_00000266` Punch-In Recording, `feat_00000268` Scale Assistant, `feat_00000272` AI Composition. Their strings are now ungoverned and were submitted as candidates (see below).

## Resolved since last audit

- Term match `feat_00000266` Punch-In Recording (`onboarding:plan_features.punch_in_recording`): concept no longer exists in Black Ice, so there is nothing to match against. Judgment call.
- Market availability (10 strings across `feat_00000013`, `feat_00000016`, `feat_00000017`, `prod_00000002`, `plan_00000004/5/6`): all concepts now `available`.
  `dashboard:nav.chord_progression`, `onboarding:plan_features.chord_progression_generator`, `onboarding:plan_features.comments_markers`, `onboarding:plan_features.version_history`, `onboarding:plan_selection.audience_tab_studio`, `onboarding:plans.studio_starter_name`, `onboarding:plans.studio_pro_name`, `onboarding:plans.studio_max_name`, `onboarding:plan_features.feature_includes_studio_pro`, `onboarding:plan_features.feature_includes_studio_pro_all`
- Unknown-availability items `feat_00000268` Scale Assistant and `feat_00000272` AI Composition: concepts removed.

## Status changes

- `feat_00000010` Melody Generator — status pending → approved — 3 strings
  - `dashboard:nav.melody_generator` (`locales/*/dashboard.json:15`)
    - en-US: "Melody Generator"
    - es-ES: "Generador de melodías"
  - `onboarding:plan_features.melody_generator` (`locales/*/onboarding.json:168`)
    - en-US: "Melody Generator"
    - es-ES: "Generador de melodías"
  - `sample:sample_strings.field_key_helper` (`locales/*/sample.json:12`)
    - en-US: "Choose the key your project is in — this sets the default scale for the melody generator."
    - es-ES: "Elige la tonalidad de tu proyecto: será la escala predeterminada del generador de melodías."
- `prod_00000002` Studio — status pending → approved, availability planned → available — 1 string
  - `onboarding:plan_selection.audience_tab_studio` (`locales/*/onboarding.json:107`)
    - en-US: "Studio"
    - es-ES: "Studio"
- `feat_00000013` Chord Progression Generator — availability planned → available — 2 strings
  - `dashboard:nav.chord_progression` (`locales/*/dashboard.json:16`) — judgment: short nav label read as this concept
    - en-US: "Chord Progression"
    - es-ES: "Progresiones de acordes"
  - `onboarding:plan_features.chord_progression_generator` (`locales/*/onboarding.json:169`)
    - en-US: "Chord Progression Generator"
    - es-ES: "Generador de progresiones de acordes"
- `plan_00000001` Creator Starter — status pending → approved — 3 strings
  - `onboarding:plan_features.feature_includes_starter` (`locales/*/onboarding.json:184`)
    - en-US: "All Creator Starter features"
    - es-ES: "Todas las funciones de Creator Starter"
  - `onboarding:plan_features.feature_includes_studio_starter` (`locales/*/onboarding.json:186`)
    - en-US: "All Creator Starter features"
    - es-ES: "Todas las funciones de Creator Starter"
  - `onboarding:plans.creator_starter_name` (`locales/*/onboarding.json:130`)
    - en-US: "Creator Starter"
    - es-ES: "Creator Starter"
- `feat_00000271` Lyric Assistant — term null → "asistente de letras", approved, not_set — No strings affected.
- `feat_00000270` Smart Mix Assistant — term null → "asistente de mezcla inteligente", approved, not_set — No strings affected.
- `feat_00000269` Stem Separation — term null → "separación de stems", approved, not_set — No strings affected.
- `plan_00000006` Studio Max — status pending → approved, availability planned → available — 1 string
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`)
    - en-US: "Studio Max"
    - es-ES: "Studio Max"
- `plan_00000005` Studio Pro — status pending → approved, availability planned → available — 2 strings
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`)
    - en-US: "Everything in Studio Pro, plus:"
    - es-ES: "Todo lo incluido en Studio Pro y además:"
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`)
    - en-US: "Studio Pro"
    - es-ES: "Studio Pro"
- `plan_00000004` Studio Starter — status pending → approved, availability planned → available — 2 strings
  - `onboarding:plan_features.feature_includes_studio_pro` (`locales/*/onboarding.json:187`)
    - en-US: "Everything in Studio Starter, plus:"
    - es-ES: "Todo lo incluido en Studio Starter y además:"
  - `onboarding:plans.studio_starter_name` (`locales/*/onboarding.json:136`)
    - en-US: "Studio Starter"
    - es-ES: "Studio Starter"
- `plan_00000003` Creator Max — status pending → approved — 2 strings
  - `onboarding:plan_features.feature_includes_creator_max` (`locales/*/onboarding.json:189`)
    - en-US: "All Creator Max features"
    - es-ES: "Todas las funciones de Creator Max"
  - `onboarding:plans.creator_max_name` (`locales/*/onboarding.json:134`)
    - en-US: "Creator Max"
    - es-ES: "Creator Max"
- `plan_00000002` Creator Pro — status pending → approved — 2 strings
  - `onboarding:plan_features.feature_includes_creator_pro` (`locales/*/onboarding.json:188`)
    - en-US: "All Creator Pro features"
    - es-ES: "Todas las funciones de Creator Pro"
  - `onboarding:plans.creator_pro_name` (`locales/*/onboarding.json:132`)
    - en-US: "Creator Pro"
    - es-ES: "Creator Pro"
- `prod_00000001` Creator — status pending → approved — 1 string
  - `onboarding:plan_selection.audience_tab_creator` (`locales/*/onboarding.json:105`)
    - en-US: "Creator"
    - es-ES: "Creator"
- `feat_00000021` Track Metadata Editor — status pending → approved — 2 strings
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"
- `feat_00000020` One-Click Distribution — status pending → approved — 2 strings
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
- `feat_00000019` Loudness Analyzer — status pending → approved — 2 strings
  - `export:export.loudness_check_title` (`locales/*/export.json:17`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
- `feat_00000018` Jam Session — status pending → approved — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`)
    - en-US: "Real-Time Jam Sessions"
    - es-ES: "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`)
    - en-US: "Unlimited Jam Sessions"
    - es-ES: "Jam sessions ilimitadas"
- `feat_00000017` Version History — status pending → approved, availability planned → available — 1 string
  - `onboarding:plan_features.version_history` (`locales/*/onboarding.json:179`)
    - en-US: "Version History"
    - es-ES: "Historial de versiones"
- `feat_00000016` Comment & Marker — availability not_available → available — 1 string
  - `onboarding:plan_features.comments_markers` (`locales/*/onboarding.json:180`)
    - en-US: "Comments & Markers"
    - es-ES: "Comentarios y marcadores"
- `feat_00000015` Shared Project — status pending → approved — 1 string
  - `onboarding:plan_features.shared_projects` (`locales/*/onboarding.json:176`)
    - en-US: "Shared Projects"
    - es-ES: "Proyectos compartidos"
- `feat_00000014` WAV/FLAC Export — status pending → approved — 2 strings
  - `export:export.format_wav_flac_hint` (`locales/*/export.json:14`)
    - en-US: "WAV/FLAC Export keeps full quality — best for mastering and distribution."
    - es-ES: "La exportación WAV/FLAC conserva toda la calidad: ideal para masterizar y distribuir."
  - `onboarding:plan_features.export_wav_flac` (`locales/*/onboarding.json:173`)
    - en-US: "Export WAV/FLAC"
    - es-ES: "Exportación WAV/FLAC"
- `feat_00000012` Style Transfer — status pending → approved — 1 string
  - `onboarding:plan_features.style_transfer` (`locales/*/onboarding.json:171`)
    - en-US: "Style Transfer"
    - es-ES: "Transferencia de estilo"
- `feat_00000011` Mastering Chain — status pending → approved — 2 strings
  - `export:export.mastering_chain_toggle` (`locales/*/export.json:16`)
    - en-US: "Apply Mastering Chain"
    - es-ES: "Aplicar cadena de masterización"
  - `onboarding:plan_features.mastering_chain` (`locales/*/onboarding.json:166`)
    - en-US: "Mastering Chain"
    - es-ES: "Cadena de masterización"
- `feat_00000008` Sample Library — status pending → approved — 4 strings
  - `dashboard:nav.sample_library` (`locales/*/dashboard.json:13`)
    - en-US: "Sample Library"
    - es-ES: "Biblioteca de samples"
  - `onboarding:plan_features.sample_library_100gb` (`locales/*/onboarding.json:162`)
    - en-US: "Sample Library (100 GB)"
    - es-ES: "Biblioteca de samples (100 GB)"
  - `onboarding:plan_features.sample_library_200gb` (`locales/*/onboarding.json:163`)
    - en-US: "Sample Library (200 GB)"
    - es-ES: "Biblioteca de samples (200 GB)"
  - `onboarding:plan_features.sample_library_20gb` (`locales/*/onboarding.json:161`)
    - en-US: "Sample Library (20 GB)"
    - es-ES: "Biblioteca de samples (20 GB)"
- `feat_00000006` Piano Roll — status pending → approved — 1 string
  - `onboarding:plan_features.piano_roll` (`locales/*/onboarding.json:150`)
    - en-US: "Piano Roll"
    - es-ES: "Piano roll"
- `feat_00000003` Virtual Instrument — status pending → approved — 2 strings
  - `onboarding:plan_features.virtual_instruments_10` (`locales/*/onboarding.json:158`)
    - en-US: "10 Virtual Instruments"
    - es-ES: "10 instrumentos virtuales"
  - `onboarding:plan_features.virtual_instruments_40` (`locales/*/onboarding.json:159`)
    - en-US: "40 Virtual Instruments"
    - es-ES: "40 instrumentos virtuales"
- `feat_00000002` Pattern Sequencer — status pending → approved — 1 string
  - `onboarding:plan_features.pattern_sequencer` (`locales/*/onboarding.json:151`)
    - en-US: "Pattern Sequencer"
    - es-ES: "Secuenciador de patrones"

## New concepts

- `feat_00000273` Stem Export — new concept, approved, availability `not_set` — 1 string
  - `export:export.stems_option` (`locales/*/export.json:20`) — judgment: verb form of "exportación de stems"; not an offer string
    - en-US: "Export stems"
    - es-ES: "Exportar stems"
- `feat_00000274` Freeze Track — new concept, approved, availability `not_set` — No strings affected.
- `feat_00000275` Tempo Map — new concept, approved, availability `not_set` — No strings affected.

## Removed concepts (strings now ungoverned)

- `feat_00000266` Punch-In Recording — 1 string
  - `onboarding:plan_features.punch_in_recording` (`locales/*/onboarding.json:157`)
    - en-US: "Punch-In Recording"
    - es-ES: "Grabación con punch-in"
- `feat_00000268` Scale Assistant — 1 string
  - `onboarding:plan_features.scale_assistant` (`locales/*/onboarding.json:183`)
    - en-US: "Scale Assistant"
    - es-ES: "Asistente de escalas"
- `feat_00000272` AI Composition — 3 strings
  - `dashboard:nav.ai_composition` (`locales/*/dashboard.json:17`)
    - en-US: "AI Composition"
    - es-ES: "Composición con IA"
  - `dashboard:studio.ai_composition_label` (`locales/*/dashboard.json:130`)
    - en-US: "AI Composition"
    - es-ES: "Composición con IA"
  - `sample:sample_strings.track_type_midi_description` (`locales/*/sample.json:14`)
    - en-US: "Add a MIDI track when you want to program notes with the AI composition tools instead of recording live audio."
    - es-ES: "Añade una pista MIDI para programar notas con las herramientas de Composición con IA en vez de grabar audio en directo."

## Term match, forbidden variants, English label changes, market availability

None. 0 mismatches against approved terms, 0 `forbidden`, 0 `info`, no concept has variants defined, no en-US label differs from the baseline, and no string presents a `planned` / `not_available` concept. Unknown availability (`not_set`), listed once and not used as an offer in any string: `feat_00000269`, `feat_00000270`, `feat_00000271`, `feat_00000273` (helper string only), `feat_00000274`, `feat_00000275`.

## Target labels proposed

None. No concept has a null es-es term.

## New-concept candidates

Response: `added: 0`, `counted_as_repeats: 3`, `hidden_previously_rejected: 7`, `resurfaced_for_review: 0`, no errors. The 7 hidden were the terms submitted in earlier runs and since rejected; the 3 repeats are probably the three removed concepts' terms (not confirmed: the response is not per term).

- AI Composition — "Composición con IA", 3
- Punch-In Recording — "Grabación con punch-in", 1
- Scale Assistant — "Asistente de escalas", 1
- Sound Design — "Diseño de sonido", 3
- Metronome — "Metrónomo", 2
- Key — "Tonalidad", 4
- Drum Pattern Generator — "Generador de patrones de batería", 1
- Audio Comping — "Comping de audio", 1
- Chord Explorer — "Explorador de acordes", 1
- Interactive Lessons — "Lecciones interactivas", 1

## Other observations (carried over)

- `onboarding:plan_features.mastering_chain` (`onboarding.json:166`): market profile says "UI: master"; ontology term is "cadena de masterización".
- `onboarding.json:196` en-US note says Style Transfer "Do not translate"; ontology es-es term is translated.
- `onboarding:plan_features.unlimited_instruments` ("Unlimited Instruments" → "Instrumentos ilimitados") reads as the Virtual Instrument concept but is not matched (judgment call).

## Affected string IDs

1. Needs a string fix
```
None.
```
2. Needs a product or terminology decision
```
dashboard:nav.ai_composition  feat_00000272  concept-removed
dashboard:studio.ai_composition_label  feat_00000272  concept-removed
onboarding:plan_features.punch_in_recording  feat_00000266  concept-removed
onboarding:plan_features.scale_assistant  feat_00000268  concept-removed
sample:sample_strings.track_type_midi_description  feat_00000272  concept-removed
```
3. Changed in Black Ice, strings already in sync
```
dashboard:nav.chord_progression  feat_00000013 status-change
dashboard:nav.melody_generator  feat_00000010 status-change
dashboard:nav.sample_library  feat_00000008 status-change
export:export.distribution_cta  feat_00000020 status-change
export:export.format_wav_flac_hint  feat_00000014 status-change
export:export.loudness_check_title  feat_00000019 status-change
export:export.mastering_chain_toggle  feat_00000011 status-change
export:export.metadata_cta  feat_00000021 status-change
export:export.stems_option  feat_00000273 new-concept
onboarding:plan_features.chord_progression_generator  feat_00000013 status-change
onboarding:plan_features.comments_markers  feat_00000016 status-change
onboarding:plan_features.export_wav_flac  feat_00000014 status-change
onboarding:plan_features.feature_includes_creator_max  plan_00000003 status-change
onboarding:plan_features.feature_includes_creator_pro  plan_00000002 status-change
onboarding:plan_features.feature_includes_starter  plan_00000001 status-change
onboarding:plan_features.feature_includes_studio_pro  plan_00000004 status-change
onboarding:plan_features.feature_includes_studio_pro_all  plan_00000005 status-change
onboarding:plan_features.feature_includes_studio_starter  plan_00000001 status-change
onboarding:plan_features.loudness_analyzer  feat_00000019 status-change
onboarding:plan_features.mastering_chain  feat_00000011 status-change
onboarding:plan_features.melody_generator  feat_00000010 status-change
onboarding:plan_features.one_click_distribution  feat_00000020 status-change
onboarding:plan_features.pattern_sequencer  feat_00000002 status-change
onboarding:plan_features.piano_roll  feat_00000006 status-change
onboarding:plan_features.real_time_jam_sessions  feat_00000018 status-change
onboarding:plan_features.sample_library_100gb  feat_00000008 status-change
onboarding:plan_features.sample_library_200gb  feat_00000008 status-change
onboarding:plan_features.sample_library_20gb  feat_00000008 status-change
onboarding:plan_features.shared_projects  feat_00000015 status-change
onboarding:plan_features.style_transfer  feat_00000012 status-change
onboarding:plan_features.track_metadata_editor  feat_00000021 status-change
onboarding:plan_features.unlimited_jam_sessions  feat_00000018 status-change
onboarding:plan_features.version_history  feat_00000017 status-change
onboarding:plan_features.virtual_instruments_10  feat_00000003 status-change
onboarding:plan_features.virtual_instruments_40  feat_00000003 status-change
onboarding:plan_selection.audience_tab_creator  prod_00000001 status-change
onboarding:plan_selection.audience_tab_studio  prod_00000002 status-change
onboarding:plans.creator_max_name  plan_00000003 status-change
onboarding:plans.creator_pro_name  plan_00000002 status-change
onboarding:plans.creator_starter_name  plan_00000001 status-change
onboarding:plans.studio_max_name  plan_00000006 status-change
onboarding:plans.studio_pro_name  plan_00000005 status-change
onboarding:plans.studio_starter_name  plan_00000004 status-change
sample:sample_strings.field_key_helper  feat_00000010 status-change
```
