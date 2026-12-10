# es-ES localization QA

6 keys translated (`session_tools.json`, new file); 0 failed validation, 3 flagged for review.

## Ontology terms used
- Generador de melodías (Melody Generator): approved
- Analizador de loudness (Loudness Analyzer): approved
- Historial de versiones (Version History): approved
- Not in the ontology, so these are my proposed wordings: Corrección de tono (Pitch Correction), Detección de acordes (Chord Detection), tema de referencia (Reference Track; "tema" because it is a finished song, per the market profile)

## New-concept candidates
3 candidates sent to the Black Ice queue (3 added, 0 repeats, 0 previously rejected).

## Consistency / drift
- `session_tools.pitch_correction_cta`: "Corrección de tono" could be confused with "tonalidad" (key). "Corrección de afinación" is the other option. A reviewer should confirm when they approve the candidate.
- New strings keep the capital on feature names inside a sentence ("Usar el Generador de melodías"). `sample.json` `field_key_helper` writes "generador de melodías" in lowercase. A house rule is needed on capitalizing feature names inside sentences.
- Two buttons go over the profile's 3-word button rule, because each feature name is 3 words by itself. Both stay within the ~30% length expansion allowance:
  - `session_tools.melody_cta`: "Usar el Generador de melodías", 29 characters vs 39 in en-US
  - `session_tools.pitch_correction_cta`: "Aplicar Corrección de tono", 26 characters vs 22 in en-US
