# CHG-005 – Vorschaubild für geteilte Links

| Feld | Inhalt |
|---|---|
| ID / Datum | CHG-005 / 08.12.2026 |
| Auftraggeber | Projektleitung |
| Status | umgesetzt, Deployment offen |

## 1. Änderung

Geteilte Links zeigen ein eigenes Bild im Format 1200 × 630 px statt des breiten Logos.

## 2. Anforderung (Soll)

- REQ-051 geändert (Bild).
- Abnahme: Bild auf allen sechs Inhaltsseiten verlinkt und abrufbar; `npm test` bestanden.
- Nicht-Scope: LinkedIn-Profil (geprüft und verworfen, DEC-029), eigene Bilder je Seite, sonstige Gestaltung.

## 3. Betroffene Spezifikation

| Typ | ID | Wirkung |
|---|---|---|
| Anforderung | REQ-051 | geändert |
| Entscheidung | DEC-029 | neu, ersetzt DEC-018 Punkt 7 (Bild) |
| Arbeitspaket | BP-021 | neu |

## 4. Validierung

| Kriterium | Ergebnis | Nachweis |
|---|---|---|
| Bild verlinkt und abrufbar | erfüllt | `[Messung]` 08.12.2026, lokal: `npm test` 12 bestanden, 3 übersprungen; `npm run test:browser` 6 von 6. |
| Live-Prüfung | offen | nach dem Deployment |
