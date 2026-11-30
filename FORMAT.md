# Format des données Athar

- `quran/<édition>/<sourate>.json` : `{"edition", "sura", "verses": [[n° verset, texte], ...]}`
- `hadith/<édition>/index.json` : nom du recueil et liste des livres (sections)
- `hadith/<édition>/<livre>.json` (ou `<livre>-<page>.json`) : `[{"n": numéro, "an": numéro arabe, "t": texte, "g": [[savant, grade]], "r": [livre, hadith]}]`
- `tafsir/<édition>/<sourate>.json` : `{"sura", "ayat": [[n° verset, texte], ...]}`
- `turath/<genre>/<livre>/<version>.txt` : texte intégral au format OpenITI mARkdown (`.partNN` si découpé)
- `catalog/*.json` : métadonnées de chaque édition (langue, auteur, provenance, empreinte, avertissements)
- `raw/` (Internet Archive uniquement) : fichiers d'origine non convertis
