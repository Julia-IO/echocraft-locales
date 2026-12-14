# es-ES terminology audit — 2026-12-14

**92 mapped es-ES strings checked across 41 of 55 concepts (check_term on all 55: all found with an es-es term, 0 have allowed/forbidden variants defined); all validated in `validate_translation` (1 call, 83 unique texts): 0 forbidden, 0 info. Findings: 7 term-match findings (17 strings: 10 mismatches against approved terms, 3 song-sense "pista", 4 noun-form "exportación"), 0 forbidden/info, 3 English label changes (plural-only, strings in sync), 26 concepts with status/term/availability changes, 6 availability findings (11 strings). 0 target labels proposed, 4 candidates submitted (4 added, 0 repeats).**

> **Heads-up — Black Ice concept IDs were re-keyed since the last audit.** Every concept ID in the baseline (e.g. `feat_00000013` = "Chord Progression Generator") now points to a different concept (`feat_00000013` = "Shared Projects"), and the ontology grew from 35 to 55 concepts. Matching by `conceptId` as the prompt prescribes would have produced nonsense renames, so this run matched baseline concepts to current ones **by English label (case-insensitive, plural-tolerant)**. That is a judgment call: please confirm the re-key was intentional. The new baseline uses the current IDs. Five baseline concepts have no counterpart in the ontology any more: MP3 Export, WAV/FLAC Export, Stem Separation, Smart Mix Assistant, Lyric Assistant.

## New since last audit

Everything below is new against the previous report (the ontology was re-keyed and many terms were approved), except where a section says "Unchanged". Full detail with strings is in the sections that follow; new findings:

### Term mismatches against approved terms

- `feat_00000012` Sample Library: approved es-es term "librería de samples" (was pending "biblioteca de samples") — 4 strings
  - `dashboard:nav.sample_library` (`locales/*/dashboard.json:13`)
    - en-US: "Sample Library"
    - es-ES: "Biblioteca de samples" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_20gb` (`locales/*/onboarding.json:161`)
    - en-US: "Sample Library (20 GB)"
    - es-ES: "Biblioteca de samples (20 GB)" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_100gb` (`locales/*/onboarding.json:162`)
    - en-US: "Sample Library (100 GB)"
    - es-ES: "Biblioteca de samples (100 GB)" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_200gb` (`locales/*/onboarding.json:163`)
    - en-US: "Sample Library (200 GB)"
    - es-ES: "Biblioteca de samples (200 GB)" (expected term: "librería de samples")
- `feat_00000019` One-Click Distribution: approved "distribución en un clic" (was pending "distribución con un clic") — 2 strings
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic" (expected term: "distribución en un clic")
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic" (expected term: "distribución en un clic"; verb-form CTA)
- `feat_00000039` Track Metadata Editor: approved "editor de metadatos del tema" (was pending "…de pista") — 2 strings
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista" (expected term: "editor de metadatos del tema")
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista" (expected term: "editor de metadatos del tema")
- `feat_00000014` Arrangement Timeline: approved "línea de tiempo del arreglo" (was "…de arreglos") — 1 string
  - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`)
    - en-US: "Arrangement Timeline"
    - es-ES: "Línea de tiempo de arreglos" (expected term: "línea de tiempo del arreglo")
- `plan_00000025` Free Trial: approved "prueba gratuita" (ontology notes reject "prueba gratis") — 1 string
  - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`)
    - en-US: "Start Free Trial"
    - es-ES: "Probar gratis" (expected term: "prueba gratuita"; judgment call — verb CTA, the other trial string uses the term correctly)
- `proj_00000004` Track (song sense): ontology term "pista" is for the editor lane only; market profile says finished song → "tema". Judgment call — 3 strings use "pista" for a finished song — 3 strings
  - `export:export.dialog_title` (`locales/*/export.json:12`)
    - en-US: "Export your track"
    - es-ES: "Exporta tu pista" ("Exporta tu pista" — refers to the finished song; expected: "tema")
  - `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`)
    - en-US: "Your track is louder than most streaming platforms allow. It may be turned down on playback."
    - es-ES: "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming. Es posible que le bajen el volumen al reproducirla." ("Tu pista suena…" — refers to the finished song; expected: "tema")
  - `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`)
    - en-US: "Make your first tracks"
    - es-ES: "Crea tus primeras pistas" ("primeras pistas" — "first tracks" = songs (concept definition: "aimed at making first tracks"); expected: "tema")
- `feat_00000041` Export: es-ES uses the noun "exportación" where the approved term is "Exportar" (the old MP3 Export / WAV/FLAC Export concepts, which matched "exportación MP3/WAV/FLAC", no longer exist). Likely acceptable inflection — needs a terminology decision — 4 strings
  - `onboarding:plan_features.export_mp3` (`locales/*/onboarding.json:172`)
    - en-US: "Export MP3"
    - es-ES: "Exportación MP3" (matched "exportación"; approved term: "Exportar")
  - `onboarding:plan_features.export_wav_flac` (`locales/*/onboarding.json:173`)
    - en-US: "Export WAV/FLAC"
    - es-ES: "Exportación WAV/FLAC" (matched "exportación"; approved term: "Exportar")
  - `export:export.format_wav_flac_hint` (`locales/*/export.json:14`)
    - en-US: "WAV/FLAC Export keeps full quality — best for mastering and distribution."
    - es-ES: "La exportación WAV/FLAC conserva toda la calidad: ideal para masterizar y distribuir." (matched "exportación"; approved term: "Exportar")
  - `export:export.format_mp3_hint` (`locales/*/export.json:15`)
    - en-US: "MP3 Export creates a smaller file that's easy to share and preview."
    - es-ES: "La exportación MP3 crea un archivo más ligero, fácil de compartir y de escuchar al momento." (matched "exportación"; approved term: "Exportar")

### Availability

- `feat_00000009` Jam Session (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`)
    - en-US: "Real-Time Jam Sessions"
    - es-ES: "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`)
    - en-US: "Unlimited Jam Sessions"
    - es-ES: "Jam sessions ilimitadas"
- `feat_00000017` Loudness Analyzer (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
  - `export:export.loudness_check_title` (`locales/*/export.json:17`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
- `feat_00000019` One-Click Distribution (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
- `feat_00000039` Track Metadata Editor (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
- `plan_00000001` Studio Pro (`not_available`; was `planned`) — 2 strings
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`)
    - en-US: "Studio Pro"
    - es-ES: "Studio Pro"
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`)
    - en-US: "Everything in Studio Pro, plus:"
    - es-ES: "Todo lo incluido en Studio Pro y además:"
- `plan_00000006` Studio Max (`not_available`; was `planned`) — 1 string
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`)
    - en-US: "Studio Max"
    - es-ES: "Studio Max"

Judgment calls: `export:export.loudness_check_title` and `export:export.distribution_cta` / `export:export.metadata_cta` are in-app dialog strings rather than plan copy, but surface a feature that is `not_available` in es-ES (the market profile says never to promote Distribution unless available).

### Status changes, label changes and removed concepts

See "Status changes" and "English label changes" below (full string lists).

### Candidates

4 new candidates were added (see below).

## Resolved since last audit

- `feat_00000266` Punch-In Recording term mismatch: the approved term is now "Grabación con punch-in", which matches `onboarding:plan_features.punch_in_recording` (Black Ice changed; string unchanged).
- Chord Progression Generator availability `planned` → `available`: strings `onboarding:plan_features.chord_progression_generator` and `dashboard:nav.chord_progression` are no longer flagged.
- Comments & Markers availability `not_available` → `available`: `onboarding:plan_features.comments_markers` no longer flagged.
- Version History availability `planned` → `available`: `onboarding:plan_features.version_history` no longer flagged.
- Studio (plan family) and Studio Starter availability `planned` → `available`: `onboarding:plan_selection.audience_tab_studio`, `onboarding:plans.studio_starter_name` and `onboarding:plan_features.feature_includes_studio_pro` no longer flagged. (Studio Pro and Studio Max are still flagged, now as `not_available` — see Market availability.)
- Scale Assistant and AI Composition were unknown availability (`not_set`); now `available` — `onboarding:plan_features.scale_assistant`, `dashboard:nav.ai_composition`, `dashboard:studio.ai_composition_label`, `sample:sample_strings.track_type_midi_description` no longer open items.
- Candidates Drum Pattern Generator, Audio Comping, Chord Explorer, Interactive Lessons: now real concepts in Black Ice, so no longer candidates (their strings are checked above).
- Concepts without an es-es term (Stem Separation, Smart Mix Assistant, Lyric Assistant): no longer in the ontology; nothing left to propose.
- Carried-over observation about `onboarding:plan_features.mastering_chain` vs market profile "UI: master": judged not to apply — the ontology term is now approved as "cadena de masterización" (judgment call; a reviewer may disagree).

## Status changes

Matched to baseline by English label (see heads-up). `approved` = was `pending` unless stated.

- `plan_00000005` Studio Starter (was `plan_00000004`): status `pending` → `approved`; availability `planned` → `available` — 2 strings
  - `onboarding:plans.studio_starter_name` (`locales/*/onboarding.json:136`)
    - en-US: "Studio Starter"
    - es-ES: "Studio Starter"
  - `onboarding:plan_features.feature_includes_studio_pro` (`locales/*/onboarding.json:187`)
    - en-US: "Everything in Studio Starter, plus:"
    - es-ES: "Todo lo incluido en Studio Starter y además:"
- `plan_00000001` Studio Pro (was `plan_00000005`): status `pending` → `approved`; availability `planned` → `not_available` — 2 strings
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`)
    - en-US: "Studio Pro"
    - es-ES: "Studio Pro"
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`)
    - en-US: "Everything in Studio Pro, plus:"
    - es-ES: "Todo lo incluido en Studio Pro y además:"
- `plan_00000006` Studio Max (was `plan_00000006`): status `pending` → `approved`; availability `planned` → `not_available` — 1 string
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`)
    - en-US: "Studio Max"
    - es-ES: "Studio Max"
- `plan_00000002` Creator Starter (was `plan_00000001`): status `pending` → `approved` — 3 strings
  - `onboarding:plans.creator_starter_name` (`locales/*/onboarding.json:130`)
    - en-US: "Creator Starter"
    - es-ES: "Creator Starter"
  - `onboarding:plan_features.feature_includes_starter` (`locales/*/onboarding.json:184`)
    - en-US: "All Creator Starter features"
    - es-ES: "Todas las funciones de Creator Starter"
  - `onboarding:plan_features.feature_includes_studio_starter` (`locales/*/onboarding.json:186`)
    - en-US: "All Creator Starter features"
    - es-ES: "Todas las funciones de Creator Starter"
- `plan_00000003` Creator Pro (was `plan_00000002`): status `pending` → `approved` — 2 strings
  - `onboarding:plans.creator_pro_name` (`locales/*/onboarding.json:132`)
    - en-US: "Creator Pro"
    - es-ES: "Creator Pro"
  - `onboarding:plan_features.feature_includes_creator_pro` (`locales/*/onboarding.json:188`)
    - en-US: "All Creator Pro features"
    - es-ES: "Todas las funciones de Creator Pro"
- `plan_00000004` Creator Max (was `plan_00000003`): status `pending` → `approved` — 2 strings
  - `onboarding:plans.creator_max_name` (`locales/*/onboarding.json:134`)
    - en-US: "Creator Max"
    - es-ES: "Creator Max"
  - `onboarding:plan_features.feature_includes_creator_max` (`locales/*/onboarding.json:189`)
    - en-US: "All Creator Max features"
    - es-ES: "Todas las funciones de Creator Max"
- `plan_00000026` Studio (was `prod_00000002`): status `pending` → `approved`; availability `planned` → `available` — 1 string
  - `onboarding:plan_selection.audience_tab_studio` (`locales/*/onboarding.json:107`)
    - en-US: "Studio"
    - es-ES: "Studio"
- `plan_00000014` Creator (was `prod_00000001`): status `pending` → `approved` — 1 string
  - `onboarding:plan_selection.audience_tab_creator` (`locales/*/onboarding.json:105`)
    - en-US: "Creator"
    - es-ES: "Creator"
- `feat_00000049` Virtual Instruments (was `feat_00000003`): es-es term "instrumento virtual" → "Instrumentos virtuales"; status `pending` → `approved` — 3 strings
  - `onboarding:plan_features.virtual_instruments_10` (`locales/*/onboarding.json:158`)
    - en-US: "10 Virtual Instruments"
    - es-ES: "10 instrumentos virtuales"
  - `onboarding:plan_features.virtual_instruments_40` (`locales/*/onboarding.json:159`)
    - en-US: "40 Virtual Instruments"
    - es-ES: "40 instrumentos virtuales"
  - `onboarding:plan_features.unlimited_instruments` (`locales/*/onboarding.json:160`)
    - en-US: "Unlimited Instruments"
    - es-ES: "Instrumentos ilimitados"
- `feat_00000048` Scale Assistant (was `feat_00000268`): status `pending` → `approved`; availability `not_set` → `available` — 1 string
  - `onboarding:plan_features.scale_assistant` (`locales/*/onboarding.json:183`)
    - en-US: "Scale Assistant"
    - es-ES: "Asistente de escalas"
- `feat_00000044` Comments & Markers (was `feat_00000016`): es-es term "comentario y marcador" → "Comentarios y marcadores"; availability `not_available` → `available` — 1 string
  - `onboarding:plan_features.comments_markers` (`locales/*/onboarding.json:180`)
    - en-US: "Comments & Markers"
    - es-ES: "Comentarios y marcadores"
- `feat_00000039` Track Metadata Editor (was `feat_00000021`): es-es term "editor de metadatos de pista" → "Editor de metadatos del tema"; status `pending` → `approved`; availability `available` → `not_available` — 2 strings
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
- `doma_00000002` AI Composition (was `feat_00000272`): status `pending` → `approved`; availability `not_set` → `available` — 3 strings
  - `dashboard:nav.ai_composition` (`locales/*/dashboard.json:17`)
    - en-US: "AI Composition"
    - es-ES: "Composición con IA"
  - `dashboard:studio.ai_composition_label` (`locales/*/dashboard.json:130`)
    - en-US: "AI Composition"
    - es-ES: "Composición con IA"
  - `sample:sample_strings.track_type_midi_description` (`locales/*/sample.json:14`)
    - en-US: "Add a MIDI track when you want to program notes with the AI composition tools instead of recording live audio."
    - es-ES: "Añade una pista MIDI para programar notas con las herramientas de Composición con IA en vez de grabar audio en directo."
- `ai t_00000003` Chord Progression Generator (was `feat_00000013`): availability `planned` → `available` — 3 strings
  - `dashboard:nav.chord_progression` (`locales/*/dashboard.json:16`)
    - en-US: "Chord Progression"
    - es-ES: "Progresiones de acordes"
  - `onboarding:plan_features.chord_progression_generator` (`locales/*/onboarding.json:169`)
    - en-US: "Chord Progression Generator"
    - es-ES: "Generador de progresiones de acordes"
  - `dashboard:studio.ai_composition_hint` (`locales/*/dashboard.json:131`)
    - en-US: "Generate melodies, chord progressions, and drum patterns powered by ECHOCRAFT AI."
    - es-ES: "Genera melodías, progresiones de acordes y patrones de batería con la IA de ECHOCRAFT. Tú eliges qué se queda."
- `ai t_00000002` Style Transfer (was `feat_00000012`): status `pending` → `approved` — 1 string
  - `onboarding:plan_features.style_transfer` (`locales/*/onboarding.json:171`)
    - en-US: "Style Transfer"
    - es-ES: "Transferencia de estilo"
- `feat_00000019` One-Click Distribution (was `feat_00000020`): es-es term "distribución con un clic" → "Distribución en un clic"; status `pending` → `approved`; availability `available` → `not_available` — 2 strings
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
- `feat_00000018` Version History (was `feat_00000017`): status `pending` → `approved`; availability `planned` → `available` — 1 string
  - `onboarding:plan_features.version_history` (`locales/*/onboarding.json:179`)
    - en-US: "Version History"
    - es-ES: "Historial de versiones"
- `feat_00000017` Loudness Analyzer (was `feat_00000019`): status `pending` → `approved`; availability `available` → `not_available` — 2 strings
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
  - `export:export.loudness_check_title` (`locales/*/export.json:17`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
- `feat_00000016` Pattern Sequencer (was `feat_00000002`): status `pending` → `approved` — 1 string
  - `onboarding:plan_features.pattern_sequencer` (`locales/*/onboarding.json:151`)
    - en-US: "Pattern Sequencer"
    - es-ES: "Secuenciador de patrones"
- `feat_00000015` Mastering Chain (was `feat_00000011`): status `pending` → `approved` — 2 strings
  - `onboarding:plan_features.mastering_chain` (`locales/*/onboarding.json:166`)
    - en-US: "Mastering Chain"
    - es-ES: "Cadena de masterización"
  - `export:export.mastering_chain_toggle` (`locales/*/export.json:16`)
    - en-US: "Apply Mastering Chain"
    - es-ES: "Aplicar cadena de masterización"
- `feat_00000014` Arrangement Timeline (was `feat_00000267`): es-es term "línea de tiempo de arreglos" → "Línea de tiempo del arreglo" — 1 string
  - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`)
    - en-US: "Arrangement Timeline"
    - es-ES: "Línea de tiempo de arreglos"
- `feat_00000013` Shared Projects (was `feat_00000015`): es-es term "proyecto compartido" → "Proyectos compartidos"; status `pending` → `approved` — 1 string
  - `onboarding:plan_features.shared_projects` (`locales/*/onboarding.json:176`)
    - en-US: "Shared Projects"
    - es-ES: "Proyectos compartidos"
- `feat_00000012` Sample Library (was `feat_00000008`): es-es term "biblioteca de samples" → "Librería de samples"; status `pending` → `approved` — 4 strings
  - `dashboard:nav.sample_library` (`locales/*/dashboard.json:13`)
    - en-US: "Sample Library"
    - es-ES: "Biblioteca de samples"
  - `onboarding:plan_features.sample_library_20gb` (`locales/*/onboarding.json:161`)
    - en-US: "Sample Library (20 GB)"
    - es-ES: "Biblioteca de samples (20 GB)"
  - `onboarding:plan_features.sample_library_100gb` (`locales/*/onboarding.json:162`)
    - en-US: "Sample Library (100 GB)"
    - es-ES: "Biblioteca de samples (100 GB)"
  - `onboarding:plan_features.sample_library_200gb` (`locales/*/onboarding.json:163`)
    - en-US: "Sample Library (200 GB)"
    - es-ES: "Biblioteca de samples (200 GB)"
- `feat_00000010` Piano Roll (was `feat_00000006`): status `pending` → `approved` — 1 string
  - `onboarding:plan_features.piano_roll` (`locales/*/onboarding.json:150`)
    - en-US: "Piano Roll"
    - es-ES: "Piano roll"
- `feat_00000009` Jam Session (was `feat_00000018`): status `pending` → `approved`; availability `available` → `not_available` — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`)
    - en-US: "Real-Time Jam Sessions"
    - es-ES: "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`)
    - en-US: "Unlimited Jam Sessions"
    - es-ES: "Jam sessions ilimitadas"
- `ai t_00000001` Melody Generator (was `feat_00000010`): status `pending` → `approved` — 4 strings
  - `dashboard:nav.melody_generator` (`locales/*/dashboard.json:15`)
    - en-US: "Melody Generator"
    - es-ES: "Generador de melodías"
  - `onboarding:plan_features.melody_generator` (`locales/*/onboarding.json:168`)
    - en-US: "Melody Generator"
    - es-ES: "Generador de melodías"
  - `sample:sample_strings.field_key_helper` (`locales/*/sample.json:12`)
    - en-US: "Choose the key your project is in — this sets the default scale for the melody generator."
    - es-ES: "Elige la tonalidad de tu proyecto: será la escala predeterminada del generador de melodías."
  - `dashboard:studio.ai_composition_hint` (`locales/*/dashboard.json:131`)
    - en-US: "Generate melodies, chord progressions, and drum patterns powered by ECHOCRAFT AI."
    - es-ES: "Genera melodías, progresiones de acordes y patrones de batería con la IA de ECHOCRAFT. Tú eliges qué se queda."

Removed from the ontology since the baseline: `feat_00000005` MP3 Export, `feat_00000014` WAV/FLAC Export, `feat_00000269` Stem Separation, `feat_00000270` Smart Mix Assistant, `feat_00000271` Lyric Assistant. Strings formerly governed by MP3 Export / WAV/FLAC Export now map to Export (see Term match).

New concepts (not in baseline by label) — 25: `add-_00000002` Extra Sample Storage, `ai t_00000005` Chord Detection, `plan_00000025` Free Trial, `feat_00000047` Chord Explorer, `add-_00000003` Additional User Seats, `feat_00000046` Interactive Lessons, `feat_00000045` Instrument Presets, `proj_00000004` Track, `doma_00000008` Learning, `add-_00000001` Sound Pack, `ai t_00000004` Drum Pattern Generator, `doma_00000007` Instruments, `proj_00000003` Pattern, `proj_00000002` Take, `feat_00000043` EQ & Compression, `feat_00000042` Virtual Synths, `doma_00000006` Recording, `feat_00000041` Export, `doma_00000005` Distribution, `doma_00000004` Creation, `doma_00000003` Collaboration, `feat_00000021` Audio Comping, `feat_00000020` Drum Machines, `doma_00000001` Mixing & Mastering, `proj_00000001` Project.

New concepts used in strings (term already matches unless listed under Term match / Market availability):

- `add-_00000002` Extra Sample Storage → "almacenamiento adicional de samples"
  - No strings affected.
- `ai t_00000005` Chord Detection → "detección de acordes"
  - No strings affected.
- `plan_00000025` Free Trial → "Prueba gratuita" — 2 strings
  - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`)
    - en-US: "Start Free Trial"
    - es-ES: "Probar gratis"
  - `onboarding:plan_selection.billing_free_trial_note` (`locales/*/onboarding.json:118`)
    - en-US: "Start your free trial — no credit card required."
    - es-ES: "Empieza tu prueba gratuita: no necesitas tarjeta."
- `feat_00000047` Chord Explorer → "Explorador de acordes" — 1 string
  - `onboarding:plan_features.chord_explorer` (`locales/*/onboarding.json:182`)
    - en-US: "Chord Explorer"
    - es-ES: "Explorador de acordes"
- `add-_00000003` Additional User Seats → "Usuarios adicionales"
  - No strings affected.
- `feat_00000046` Interactive Lessons → "Lecciones interactivas" — 1 string
  - `onboarding:plan_features.interactive_lessons` (`locales/*/onboarding.json:181`)
    - en-US: "Interactive Lessons"
    - es-ES: "Lecciones interactivas"
- `feat_00000045` Instrument Presets → "Presets de instrumentos"
  - No strings affected.
- `proj_00000004` Track → "Pista" — 9 strings
  - `dashboard:projects.project_card_tracks_singular` (`locales/*/dashboard.json:57`)
    - en-US: "{count} track"
    - es-ES: "{count} pista"
  - `dashboard:projects.project_card_tracks_plural` (`locales/*/dashboard.json:58`)
    - en-US: "{count} tracks"
    - es-ES: "{count} pistas"
  - `dashboard:studio.track_add_button` (`locales/*/dashboard.json:122`)
    - en-US: "Add track"
    - es-ES: "Añadir pista"
  - `dashboard:studio.track_type_midi` (`locales/*/dashboard.json:123`)
    - en-US: "MIDI track"
    - es-ES: "Pista MIDI"
  - `dashboard:studio.track_type_audio` (`locales/*/dashboard.json:124`)
    - en-US: "Audio track"
    - es-ES: "Pista de audio"
  - `sample:sample_strings.track_type_midi_description` (`locales/*/sample.json:14`)
    - en-US: "Add a MIDI track when you want to program notes with the AI composition tools instead of recording live audio."
    - es-ES: "Añade una pista MIDI para programar notas con las herramientas de Composición con IA en vez de grabar audio en directo."
  - `export:export.dialog_title` (`locales/*/export.json:12`)
    - en-US: "Export your track"
    - es-ES: "Exporta tu pista"
  - `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`)
    - en-US: "Your track is louder than most streaming platforms allow. It may be turned down on playback."
    - es-ES: "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming. Es posible que le bajen el volumen al reproducirla."
  - `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`)
    - en-US: "Make your first tracks"
    - es-ES: "Crea tus primeras pistas"
- `doma_00000008` Learning → "Aprendizaje"
  - No strings affected.
- `add-_00000001` Sound Pack → "Pack de sonidos"
  - No strings affected.
- `ai t_00000004` Drum Pattern Generator → "Generador de patrones de batería" — 2 strings
  - `onboarding:plan_features.drum_pattern_generator` (`locales/*/onboarding.json:170`)
    - en-US: "Drum Pattern Generator"
    - es-ES: "Generador de patrones de batería"
  - `dashboard:studio.ai_composition_hint` (`locales/*/dashboard.json:131`)
    - en-US: "Generate melodies, chord progressions, and drum patterns powered by ECHOCRAFT AI."
    - es-ES: "Genera melodías, progresiones de acordes y patrones de batería con la IA de ECHOCRAFT. Tú eliges qué se queda."
- `doma_00000007` Instruments → "Instrumentos" — 1 string
  - `dashboard:nav.instruments` (`locales/*/dashboard.json:12`)
    - en-US: "Instruments"
    - es-ES: "Instrumentos"
- `proj_00000003` Pattern → "Patrón"
  - No strings affected.
- `proj_00000002` Take → "Toma"
  - No strings affected.
- `feat_00000043` EQ & Compression → "EQ y compresión" — 1 string
  - `onboarding:plan_features.eq_compression` (`locales/*/onboarding.json:165`)
    - en-US: "EQ & Compression"
    - es-ES: "EQ y compresión"
- `feat_00000042` Virtual Synths → "Sintetizadores virtuales"
  - No strings affected.
- `doma_00000006` Recording → "Grabación"
  - No strings affected.
- `feat_00000041` Export → "Exportar" — 6 strings
  - `dashboard:projects.project_card_export` (`locales/*/dashboard.json:65`)
    - en-US: "Export"
    - es-ES: "Exportar"
  - `export:export.stems_option` (`locales/*/export.json:20`)
    - en-US: "Export stems"
    - es-ES: "Exportar stems"
  - `onboarding:plan_features.export_mp3` (`locales/*/onboarding.json:172`)
    - en-US: "Export MP3"
    - es-ES: "Exportación MP3"
  - `onboarding:plan_features.export_wav_flac` (`locales/*/onboarding.json:173`)
    - en-US: "Export WAV/FLAC"
    - es-ES: "Exportación WAV/FLAC"
  - `export:export.format_wav_flac_hint` (`locales/*/export.json:14`)
    - en-US: "WAV/FLAC Export keeps full quality — best for mastering and distribution."
    - es-ES: "La exportación WAV/FLAC conserva toda la calidad: ideal para masterizar y distribuir."
  - `export:export.format_mp3_hint` (`locales/*/export.json:15`)
    - en-US: "MP3 Export creates a smaller file that's easy to share and preview."
    - es-ES: "La exportación MP3 crea un archivo más ligero, fácil de compartir y de escuchar al momento."
- `doma_00000005` Distribution → "Distribución"
  - No strings affected.
- `doma_00000004` Creation → "Creación"
  - No strings affected.
- `doma_00000003` Collaboration → "Colaboración" — 1 string
  - `dashboard:nav.collaboration` (`locales/*/dashboard.json:14`)
    - en-US: "Collaboration"
    - es-ES: "Colaboración"
- `feat_00000021` Audio Comping → "Comping de audio" — 1 string
  - `onboarding:plan_features.audio_comping` (`locales/*/onboarding.json:156`)
    - en-US: "Audio Comping"
    - es-ES: "Comping de audio"
- `feat_00000020` Drum Machines → "Cajas de ritmos"
  - No strings affected.
- `doma_00000001` Mixing & Mastering → "Mezcla y masterización"
  - No strings affected.
- `proj_00000001` Project → "Proyecto" — 16 strings
  - `dashboard:nav.projects` (`locales/*/dashboard.json:11`)
    - en-US: "Projects"
    - es-ES: "Proyectos"
  - `dashboard:header.search_placeholder` (`locales/*/dashboard.json:33`)
    - en-US: "Search projects and plugins"
    - es-ES: "Buscar proyectos y plugins"
  - `dashboard:projects.section_title` (`locales/*/dashboard.json:46`)
    - en-US: "Your Projects"
    - es-ES: "Tus proyectos"
  - `dashboard:projects.new_project_button` (`locales/*/dashboard.json:47`)
    - en-US: "New project"
    - es-ES: "Nuevo proyecto"
  - `dashboard:projects.empty_state_title` (`locales/*/dashboard.json:48`)
    - en-US: "No projects yet"
    - es-ES: "Aún no tienes proyectos"
  - `dashboard:projects.empty_state_body` (`locales/*/dashboard.json:49`)
    - en-US: "Create your first project and start building your sound."
    - es-ES: "Crea tu primer proyecto y empieza a dar forma a tu sonido."
  - `dashboard:projects.empty_state_cta` (`locales/*/dashboard.json:50`)
    - en-US: "Create a project"
    - es-ES: "Crear proyecto"
  - `dashboard:projects.project_card_open` (`locales/*/dashboard.json:62`)
    - en-US: "Open project"
    - es-ES: "Abrir proyecto"
  - `dashboard:projects.project_card_delete_confirm` (`locales/*/dashboard.json:67`)
    - en-US: "Delete "{project_name}"? This cannot be undone."
    - es-ES: "¿Eliminar "{project_name}"? Esta acción no se puede deshacer."
  - `dashboard:new_project_modal.title` (`locales/*/dashboard.json:86`)
    - en-US: "New project"
    - es-ES: "Nuevo proyecto"
  - `dashboard:new_project_modal.field_name_label` (`locales/*/dashboard.json:87`)
    - en-US: "Project name"
    - es-ES: "Nombre del proyecto"
  - `dashboard:new_project_modal.field_name_placeholder` (`locales/*/dashboard.json:88`)
    - en-US: "Untitled project"
    - es-ES: "Proyecto sin título"
  - `dashboard:new_project_modal.create_button` (`locales/*/dashboard.json:99`)
    - en-US: "Create project"
    - es-ES: "Crear proyecto"
  - `validation:project_name_empty` (`locales/*/validation.json:13`)
    - en-US: "Project name cannot be empty."
    - es-ES: "El nombre del proyecto no puede estar vacío."
  - `sample:sample_strings.project_card_bpm_summary` (`locales/*/sample.json:11`)
    - en-US: "This project runs at {bpm} BPM, so keep the metronome in sync before you record."
    - es-ES: "Este proyecto está a {bpm} BPM: sincroniza el metrónomo antes de grabar."
  - `sample:sample_strings.field_key_helper` (`locales/*/sample.json:12`)
    - en-US: "Choose the key your project is in — this sets the default scale for the melody generator."
    - es-ES: "Elige la tonalidad de tu proyecto: será la escala predeterminada del generador de melodías."

## Term match

- `feat_00000012` Sample Library: approved es-es term "librería de samples" (was pending "biblioteca de samples") — 4 strings
  - `dashboard:nav.sample_library` (`locales/*/dashboard.json:13`)
    - en-US: "Sample Library"
    - es-ES: "Biblioteca de samples" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_20gb` (`locales/*/onboarding.json:161`)
    - en-US: "Sample Library (20 GB)"
    - es-ES: "Biblioteca de samples (20 GB)" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_100gb` (`locales/*/onboarding.json:162`)
    - en-US: "Sample Library (100 GB)"
    - es-ES: "Biblioteca de samples (100 GB)" (expected term: "librería de samples")
  - `onboarding:plan_features.sample_library_200gb` (`locales/*/onboarding.json:163`)
    - en-US: "Sample Library (200 GB)"
    - es-ES: "Biblioteca de samples (200 GB)" (expected term: "librería de samples")
- `feat_00000019` One-Click Distribution: approved "distribución en un clic" (was pending "distribución con un clic") — 2 strings
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic" (expected term: "distribución en un clic")
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic" (expected term: "distribución en un clic"; verb-form CTA)
- `feat_00000039` Track Metadata Editor: approved "editor de metadatos del tema" (was pending "…de pista") — 2 strings
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista" (expected term: "editor de metadatos del tema")
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista" (expected term: "editor de metadatos del tema")
- `feat_00000014` Arrangement Timeline: approved "línea de tiempo del arreglo" (was "…de arreglos") — 1 string
  - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`)
    - en-US: "Arrangement Timeline"
    - es-ES: "Línea de tiempo de arreglos" (expected term: "línea de tiempo del arreglo")
- `plan_00000025` Free Trial: approved "prueba gratuita" (ontology notes reject "prueba gratis") — 1 string
  - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`)
    - en-US: "Start Free Trial"
    - es-ES: "Probar gratis" (expected term: "prueba gratuita"; judgment call — verb CTA, the other trial string uses the term correctly)
- `proj_00000004` Track (song sense): ontology term "pista" is for the editor lane only; market profile says finished song → "tema". Judgment call — 3 strings use "pista" for a finished song — 3 strings
  - `export:export.dialog_title` (`locales/*/export.json:12`)
    - en-US: "Export your track"
    - es-ES: "Exporta tu pista" ("Exporta tu pista" — refers to the finished song; expected: "tema")
  - `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`)
    - en-US: "Your track is louder than most streaming platforms allow. It may be turned down on playback."
    - es-ES: "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming. Es posible que le bajen el volumen al reproducirla." ("Tu pista suena…" — refers to the finished song; expected: "tema")
  - `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`)
    - en-US: "Make your first tracks"
    - es-ES: "Crea tus primeras pistas" ("primeras pistas" — "first tracks" = songs (concept definition: "aimed at making first tracks"); expected: "tema")
- `feat_00000041` Export: es-ES uses the noun "exportación" where the approved term is "Exportar" (the old MP3 Export / WAV/FLAC Export concepts, which matched "exportación MP3/WAV/FLAC", no longer exist). Likely acceptable inflection — needs a terminology decision — 4 strings
  - `onboarding:plan_features.export_mp3` (`locales/*/onboarding.json:172`)
    - en-US: "Export MP3"
    - es-ES: "Exportación MP3" (matched "exportación"; approved term: "Exportar")
  - `onboarding:plan_features.export_wav_flac` (`locales/*/onboarding.json:173`)
    - en-US: "Export WAV/FLAC"
    - es-ES: "Exportación WAV/FLAC" (matched "exportación"; approved term: "Exportar")
  - `export:export.format_wav_flac_hint` (`locales/*/export.json:14`)
    - en-US: "WAV/FLAC Export keeps full quality — best for mastering and distribution."
    - es-ES: "La exportación WAV/FLAC conserva toda la calidad: ideal para masterizar y distribuir." (matched "exportación"; approved term: "Exportar")
  - `export:export.format_mp3_hint` (`locales/*/export.json:15`)
    - en-US: "MP3 Export creates a smaller file that's easy to share and preview."
    - es-ES: "La exportación MP3 crea un archivo más ligero, fácil de compartir y de escuchar al momento." (matched "exportación"; approved term: "Exportar")

## Forbidden variants

None. 0 `forbidden`, 0 `info` across 92 string references (83 unique texts). No concept has allowed/forbidden variants defined (55 checked).

## Market availability

- `feat_00000009` Jam Session (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`)
    - en-US: "Real-Time Jam Sessions"
    - es-ES: "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`)
    - en-US: "Unlimited Jam Sessions"
    - es-ES: "Jam sessions ilimitadas"
- `feat_00000017` Loudness Analyzer (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
  - `export:export.loudness_check_title` (`locales/*/export.json:17`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
- `feat_00000019` One-Click Distribution (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
- `feat_00000039` Track Metadata Editor (`not_available`; was `available`) — 2 strings
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
- `plan_00000001` Studio Pro (`not_available`; was `planned`) — 2 strings
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`)
    - en-US: "Studio Pro"
    - es-ES: "Studio Pro"
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`)
    - en-US: "Everything in Studio Pro, plus:"
    - es-ES: "Todo lo incluido en Studio Pro y además:"
- `plan_00000006` Studio Max (`not_available`; was `planned`) — 1 string
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`)
    - en-US: "Studio Max"
    - es-ES: "Studio Max"

Unknown availability (`not_set`): Chord Detection — appears in no string. No strings affected.

## English label changes

Plural-only renames, inferred by name matching (the re-keyed IDs can't prove identity). Current en-US strings already use the new labels. es-es term for each is unchanged in meaning; a terminologist can decide whether anything is needed.

- `feat_00000049`: "Virtual Instrument" → "Virtual Instruments" (es-es term now "Instrumentos virtuales"); all in sync — 3 strings
  - `onboarding:plan_features.virtual_instruments_10` (`locales/*/onboarding.json:158`)
    - en-US: "10 Virtual Instruments"
    - es-ES: "10 instrumentos virtuales"
  - `onboarding:plan_features.virtual_instruments_40` (`locales/*/onboarding.json:159`)
    - en-US: "40 Virtual Instruments"
    - es-ES: "40 instrumentos virtuales"
  - `onboarding:plan_features.unlimited_instruments` (`locales/*/onboarding.json:160`)
    - en-US: "Unlimited Instruments"
    - es-ES: "Instrumentos ilimitados"
- `feat_00000013`: "Shared Project" → "Shared Projects" (es-es term now "Proyectos compartidos"); all in sync — 1 string
  - `onboarding:plan_features.shared_projects` (`locales/*/onboarding.json:176`)
    - en-US: "Shared Projects"
    - es-ES: "Proyectos compartidos"
- `feat_00000044`: "Comment & Marker" → "Comments & Markers" (es-es term now "Comentarios y marcadores"); all in sync — 1 string
  - `onboarding:plan_features.comments_markers` (`locales/*/onboarding.json:180`)
    - en-US: "Comments & Markers"
    - es-ES: "Comentarios y marcadores"

## Target labels proposed

None. Every concept now has an es-es term, so `propose_translation` was not called.

## New-concept candidates

Response: `added: 4`, `counted_as_repeats: 0`, `hidden_previously_rejected: 0`, `resurfaced_for_review: 0`, no errors. (Previous run's 7 candidates showed as repeats; all 4 here are `added`, so the queue may have been reset along with the re-key.)

- Sound Design — es-ES "Diseño de sonido", 3 strings (`dashboard:new_project_modal.template_sound_design`, `sample:sample_strings.template_sound_design_description`, `onboarding:profile_setup.field_role_option_sound_designer`)
- Metronome — "Metrónomo", 2 strings (`dashboard:studio.toolbar_metronome`, `sample:sample_strings.project_card_bpm_summary`)
- Key — "Tonalidad", 4 strings (`dashboard:projects.project_card_key_label`, `dashboard:new_project_modal.field_key_label`, `dashboard:new_project_modal.field_key_placeholder`, `sample:sample_strings.field_key_helper`)
- Stem Export — "Exportar stems" / "stem listo" / "stems listos", 3 strings (`export:export.stems_option`, `export:export.stems_count_singular`, `export:export.stems_count_plural`)

## Other observations (carried over)

- `onboarding:profile_setup.field_role_option_sound_designer` (`onboarding.json:86`): "Diseño de sonido" names the discipline, not the role.
- `onboarding.json:196` en-US note says Style Transfer "Do not translate"; ontology es-es term is translated ("Transferencia de estilo").
- `export.json`: `stems_count_singular` / `_plural` are still two keys rather than one ICU plural message.

## Affected string IDs

1. Needs a string fix
```
dashboard:nav.sample_library  feat_00000012  term-match
export:export.distribution_cta  feat_00000019  term-match, feat_00000019  availability
export:export.metadata_cta  feat_00000039  term-match, feat_00000039  availability
onboarding:plan_features.arrangement_timeline  feat_00000014  term-match
onboarding:plan_features.one_click_distribution  feat_00000019  term-match, feat_00000019  availability
onboarding:plan_features.sample_library_100gb  feat_00000012  term-match
onboarding:plan_features.sample_library_200gb  feat_00000012  term-match
onboarding:plan_features.sample_library_20gb  feat_00000012  term-match
onboarding:plan_features.track_metadata_editor  feat_00000039  term-match, feat_00000039  availability
onboarding:plan_selection.cta_start_trial  plan_00000025  term-match
```
2. Needs a product or terminology decision
```
export:export.dialog_title  proj_00000004  term-match(song sense)
export:export.format_mp3_hint  feat_00000041  term-match(noun form)
export:export.format_wav_flac_hint  feat_00000041  term-match(noun form)
export:export.loudness_check_title  feat_00000017  availability
export:export.loudness_too_loud_warning  proj_00000004  term-match(song sense)
onboarding:plan_features.export_mp3  feat_00000041  term-match(noun form)
onboarding:plan_features.export_wav_flac  feat_00000041  term-match(noun form)
onboarding:plan_features.feature_includes_studio_pro_all  plan_00000001  availability
onboarding:plan_features.loudness_analyzer  feat_00000017  availability
onboarding:plan_features.real_time_jam_sessions  feat_00000009  availability
onboarding:plan_features.unlimited_jam_sessions  feat_00000009  availability
onboarding:plans.creator_starter_tagline  proj_00000004  term-match(song sense)
onboarding:plans.studio_max_name  plan_00000006  availability
onboarding:plans.studio_pro_name  plan_00000001  availability
```
3. Changed in Black Ice, strings already in sync
```
dashboard:nav.ai_composition  doma_00000002  status-change
dashboard:nav.chord_progression  ai t_00000003  status-change
dashboard:nav.melody_generator  ai t_00000001  status-change
dashboard:studio.ai_composition_hint  ai t_00000003  status-change, ai t_00000001  status-change
dashboard:studio.ai_composition_label  doma_00000002  status-change
export:export.mastering_chain_toggle  feat_00000015  status-change
onboarding:plan_features.chord_progression_generator  ai t_00000003  status-change
onboarding:plan_features.comments_markers  feat_00000044  label-change, status-change
onboarding:plan_features.feature_includes_creator_max  plan_00000004  status-change
onboarding:plan_features.feature_includes_creator_pro  plan_00000003  status-change
onboarding:plan_features.feature_includes_starter  plan_00000002  status-change
onboarding:plan_features.feature_includes_studio_pro  plan_00000005  status-change
onboarding:plan_features.feature_includes_studio_starter  plan_00000002  status-change
onboarding:plan_features.mastering_chain  feat_00000015  status-change
onboarding:plan_features.melody_generator  ai t_00000001  status-change
onboarding:plan_features.pattern_sequencer  feat_00000016  status-change
onboarding:plan_features.piano_roll  feat_00000010  status-change
onboarding:plan_features.scale_assistant  feat_00000048  status-change
onboarding:plan_features.shared_projects  feat_00000013  label-change, status-change
onboarding:plan_features.style_transfer  ai t_00000002  status-change
onboarding:plan_features.unlimited_instruments  feat_00000049  label-change, status-change
onboarding:plan_features.version_history  feat_00000018  status-change
onboarding:plan_features.virtual_instruments_10  feat_00000049  label-change, status-change
onboarding:plan_features.virtual_instruments_40  feat_00000049  label-change, status-change
onboarding:plan_selection.audience_tab_creator  plan_00000014  status-change
onboarding:plan_selection.audience_tab_studio  plan_00000026  status-change
onboarding:plans.creator_max_name  plan_00000004  status-change
onboarding:plans.creator_pro_name  plan_00000003  status-change
onboarding:plans.creator_starter_name  plan_00000002  status-change
onboarding:plans.studio_starter_name  plan_00000005  status-change
sample:sample_strings.field_key_helper  ai t_00000001  status-change
sample:sample_strings.track_type_midi_description  doma_00000002  status-change
```
