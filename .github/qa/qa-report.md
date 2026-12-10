**6 keys translated (`session_tools`), 6 flagged. Black Ice was unavailable for this run: the MCP server refused the connection because it needs a new sign-in. No terminology governance was applied.**

### Needs human review
- **Black Ice unavailable.** None of `get_market_profile`, `check_term`, `validate_translation`, `propose_translation` or `suggest_candidates` could be called. Terms come from existing `locales/es-ES/` strings, and the register (informal "tú") matches those files. A reviewer should re-run this job after Black Ice is authorized, or check every term below by hand.
- Terminology gaps not written back to Black Ice (nothing was proposed or queued):
  - Pitch Correction → "corrección de afinación" (`session_tools:session_tools.pitch_correction_cta`)
  - Chord Detection → "Detección de acordes" (`session_tools:session_tools.chord_detection_hint`)
  - Reference Track → "pista de referencia" (`session_tools:session_tools.reference_track_label`)

### Ontology terms used (not checked in Black Ice; taken from existing es-ES files)
- Generador de melodías: consistent with `dashboard:nav.melody_generator` and `onboarding:…melody_generator`
- Analizador de loudness: consistent with `onboarding` and `export:…loudness_check_title`
- Historial de versiones: consistent with `onboarding:…version_history`
- corrección de afinación / Detección de acordes / pista de referencia: new wording; whether these concepts exist in Black Ice is unknown

### Consistency / drift
- `melody_cta`: rewritten as "Usar el Generador de melodías" to fit the button. The idea of generating a melody is carried by the feature name instead of a separate verb.
- Capitalization of new feature names isn't settled yet. "Detección de acordes" starts with a capital at the start of a sentence, while "corrección de afinación" is lowercase in the middle of one. Existing terms use sentence case, so this should be confirmed once the terms are in Black Ice.

### Needs design review
- `session_tools:session_tools.history_link`: "Restaurar del Historial de versiones", 36 vs 28 characters (en-US). Caused by: Historial de versiones.
- `session_tools:session_tools.pitch_correction_cta`: "Aplicar corrección de afinación", 31 vs 22 characters. Caused by: corrección de afinación.
- `session_tools:session_tools.reference_track_label`: "Añadir pista de referencia", 26 vs 21 characters. Caused by: pista de referencia.
