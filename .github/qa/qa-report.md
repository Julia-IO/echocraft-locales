**es-ES sync:** 6 keys translated (new `session_tools.json`), 4 flagged. `validate_translation`: 0 violations.

### Black Ice ontology terms used
- Generador de melodías (ai t_00000001): approved, available.
- Analizador de loudness (feat_00000017): approved, but **not_available in es-es** (see drift).
- Historial de versiones (feat_00000018): approved, available.
- Pitch Correction, Chord Detection, Reference Track: no concept. Used "corrección de afinación", "detección de acordes", "pista de referencia".

### New-concept candidates
3 candidates sent to the Black Ice queue (3 added, 0 repeats, 0 previously rejected).

### Consistency / drift
- `session_tools.loudness_hint` promotes the Loudness Analyzer, which Black Ice marks not_available for es-es. The string is translated anyway, since `export.loudness_check_title` already ships it. Please confirm whether the panel should be shown in this market.
- Mid-sentence feature names are lowercase ("Usar el generador de melodías"), matching existing es-ES usage (`export.mastering_chain_toggle`, `sample.field_key_helper`). The market profile says domain names keep source capitals, so that convention needs a decision across all files.

### Needs design review
- `session_tools:session_tools.history_link`: "Restaurar desde el historial de versiones" is 41 chars vs 28 EN (+46%, budget ~36). Caused by the term "Historial de versiones".
- `session_tools:session_tools.pitch_correction_cta`: "Aplicar corrección de afinación" is 31 chars vs 22 EN (+41%, budget ~29), and 4 words where the button limit is 3. Caused by the term "corrección de afinación" (proposed).
- `session_tools:session_tools.melody_cta`: "Usar el generador de melodías" is 29 chars vs 39 EN, which fits. It is 5 words on a button (limit 3) because the governed term alone is 3 words.
