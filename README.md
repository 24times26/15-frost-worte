# ❄️ Frost-Worte

**Tür 15** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Dienstag, 15. Dezember 2026 · Art

> Getippte Wörter frieren als Eiskristalle an die Scheibe.

## MVP / PoC

- [x] Dunkle Glasscheibe (Canvas)
- [x] Getippte Wörter werden zu Kristallkeimen
- [x] Kristallwachstum mit Verzweigung über 5 s
- [x] Wischen taut das Eis, Screenshot

**Fertig, wenn** Text erscheint sichtbar als Eiskristall-Schrift.

## Optionale Ziel-Funktionen

- [ ] Kamera als Fenster-Hintergrund
- [ ] Als Link teilen (Text in URL, Wachstum spielt neu ab)
- [ ] Anhauchen ins Mikrofon lässt die Scheibe beschlagen
- [ ] Nacht- und Morgenfarben

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1.5h
- Technik: web · Risiko: Kristall-Look
- Ähnlichster bekannter Titel: 15% Text-Partikel-Demos

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/15-frost-worte/
