# FORM. – Gesamtstand

Stand: 17.12.2026

## Links

- **Neue App:** https://bigbro42.github.io/form-fitness/next/
- **Alte App** (unverändert): https://bigbro42.github.io/form-fitness/
- **Repository:** https://github.com/Bigbro42/form-fitness

Auf dem iPhone: den Link in Safari öffnen, **Teilen → „Zum Home-Bildschirm“** wählen. Das Symbol
heißt „FORM. neu“.

## Was die neue App kann

| Bereich | Inhalt |
|---|---|
| **Start** | Heutiger Plan oder spontanes Training, Zielkarte, Überblick, zuletzt trainiert |
| **Training** | Sätze erfassen mit Autosave, Satzpause, letzte Leistung, Rekorde, Training abschließen, später korrigieren |
| **Kalender** | Startet leer. Einmalige Termine und Serien (wöchentlich, alle 2 Wochen, monatlich). Einzelne Termine auslassen, verschieben oder ändern, Serie bearbeiten, beenden oder löschen. Vorlagen. Ein geplanter Termin zählt nie als absolviertes Training. |
| **Übungen** | 124 Übungen mit Suche, Filtern und Körperkarte. Technik, häufige Fehler, Atmung, Richtwerte je Ziel. Eigene Übungen anlegen. |
| **Fotos** | 59 Übungen mit geprüften Fotos (Free Exercise DB, Unlicense). Zu jeder Übung kann man ein eigenes Foto aufnehmen oder auswählen; es wird verkleinert und ohne Ortsdaten gespeichert. Keine automatische Erkennung. |
| **Fortschritt** | Trainings pro Woche, Körperkarte „Trainierte Muskeln“ (7/30/90 Tage), Rekorde, Verlauf pro Übung. Nur echte, abgeschlossene Trainings. |
| **Workout-Generator** | Fokus, Ziel, Dauer, Equipment, Niveau. Ausgewogen nach Bewegungsmustern, schont auf Wunsch zuletzt trainierte Muskeln, vor dem Start anpassbar. |
| **Ziele & Vorgaben** | Hauptziel und bis zu zwei Nebenziele, Niveau, übliche Dauer, Equipment, automatische Pause. Pro Training bleibt das Ziel frei wählbar. |
| **Daten & Backup** | Übernimmt die Daten der alten App, nur lesend. Backup als JSON (mit eigenen Fotos), CSV-Export, Import mit automatischer Sicherung vorher. Funktioniert offline. |

## Phasen

| Phase | Inhalt | Doku |
|---|---|---|
| 1 | Fundament, Datenbank, Übernahme der alten Daten, Backup | `docs/PHASE1_FOUNDATION.md` |
| 2 | Trainingsablauf und Übungsseite | `docs/PHASE2_WORKOUT.md` |
| 3 | Kalender mit Serienterminen und Vorlagen | `docs/PHASE3_CALENDAR.md` |
| 4 | Bibliothek, geprüfte Fotos, Körperkarte | `docs/PHASE4_LIBRARY.md` |
| 5 | Fortschritt, trainierte Muskeln, Workout-Generator | `docs/PHASE5_PROGRESS_GENERATOR.md` |
| 6 | Langfristige Ziele und Vorgaben | `docs/PHASE6_GOALS.md` |
| 7 | Eigene Übungsfotos | `docs/PHASE7_OWN_PHOTOS.md` |

Veröffentlichung: Phasen 1–6 mit Pull Request #1, Phase 7 mit Pull Request #2, beide in `main`.

## Tests

- **87 Unit-Tests** (Vitest) und **78 E2E-Tests** (Playwright: 39 Abläufe auf iPhone SE und
  iPhone 15), alle grün.
- Die CI auf GitHub prüft bei jedem Push: alte App, Typen, Unit-Tests, Build, E2E-Tests und ob
  der veröffentlichte Ordner `next/` zum Build passt.
- **Nicht getestet:** echtes Safari auf einem iPhone, die echte Kamera und HEIC-Fotos. Die App
  läuft bei dir auf dem Handy, systematisch geprüft ist das aber nicht.

## Technik (kurz)

- Neue App im Ordner `app/`: Vite, TypeScript, Preact, IndexedDB (Schema v3), eigener Service Worker.
- Veröffentlicht wird der Build im Ordner `next/` über GitHub Pages aus `main`.
  Aktualisieren: in `app/` den Befehl `npm run release` ausführen und `next/` mit committen.
- Die alte App im Hauptordner wurde nicht verändert. Ihre Daten werden nur gelesen.

## Offen

1. **Fehlende Übungsfotos (64 Übungen der Bibliothek):** Die bisherige Quelle hat dafür keine passenden Bilder.
   Weitere freie Quellen (wger.de, Wikimedia Commons) sind in dieser Arbeitsumgebung gesperrt.
   Freizuschalten unter Network access → Allowed domains: `wger.de`, `commons.wikimedia.org`,
   `upload.wikimedia.org`. Auch danach werden sich vermutlich nicht für alle Übungen Bilder finden;
   die Lücken lassen sich mit eigenen Fotos füllen.
2. **Rückmeldung aus dem Alltag:** Was beim Training auf dem iPhone hakt oder fehlt, ist die
   wichtigste Grundlage für den nächsten Feinschliff.
3. **Alte App ablösen:** Erst wenn die neue sich bewährt hat und alle Daten darin sind. Bis dahin
   laufen beide parallel.
4. **Hyrox-App:** Läuft getrennt, in einer eigenen Sitzung mit dem Repository `Bigbro42/Hyrox`.
