# Knappenprüfung – Updates

Dieses Repo enthält nur die aktuelle Spieldatei des Lernspiels **Pekket Trejser** (früher Knappenprüfung)
(`Knappenpruefung.pck`) und `version.json`. Das Spiel (ab v0.28) liest beide über
`raw.githubusercontent.com`, lädt bei einer neueren Version nur die `.pck`
(unter 1 MB) und startet sich damit neu.

`version.json`:

| Feld | Bedeutung |
|------|-----------|
| `version` | Spielversion, z. B. `0.28` |
| `godot` | Godot-Version der Programmdatei, zu der die `.pck` passt. Weicht sie ab, verlangt das Spiel einmal die ganze Zip. |
| `groesse`, `sha256` | Prüfung des Downloads |
| `neu` | Kurztext, der im Titelbild angezeigt wird |

Neue Version ablegen: `spiel2d/werkzeug/update_veroeffentlichen.sh` im Spiel-Repo.
