**localize-es:** 5 keys translated (`locales/es-ES/en.json`, new file). 3 keys flagged (`export_button`, `success_toast`, `error_toast`).

**Ontology terms used**
- `Export` (feat_00000041) → "Exportar": approved, available. Used as the verb in all 5 strings ("Exportar", "Exportando", "exportado", "exportar").

**Structural i18n issues**
- `en.json` (en-US) is a new file whose flat keys have no namespace, `_metadata` or `_notes`. The filename looks like a locale code, not a namespace, so mirroring it as `es-ES/en.json` gives a Spanish file named `en.json`. Please confirm the intended namespace/filename.
- No surface or length notes on these keys. Surfaces (button and toasts) were inferred from the key names.

**Consistency / drift**
- `en:success_toast` duplicates `export:export.success_toast` (same en-US text). The existing es-ES string ("Listo. Ya puedes descargar tu archivo.") drops the governed term `Export`. The new string keeps it ("Archivo exportado. Ya puedes descargarlo."). Consider aligning the existing one, or reusing a single key.
- `en:error_toast` is an error string outside `errors.*`, which goes against the `export` scope note ("Error strings stay in errors.*"). Its wording follows the market profile's golden example ("No se ha podido exportar…") but without the invented cause and "proyecto guardado" text.
- `en:export_button` shortened to "Exportar" to fit the button (≤ 3 words, matches `project_card_export`). "archivo" is generic and was dropped. "Exportar archivo" (16 vs 11 chars) is the alternative if the button needs it.

**Needs design review**
- `en:error_toast`: "No se ha podido exportar. Vuelve a intentarlo." is 46 chars vs 32 en-US (+44%, over the ~30% expansion in the market profile). No limit is stated. Term: `Export` ("exportar").
