# es-ES terminology audit — 2026-12-21

**76 mapped es-ES strings checked across 40 of 55 concepts (check_term on all 55: 55 found with an es-es term, 0 without; 0 have allowed/forbidden variants defined); 250 es-ES strings (superset of the mapped ones) validated in `validate_translation`, 1 call: 0 forbidden, 0 info. Findings: 9 term mismatches (4 concepts), 14 availability strings (6 concepts), 3 English label renames (all strings in sync), 4 judgment items. 0 target labels proposed, 5 candidates submitted (2 added, 3 repeats).**

> **Ontology re-keyed since last audit.** Every concept ID in the 2026-11-09 baseline (`feat_00000001`…, `plan_00000004`…, `prod_…`) is gone; the current ontology has 55 concepts under new IDs, so ID-based comparison would call all 55 "new" and all 35 baseline entries "removed". Status/availability/label changes below were therefore matched **by English name** (judgment — please confirm the mapping). Some old IDs were reused for different concepts (e.g. baseline `plan_00000004` = Studio Starter, now Creator Max); IDs quoted in "Resolved" are the **old** ones. The baseline is rewritten with the new IDs. Three concept IDs contain a space (`ai t_0000000N`) and `add-_0000000N` looks truncated; they work in `check_term` but may be a Black Ice ID-formatting glitch.

## New since last audit

Everything below is new relative to the 2026-11-09 report, except where marked *(carried over)*.

### Availability: now `not_available` (was `available` or `planned`) — 14 strings

- `plan_00000001` Studio Pro `planned` → `not_available` — 3 strings
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`)
    - en-US: "Studio Pro"
    - es-ES: "Studio Pro"
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`)
    - en-US: "Everything in Studio Pro, plus:"
    - es-ES: "Todo lo incluido en Studio Pro y además:"
  - `onboarding:plans.studio_pro_tagline` (`locales/*/onboarding.json:139`)
    - en-US: "Collaborative production"
    - es-ES: "Producción colaborativa"
- `plan_00000006` Studio Max `planned` → `not_available` — 2 strings
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`)
    - en-US: "Studio Max"
    - es-ES: "Studio Max"
  - `onboarding:plans.studio_max_tagline` (`locales/*/onboarding.json:141`)
    - en-US: "Professional environment"
    - es-ES: "Entorno profesional"
- `feat_00000009` Jam Session `available` → `not_available` — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`)
    - en-US: "Real-Time Jam Sessions"
    - es-ES: "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`)
    - en-US: "Unlimited Jam Sessions"
    - es-ES: "Jam sessions ilimitadas"
- `feat_00000019` One-Click Distribution `available` → `not_available` — 2 strings
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
- `feat_00000039` Track Metadata Editor `available` → `not_available` — 2 strings
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"
- `feat_00000017` Loudness Analyzer `available` → `not_available` — 3 strings
  - `export:export.loudness_check_title` (`locales/*/export.json:17`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"
  - `export:export.loudness_result` (`locales/*/export.json:18`)
    - en-US: "Integrated loudness: {lufs} LUFS (target {target_lufs} LUFS)"
    - es-ES: "Loudness integrado: {lufs} LUFS (objetivo: {target_lufs} LUFS)"
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`)
    - en-US: "Loudness Analyzer"
    - es-ES: "Analizador de loudness"

### Term mismatches against approved terms — 9 strings

- `feat_00000039` Track Metadata Editor — 2 strings — es-ES uses "metadatos de pista"; approved term is "editor de metadatos del tema" (lane vs. song sense; "metadatos de la pista" is a rejected variant)
  - `export:export.metadata_cta` (`locales/*/export.json:23`)
    - en-US: "Edit details in the Track Metadata Editor"
    - es-ES: "Abrir editor de metadatos de pista"
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`)
    - en-US: "Track Metadata Editor"
    - es-ES: "Editor de metadatos de pista"
- `feat_00000019` One-Click Distribution — 2 strings — approved term "distribución en un clic" (preposition "en", not "con")
  - `export:export.distribution_cta` (`locales/*/export.json:24`)
    - en-US: "Release with One-Click Distribution"
    - es-ES: "Distribuir con un clic"
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`)
    - en-US: "One-Click Distribution"
    - es-ES: "Distribución con un clic"
- `feat_00000014` Arrangement Timeline — 1 strings — approved term "línea de tiempo del arreglo" (was "de arreglos"; es-ES string unchanged)
  - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`)
    - en-US: "Arrangement Timeline"
    - es-ES: "Línea de tiempo de arreglos"
- `feat_00000012` Sample Library — 4 strings — approved term "librería de samples" (was "biblioteca de samples"; es-ES strings unchanged). Black Ice note says "biblioteca is more correct… reviewer should confirm", so listed under decisions, not fixes.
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

### English label changes (renamed in Black Ice) — strings already in sync

- `feat_00000044` "Comment & Marker" → "Comments & Markers" — 1 strings, all **in sync** (use the current label); es-es term unchanged: "Comentarios y marcadores"
  - `onboarding:plan_features.comments_markers` (`locales/*/onboarding.json:180`)
    - en-US: "Comments & Markers"
    - es-ES: "Comentarios y marcadores"
- `feat_00000049` "Virtual Instrument" → "Virtual Instruments" — 2 strings, all **in sync** (use the current label); es-es term unchanged: "Instrumentos virtuales"
  - `onboarding:plan_features.virtual_instruments_10` (`locales/*/onboarding.json:158`)
    - en-US: "10 Virtual Instruments"
    - es-ES: "10 instrumentos virtuales"
  - `onboarding:plan_features.virtual_instruments_40` (`locales/*/onboarding.json:159`)
    - en-US: "40 Virtual Instruments"
    - es-ES: "40 instrumentos virtuales"
- `feat_00000013` "Shared Project" → "Shared Projects" — 1 strings, all **in sync** (use the current label); es-es term unchanged: "Proyectos compartidos"
  - `onboarding:plan_features.shared_projects` (`locales/*/onboarding.json:176`)
    - en-US: "Shared Projects"
    - es-ES: "Proyectos compartidos"

### Judgment items (not in Black Ice as findings)

- `proj_00000004` Track — Black Ice term "Pista" is lane sense only; song sense must be "tema" (market profile, check_term note "Never track"). These en-US strings mean the finished song but es-ES says "pista" — 3 strings
  - `export:export.dialog_title` (`locales/*/export.json:12`)
    - en-US: "Export your track"
    - es-ES: "Exporta tu pista"
  - `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`)
    - en-US: "Your track is louder than most streaming platforms allow. It may be turned down on playback."
    - es-ES: "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming. Es posible que le bajen el volumen al reproducirla."
  - `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`)
    - en-US: "Make your first tracks"
    - es-ES: "Crea tus primeras pistas"
- `plan_00000025` Free Trial — approved "prueba gratuita"; market profile: "gratis" only for no-cost access, not trials. CTA "Probar gratis" is a trial CTA — 1 string
  - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`)
    - en-US: "Start Free Trial"
    - es-ES: "Probar gratis" (expected term: "prueba gratuita")
- `feat_00000041` Export — concepts "MP3 Export" and "WAV/FLAC Export" (baseline `feat_00000005`, `feat_00000014`) no longer exist; these strings mapped to Export ("Exportar") by judgment. es-ES uses the noun "exportación" — 4 strings
  - `export:export.format_wav_flac_hint` (`locales/*/export.json:14`)
    - en-US: "WAV/FLAC Export keeps full quality — best for mastering and distribution."
    - es-ES: "La exportación WAV/FLAC conserva toda la calidad: ideal para masterizar y distribuir."
  - `export:export.format_mp3_hint` (`locales/*/export.json:15`)
    - en-US: "MP3 Export creates a smaller file that's easy to share and preview."
    - es-ES: "La exportación MP3 crea un archivo más ligero, fácil de compartir y de escuchar al momento."
  - `onboarding:plan_features.export_mp3` (`locales/*/onboarding.json:172`)
    - en-US: "Export MP3"
    - es-ES: "Exportación MP3"
  - `onboarding:plan_features.export_wav_flac` (`locales/*/onboarding.json:173`)
    - en-US: "Export WAV/FLAC"
    - es-ES: "Exportación WAV/FLAC"

## Resolved since last audit

- `feat_00000266` Punch-In Recording term mismatch (`onboarding:plan_features.punch_in_recording`): Black Ice term is now "grabación con punch-in", which the string matches — resolved by Black Ice change.
- `feat_00000013` Chord Progression Generator availability `planned`: now `available` (`onboarding:plan_features.chord_progression_generator`, `dashboard:nav.chord_progression`).
- `feat_00000016` Comment & Marker `not_available` (`onboarding:plan_features.comments_markers`): now `available`.
- `feat_00000017` Version History `planned` (`onboarding:plan_features.version_history`): now `available`.
- `plan_00000004` Studio Starter, `prod_00000002` Studio `planned` (`onboarding:plans.studio_starter_name`, `onboarding:plan_features.feature_includes_studio_pro`, `onboarding:plan_selection.audience_tab_studio`): now `available`.
- `plan_00000005` Studio Pro / `plan_00000006` Studio Max strings are *not* resolved — availability moved `planned` → `not_available` (see above; judgment: same concepts matched by name).
- Unknown-availability items `feat_00000268` Scale Assistant and `feat_00000272` AI Composition: now `available`.
- Candidates Audio Comping, Chord Explorer, Interactive Lessons, Drum Pattern Generator are now ontology concepts, so no longer submitted.
- Concepts `feat_00000269` Stem Separation, `feat_00000270` Smart Mix Assistant, `feat_00000271` Lyric Assistant (no es-es term, no strings) no longer exist in Black Ice; nothing to propose.

## Status changes

Matched by English name against the 2026-11-09 baseline. Strings listed once per concept (one line each: ID, location, en → es).

**All 55 concept IDs are new** (re-keyed). Beyond the findings above, name-matched changes:

- `plan_00000005` Studio Starter (baseline `plan_00000004`): status `pending` → `approved`; availability `planned` → `available` — 2 strings
  - `onboarding:plans.studio_starter_name` (`locales/*/onboarding.json:136`) "Studio Starter" → "Studio Starter"
  - `onboarding:plan_features.feature_includes_studio_pro` (`locales/*/onboarding.json:187`) "Everything in Studio Starter, plus:" → "Todo lo incluido en Studio Starter y además:"
- `plan_00000001` Studio Pro (baseline `plan_00000005`): status `pending` → `approved`; availability `planned` → `not_available` — 3 strings
  - `onboarding:plans.studio_pro_name` (`locales/*/onboarding.json:138`) "Studio Pro" → "Studio Pro"
  - `onboarding:plan_features.feature_includes_studio_pro_all` (`locales/*/onboarding.json:190`) "Everything in Studio Pro, plus:" → "Todo lo incluido en Studio Pro y además:"
  - `onboarding:plans.studio_pro_tagline` (`locales/*/onboarding.json:139`) "Collaborative production" → "Producción colaborativa"
- `plan_00000006` Studio Max (baseline `plan_00000006`): status `pending` → `approved`; availability `planned` → `not_available` — 2 strings
  - `onboarding:plans.studio_max_name` (`locales/*/onboarding.json:140`) "Studio Max" → "Studio Max"
  - `onboarding:plans.studio_max_tagline` (`locales/*/onboarding.json:141`) "Professional environment" → "Entorno profesional"
- `plan_00000002` Creator Starter (baseline `plan_00000001`): status `pending` → `approved` — 3 strings
  - `onboarding:plans.creator_starter_name` (`locales/*/onboarding.json:130`) "Creator Starter" → "Creator Starter"
  - `onboarding:plan_features.feature_includes_starter` (`locales/*/onboarding.json:184`) "All Creator Starter features" → "Todas las funciones de Creator Starter"
  - `onboarding:plan_features.feature_includes_studio_starter` (`locales/*/onboarding.json:186`) "All Creator Starter features" → "Todas las funciones de Creator Starter"
- `plan_00000003` Creator Pro (baseline `plan_00000002`): status `pending` → `approved` — 2 strings
  - `onboarding:plans.creator_pro_name` (`locales/*/onboarding.json:132`) "Creator Pro" → "Creator Pro"
  - `onboarding:plan_features.feature_includes_creator_pro` (`locales/*/onboarding.json:188`) "All Creator Pro features" → "Todas las funciones de Creator Pro"
- `plan_00000004` Creator Max (baseline `plan_00000003`): status `pending` → `approved` — 2 strings
  - `onboarding:plans.creator_max_name` (`locales/*/onboarding.json:134`) "Creator Max" → "Creator Max"
  - `onboarding:plan_features.feature_includes_creator_max` (`locales/*/onboarding.json:189`) "All Creator Max features" → "Todas las funciones de Creator Max"
- `plan_00000026` Studio (baseline `prod_00000002`): status `pending` → `approved`; availability `planned` → `available` — 1 strings
  - `onboarding:plan_selection.audience_tab_studio` (`locales/*/onboarding.json:107`) "Studio" → "Studio"
- `plan_00000014` Creator (baseline `prod_00000001`): status `pending` → `approved` — 1 strings
  - `onboarding:plan_selection.audience_tab_creator` (`locales/*/onboarding.json:105`) "Creator" → "Creator"
- `feat_00000049` Virtual Instruments (baseline `feat_00000003`): status `pending` → `approved`; es-es term "instrumento virtual" → "Instrumentos virtuales"; en label "Virtual Instrument" → "Virtual Instruments" — 2 strings
  - `onboarding:plan_features.virtual_instruments_10` (`locales/*/onboarding.json:158`) "10 Virtual Instruments" → "10 instrumentos virtuales"
  - `onboarding:plan_features.virtual_instruments_40` (`locales/*/onboarding.json:159`) "40 Virtual Instruments" → "40 instrumentos virtuales"
- `feat_00000048` Scale Assistant (baseline `feat_00000268`): status `pending` → `approved`; availability `not_set` → `available` — 1 strings
  - `onboarding:plan_features.scale_assistant` (`locales/*/onboarding.json:183`) "Scale Assistant" → "Asistente de escalas"
- `feat_00000044` Comments & Markers (baseline `feat_00000016`): availability `not_available` → `available`; es-es term "comentario y marcador" → "Comentarios y marcadores"; en label "Comment & Marker" → "Comments & Markers" — 1 strings
  - `onboarding:plan_features.comments_markers` (`locales/*/onboarding.json:180`) "Comments & Markers" → "Comentarios y marcadores"
- `feat_00000039` Track Metadata Editor (baseline `feat_00000021`): status `pending` → `approved`; availability `available` → `not_available`; es-es term "editor de metadatos de pista" → "Editor de metadatos del tema" — 2 strings
  - `export:export.metadata_cta` (`locales/*/export.json:23`) "Edit details in the Track Metadata Editor" → "Abrir editor de metadatos de pista"
  - `onboarding:plan_features.track_metadata_editor` (`locales/*/onboarding.json:175`) "Track Metadata Editor" → "Editor de metadatos de pista"
- `doma_00000002` AI Composition (baseline `feat_00000272`): status `pending` → `approved`; availability `not_set` → `available` — 3 strings
  - `dashboard:nav.ai_composition` (`locales/*/dashboard.json:17`) "AI Composition" → "Composición con IA"
  - `dashboard:studio.ai_composition_label` (`locales/*/dashboard.json:130`) "AI Composition" → "Composición con IA"
  - `sample:sample_strings.track_type_midi_description` (`locales/*/sample.json:14`) "Add a MIDI track when you want to program notes with the AI composition tools instead of recording live audio." → "Añade una pista MIDI para programar notas con las herramientas de Composición con IA en vez de grabar audio en directo."
- `ai t_00000003` Chord Progression Generator (baseline `feat_00000013`): availability `planned` → `available` — 3 strings
  - `dashboard:nav.chord_progression` (`locales/*/dashboard.json:16`) "Chord Progression" → "Progresiones de acordes"
  - `dashboard:studio.ai_composition_hint` (`locales/*/dashboard.json:131`) "Generate melodies, chord progressions, and drum patterns powered by ECHOCRAFT AI." → "Genera melodías, progresiones de acordes y patrones de batería con la IA de ECHOCRAFT. Tú eliges qué se queda."
  - `onboarding:plan_features.chord_progression_generator` (`locales/*/onboarding.json:169`) "Chord Progression Generator" → "Generador de progresiones de acordes"
- `ai t_00000002` Style Transfer (baseline `feat_00000012`): status `pending` → `approved` — 1 strings
  - `onboarding:plan_features.style_transfer` (`locales/*/onboarding.json:171`) "Style Transfer" → "Transferencia de estilo"
- `feat_00000019` One-Click Distribution (baseline `feat_00000020`): status `pending` → `approved`; availability `available` → `not_available`; es-es term "distribución con un clic" → "Distribución en un clic" — 2 strings
  - `export:export.distribution_cta` (`locales/*/export.json:24`) "Release with One-Click Distribution" → "Distribuir con un clic"
  - `onboarding:plan_features.one_click_distribution` (`locales/*/onboarding.json:174`) "One-Click Distribution" → "Distribución con un clic"
- `feat_00000018` Version History (baseline `feat_00000017`): status `pending` → `approved`; availability `planned` → `available` — 1 strings
  - `onboarding:plan_features.version_history` (`locales/*/onboarding.json:179`) "Version History" → "Historial de versiones"
- `feat_00000017` Loudness Analyzer (baseline `feat_00000019`): status `pending` → `approved`; availability `available` → `not_available` — 3 strings
  - `export:export.loudness_check_title` (`locales/*/export.json:17`) "Loudness Analyzer" → "Analizador de loudness"
  - `export:export.loudness_result` (`locales/*/export.json:18`) "Integrated loudness: {lufs} LUFS (target {target_lufs} LUFS)" → "Loudness integrado: {lufs} LUFS (objetivo: {target_lufs} LUFS)"
  - `onboarding:plan_features.loudness_analyzer` (`locales/*/onboarding.json:167`) "Loudness Analyzer" → "Analizador de loudness"
- `feat_00000016` Pattern Sequencer (baseline `feat_00000002`): status `pending` → `approved` — 1 strings
  - `onboarding:plan_features.pattern_sequencer` (`locales/*/onboarding.json:151`) "Pattern Sequencer" → "Secuenciador de patrones"
- `feat_00000015` Mastering Chain (baseline `feat_00000011`): status `pending` → `approved` — 2 strings
  - `export:export.mastering_chain_toggle` (`locales/*/export.json:16`) "Apply Mastering Chain" → "Aplicar cadena de masterización"
  - `onboarding:plan_features.mastering_chain` (`locales/*/onboarding.json:166`) "Mastering Chain" → "Cadena de masterización"
- `feat_00000014` Arrangement Timeline (baseline `feat_00000267`): es-es term "línea de tiempo de arreglos" → "Línea de tiempo del arreglo" — 1 strings
  - `onboarding:plan_features.arrangement_timeline` (`locales/*/onboarding.json:152`) "Arrangement Timeline" → "Línea de tiempo de arreglos"
- `feat_00000013` Shared Projects (baseline `feat_00000015`): status `pending` → `approved`; es-es term "proyecto compartido" → "Proyectos compartidos"; en label "Shared Project" → "Shared Projects" — 1 strings
  - `onboarding:plan_features.shared_projects` (`locales/*/onboarding.json:176`) "Shared Projects" → "Proyectos compartidos"
- `feat_00000012` Sample Library (baseline `feat_00000008`): status `pending` → `approved`; es-es term "biblioteca de samples" → "Librería de samples" — 4 strings
  - `dashboard:nav.sample_library` (`locales/*/dashboard.json:13`) "Sample Library" → "Biblioteca de samples"
  - `onboarding:plan_features.sample_library_20gb` (`locales/*/onboarding.json:161`) "Sample Library (20 GB)" → "Biblioteca de samples (20 GB)"
  - `onboarding:plan_features.sample_library_100gb` (`locales/*/onboarding.json:162`) "Sample Library (100 GB)" → "Biblioteca de samples (100 GB)"
  - `onboarding:plan_features.sample_library_200gb` (`locales/*/onboarding.json:163`) "Sample Library (200 GB)" → "Biblioteca de samples (200 GB)"
- `feat_00000010` Piano Roll (baseline `feat_00000006`): status `pending` → `approved` — 1 strings
  - `onboarding:plan_features.piano_roll` (`locales/*/onboarding.json:150`) "Piano Roll" → "Piano roll"
- `feat_00000009` Jam Session (baseline `feat_00000018`): status `pending` → `approved`; availability `available` → `not_available` — 2 strings
  - `onboarding:plan_features.real_time_jam_sessions` (`locales/*/onboarding.json:177`) "Real-Time Jam Sessions" → "Jam sessions en tiempo real"
  - `onboarding:plan_features.unlimited_jam_sessions` (`locales/*/onboarding.json:178`) "Unlimited Jam Sessions" → "Jam sessions ilimitadas"
- `ai t_00000001` Melody Generator (baseline `feat_00000010`): status `pending` → `approved` — 3 strings
  - `dashboard:nav.melody_generator` (`locales/*/dashboard.json:15`) "Melody Generator" → "Generador de melodías"
  - `onboarding:plan_features.melody_generator` (`locales/*/onboarding.json:168`) "Melody Generator" → "Generador de melodías"
  - `sample:sample_strings.field_key_helper` (`locales/*/sample.json:12`) "Choose the key your project is in — this sets the default scale for the melody generator." → "Elige la tonalidad de tu proyecto: será la escala predeterminada del generador de melodías."

## New concepts (not in baseline by ID or name)

- `add-_00000002` Extra Sample Storage → "almacenamiento adicional de samples" (approved, available) — 0 strings
  - No strings affected.
- `ai t_00000005` Chord Detection → "detección de acordes" (approved, not_set) — 0 strings
  - No strings affected.
- `plan_00000025` Free Trial → "Prueba gratuita" (approved, available) — 2 strings
  - `onboarding:plan_selection.cta_start_trial` (`locales/*/onboarding.json:116`) "Start Free Trial" → "Probar gratis"
  - `onboarding:plan_selection.billing_free_trial_note` (`locales/*/onboarding.json:118`) "Start your free trial — no credit card required." → "Empieza tu prueba gratuita: no necesitas tarjeta."
- `feat_00000047` Chord Explorer → "Explorador de acordes" (approved, available) — 1 strings
  - `onboarding:plan_features.chord_explorer` (`locales/*/onboarding.json:182`) "Chord Explorer" → "Explorador de acordes"
- `add-_00000003` Additional User Seats → "Usuarios adicionales" (approved, available) — 0 strings
  - No strings affected.
- `feat_00000046` Interactive Lessons → "Lecciones interactivas" (approved, available) — 1 strings
  - `onboarding:plan_features.interactive_lessons` (`locales/*/onboarding.json:181`) "Interactive Lessons" → "Lecciones interactivas"
- `feat_00000045` Instrument Presets → "Presets de instrumentos" (approved, available) — 0 strings
  - No strings affected.
- `proj_00000004` Track → "Pista" (approved, available) — 3 strings
  - `export:export.dialog_title` (`locales/*/export.json:12`) "Export your track" → "Exporta tu pista"
  - `export:export.loudness_too_loud_warning` (`locales/*/export.json:19`) "Your track is louder than most streaming platforms allow. It may be turned down on playback." → "Tu pista suena más fuerte de lo que admiten la mayoría de las plataformas de streaming. Es posible que le bajen el volumen al reproducirla."
  - `onboarding:plans.creator_starter_tagline` (`locales/*/onboarding.json:131`) "Make your first tracks" → "Crea tus primeras pistas"
- `doma_00000008` Learning → "Aprendizaje" (approved, available) — 0 strings
  - No strings affected.
- `add-_00000001` Sound Pack → "Pack de sonidos" (approved, available) — 0 strings
  - No strings affected.
- `ai t_00000004` Drum Pattern Generator → "Generador de patrones de batería" (approved, available) — 1 strings
  - `onboarding:plan_features.drum_pattern_generator` (`locales/*/onboarding.json:170`) "Drum Pattern Generator" → "Generador de patrones de batería"
- `doma_00000007` Instruments → "Instrumentos" (approved, available) — 2 strings
  - `dashboard:nav.instruments` (`locales/*/dashboard.json:12`) "Instruments" → "Instrumentos"
  - `onboarding:plan_features.unlimited_instruments` (`locales/*/onboarding.json:160`) "Unlimited Instruments" → "Instrumentos ilimitados"
- `proj_00000003` Pattern → "Patrón" (approved, available) — 0 strings
  - No strings affected.
- `proj_00000002` Take → "Toma" (approved, available) — 0 strings
  - No strings affected.
- `feat_00000043` EQ & Compression → "EQ y compresión" (approved, available) — 1 strings
  - `onboarding:plan_features.eq_compression` (`locales/*/onboarding.json:165`) "EQ & Compression" → "EQ y compresión"
- `feat_00000042` Virtual Synths → "Sintetizadores virtuales" (approved, available) — 0 strings
  - No strings affected.
- `doma_00000006` Recording → "Grabación" (approved, available) — 0 strings
  - No strings affected.
- `feat_00000041` Export → "Exportar" (approved, available) — 8 strings
  - `dashboard:projects.project_card_export` (`locales/*/dashboard.json:65`) "Export" → "Exportar"
  - `export:export.dialog_title` (`locales/*/export.json:12`) "Export your track" → "Exporta tu pista"
  - `export:export.format_wav_flac_hint` (`locales/*/export.json:14`) "WAV/FLAC Export keeps full quality — best for mastering and distribution." → "La exportación WAV/FLAC conserva toda la calidad: ideal para masterizar y distribuir."
  - `export:export.format_mp3_hint` (`locales/*/export.json:15`) "MP3 Export creates a smaller file that's easy to share and preview." → "La exportación MP3 crea un archivo más ligero, fácil de compartir y de escuchar al momento."
  - `export:export.stems_option` (`locales/*/export.json:20`) "Export stems" → "Exportar stems"
  - `export:export.progress_label` (`locales/*/export.json:25`) "Exporting {track_name}… {percent}%" → "Exportando {track_name}… {percent} %"
  - `onboarding:plan_features.export_mp3` (`locales/*/onboarding.json:172`) "Export MP3" → "Exportación MP3"
  - `onboarding:plan_features.export_wav_flac` (`locales/*/onboarding.json:173`) "Export WAV/FLAC" → "Exportación WAV/FLAC"
- `doma_00000005` Distribution → "Distribución" (approved, available) — 0 strings
  - No strings affected.
- `doma_00000004` Creation → "Creación" (approved, available) — 0 strings
  - No strings affected.
- `doma_00000003` Collaboration → "Colaboración" (approved, available) — 1 strings
  - `dashboard:nav.collaboration` (`locales/*/dashboard.json:14`) "Collaboration" → "Colaboración"
- `feat_00000021` Audio Comping → "Comping de audio" (approved, available) — 1 strings
  - `onboarding:plan_features.audio_comping` (`locales/*/onboarding.json:156`) "Audio Comping" → "Comping de audio"
- `feat_00000020` Drum Machines → "Cajas de ritmos" (approved, available) — 0 strings
  - No strings affected.
- `doma_00000001` Mixing & Mastering → "Mezcla y masterización" (approved, available) — 0 strings
  - No strings affected.
- `proj_00000001` Project → "Proyecto" (approved, available) — 0 strings
  - No strings affected.

## Forbidden variants

None. 0 `forbidden`, 0 `info` (validate_translation scanned 55 approved terms; no concept has variants defined).

## Market availability

Flagged (14 strings, listed in full under *New since last audit*): Studio Pro (3), Studio Max (2), Jam Session (2), One-Click Distribution (2), Track Metadata Editor (2), Loudness Analyzer (3).

Unknown (`not_set`), listed once: `ai t_00000005` Chord Detection — no strings use it.

## Target labels proposed

None. Every concept has an es-es term, so `propose_translation` was not called.

## New-concept candidates

Response: `added: 2`, `counted_as_repeats: 3`, `hidden_previously_rejected: 0`, `resurfaced_for_review: 0`, no errors. (Which two were new is not reported by the API.)

- Sound Design — "Diseño de sonido", 3
- Metronome — "Metrónomo", 2
- Key — "Tonalidad", 4
- Stems — "stems", 3
- Tempo — "Tempo", 2

## Other observations

- `onboarding:profile_setup.field_role_option_sound_designer` (`onboarding.json:86`): "Diseño de sonido" names the discipline, not the role *(carried over)*.
- `onboarding.json:196` note says Style Transfer "Do not translate"; ontology es-es term is translated ("Transferencia de estilo") *(carried over)*.
- `export.json:37` note references Stem Export `feat_00000273`, and `export.json:31/32` notes call "WAV/FLAC Export"/"MP3 Export" ontology feature names — none exist in the current ontology.
- `dashboard:studio.toolbar_loop` (`dashboard.json:114`): es-ES "Bucle"; market profile says keep English "loop(s)". No concept, judgment only.
- Baseline `en_previous_terms` carried: Melody Generator ["Melody Composer"]; added Comments & Markers ["Comment & Marker"], Virtual Instruments ["Virtual Instrument"], Shared Projects ["Shared Project"].

## Affected string IDs

1. Needs a string fix
```
export:export.distribution_cta  feat_00000019  term-match
export:export.metadata_cta  feat_00000039  term-match
onboarding:plan_features.arrangement_timeline  feat_00000014  term-match
onboarding:plan_features.one_click_distribution  feat_00000019  term-match
onboarding:plan_features.track_metadata_editor  feat_00000039  term-match
```
2. Needs a product or terminology decision
```
dashboard:nav.sample_library  feat_00000012  term-match (pending confirmation)
export:export.dialog_title  proj_00000004  track-song-sense
export:export.distribution_cta  feat_00000019  availability
export:export.format_mp3_hint  feat_00000041  removed-concept-mapping
export:export.format_wav_flac_hint  feat_00000041  removed-concept-mapping
export:export.loudness_check_title  feat_00000017  availability
export:export.loudness_result  feat_00000017  availability
export:export.loudness_too_loud_warning  proj_00000004  track-song-sense
export:export.metadata_cta  feat_00000039  availability
onboarding:plan_features.export_mp3  feat_00000041  removed-concept-mapping
onboarding:plan_features.export_wav_flac  feat_00000041  removed-concept-mapping
onboarding:plan_features.feature_includes_studio_pro_all  plan_00000001  availability
onboarding:plan_features.loudness_analyzer  feat_00000017  availability
onboarding:plan_features.one_click_distribution  feat_00000019  availability
onboarding:plan_features.real_time_jam_sessions  feat_00000009  availability
onboarding:plan_features.sample_library_100gb  feat_00000012  term-match (pending confirmation)
onboarding:plan_features.sample_library_200gb  feat_00000012  term-match (pending confirmation)
onboarding:plan_features.sample_library_20gb  feat_00000012  term-match (pending confirmation)
onboarding:plan_features.track_metadata_editor  feat_00000039  availability
onboarding:plan_features.unlimited_jam_sessions  feat_00000009  availability
onboarding:plan_selection.cta_start_trial  plan_00000025  trial-wording
onboarding:plans.creator_starter_tagline  proj_00000004  track-song-sense
onboarding:plans.studio_max_name  plan_00000006  availability
onboarding:plans.studio_max_tagline  plan_00000006  availability
onboarding:plans.studio_pro_name  plan_00000001  availability
onboarding:plans.studio_pro_tagline  plan_00000001  availability
```
3. Changed in Black Ice, strings already in sync
```
dashboard:nav.ai_composition  doma_00000002  status-change
dashboard:nav.chord_progression  ai t_00000003  status-change
dashboard:nav.melody_generator  ai t_00000001  status-change
dashboard:studio.ai_composition_hint  ai t_00000003  status-change
dashboard:studio.ai_composition_label  doma_00000002  status-change
export:export.mastering_chain_toggle  feat_00000015  status-change
onboarding:plan_features.chord_progression_generator  ai t_00000003  status-change
onboarding:plan_features.comments_markers  feat_00000044  label-change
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
onboarding:plan_features.shared_projects  feat_00000013  label-change
onboarding:plan_features.style_transfer  ai t_00000002  status-change
onboarding:plan_features.version_history  feat_00000018  status-change
onboarding:plan_features.virtual_instruments_10  feat_00000049  label-change
onboarding:plan_features.virtual_instruments_40  feat_00000049  label-change
onboarding:plan_selection.audience_tab_creator  plan_00000014  status-change
onboarding:plan_selection.audience_tab_studio  plan_00000026  status-change
onboarding:plans.creator_max_name  plan_00000004  status-change
onboarding:plans.creator_pro_name  plan_00000003  status-change
onboarding:plans.creator_starter_name  plan_00000002  status-change
onboarding:plans.studio_starter_name  plan_00000005  status-change
sample:sample_strings.field_key_helper  ai t_00000001  status-change
sample:sample_strings.track_type_midi_description  doma_00000002  status-change
```
