# FORM. – Gesamtstand und Übergabe

Stand: 17.12.2026. Dieses Dokument reicht, um die App zu verstehen, weiterzuentwickeln oder mit
einem anderen Sprachmodell weiterzubauen. Details stehen in den Phasen-Dokumenten (Abschnitt 12).

---

## 1. Links

| Was | Adresse |
|---|---|
| Neue App (live) | https://bigbro42.github.io/form-fitness/next/ |
| Alte App (unverändert, läuft parallel) | https://bigbro42.github.io/form-fitness/ |
| Repository (öffentlich) | https://github.com/Bigbro42/form-fitness |
| Download als ZIP | https://github.com/Bigbro42/form-fitness/archive/refs/heads/main.zip |

**Auf dem iPhone installieren:** Link in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Das Symbol
heißt „FORM. neu“. Nach dem ersten Start funktioniert die App offline.

---

## 2. Was die App kann

| Bereich | Inhalt |
|---|---|
| **Start** | Heutiger Plan oder spontanes Training, Zielkarte, Überblick, zuletzt trainiert. Zahnrad → Einstellungen, Datenbank-Symbol → Daten & Backup. |
| **Training** | Sätze erfassen (Wiederholungen, Gewicht, Sekunden, Minuten) mit Autosave bei jedem Tippen, Satzpause, letzte Leistung, Werte übernehmen, Rekorde, Übungen tauschen, verschieben, entfernen. Abschließen mit Dauer, Anstrengung (1–10) und Notiz. Abgeschlossene Trainings sind geschützt und nur über „Korrigieren“ änderbar. |
| **Kalender** | Startet leer. Einmalige Termine und Serien (wöchentlich, alle 2 Wochen, monatlich). Einzelne Termine auslassen, wiederherstellen, verschieben oder ändern. Serie bearbeiten, ab einem Datum beenden, löschen. Vorlagen. Ein geplanter Termin zählt nie als Training. |
| **Übungen** | 124 Übungen: Suche (deutsch, englisch, Synonyme), Filter, Körperkarte vorne und hinten zum Antippen. Je Übung Technik, häufige Fehler, Atmung, Richtwerte je Ziel, Alternativen und eigener Verlauf als Diagramm. Eigene Übungen anlegen. |
| **Fotos** | 59 Übungen mit geprüften Fotos (Free Exercise DB). Zu jeder Übung lässt sich ein eigenes Foto aufnehmen oder auswählen: verkleinert, ohne Ortsdaten, nur auf dem Gerät und im Backup. Keine automatische Erkennung. |
| **Fortschritt** | Trainings, Sätze und Zeit für 7, 30 oder 90 Tage, Trainings pro Woche (12 Wochen), Körperkarte „Trainierte Muskeln“, Rekorde, meisttrainierte Übungen, Liste aller Trainings. Zählt nur abgeschlossene Trainings. |
| **Workout-Generator** | Fokus, Ziel, Dauer (10–60 Min.), Equipment, Niveau, Anzahl der Übungen. Ausgewogen nach Bewegungsmustern. Schont auf Wunsch Muskeln, die in den letzten 48 Stunden trainiert wurden. Vor dem Start anpassbar. |
| **Ziele & Vorgaben** | Hauptziel und bis zu zwei Nebenziele (9 Ziele), Niveau, übliche Dauer, Equipment, automatische Pause. Pro Training bleibt das Ziel frei wählbar. |
| **Daten & Backup** | Übernimmt die Daten der alten App automatisch, nur lesend. Backup als JSON (mit eigenen Fotos), Trainings als CSV, Import (auch alte Backups) mit automatischer Sicherung vorher. |

---

## 3. Befehle

Voraussetzung: Node.js 22 und npm. Alle Befehle im Ordner `app/`.

| Befehl | Zweck |
|---|---|
| `npm ci` | Abhängigkeiten installieren (einmalig) |
| `npm run dev` | Entwicklungsserver, http://localhost:5173 |
| `npm run typecheck` | TypeScript prüfen |
| `npm test` | Unit-Tests (Vitest) |
| `npx playwright install chromium` | Browser für E2E-Tests installieren (einmalig) |
| `npm run build` | Produktions-Build nach `app/dist/` (inkl. Service Worker und Fotos) |
| `npm run test:e2e` | E2E-Tests (Playwright) gegen `dist/` und die alte App auf demselben Origin. Vorher `npm run build`. |
| `E2E_PUBLISHED=1 npm run test:e2e` | E2E-Tests gegen genau die veröffentlichte Ordnerstruktur (`next/`) |
| `npm run release` | Build und Kopie nach `next/` (das, was GitHub Pages veröffentlicht) |
| `node scripts/check-next.mjs` | Prüft, ob `next/` zum aktuellen Build passt |
| `npm run extract:legacy` | Übungskatalog aus der alten App neu auslesen (nur bei Änderungen an der alten App nötig) |

Im Hauptordner des Repos: `node scripts/check-release.mjs` prüft die alte App.

### Typischer Ablauf für eine Änderung

```bash
cd app
npm ci
npm run typecheck
npm test
npm run build
npm run test:e2e
npm run release
cd ..
git add -A
git commit -m "Beschreibung der Änderung"
git push
```

Live geht die Änderung, sobald sie in `main` ist. GitHub Pages veröffentlicht dann den Hauptordner
inklusive `next/` automatisch, meist innerhalb von ein bis zwei Minuten.

---

## 4. Veröffentlichung

- GitHub Pages veröffentlicht den **Hauptordner von `main`** (Einstellung „Deploy from a branch“, `.nojekyll` vorhanden).
- Die alte App liegt im Hauptordner (`index.html`, `form-*.js/css`, `service-worker.js`).
- Die neue App liegt als fertiger Build in **`next/`**. Er wird nicht automatisch gebaut, sondern mit `npm run release` erzeugt und eingecheckt.
- Die CI schlägt fehl, wenn `next/` nicht zum Build passt. Ein vergessenes `npm run release` fällt so auf.
- Gearbeitet wird auf einem Branch, nach `main` geht es per Pull Request (bisher #1 und #2).

---

## 5. Aufbau des Codes

```
form-fitness/
├── index.html, form-*.js/css, service-worker.js   alte App (nicht verändern)
├── media/exercises/                               geprüfte Übungsfotos (geteilt)
├── third-party/                                   Lizenzhinweise
├── scripts/check-release.mjs                      Prüfung der alten App
├── next/                                          veröffentlichter Build der neuen App
├── docs/                                          diese Datei und Phasen-Dokumente
├── .github/workflows/validate.yml                 CI
└── app/                                           Quellcode der neuen App
    ├── index.html, vite.config.ts, playwright.config.ts, tsconfig.json
    ├── public/                                    Manifest, Icons
    ├── scripts/                                   release, check-next, Testserver, Extraktion
    ├── src/
    │   ├── main.tsx, app.tsx                      Start, Tabs, Routing
    │   ├── sw-template.js                         Service Worker (offline)
    │   ├── domain/                                reine Logik ohne UI
    │   ├── data/                                  Übungskatalog, Inhalte, Körperkarten-Atlas
    │   ├── db/db.ts                               IndexedDB-Schema und Zusammenführen
    │   ├── legacy/                                Übernahme aus der alten App
    │   ├── backup/backup.ts                       JSON-Backup, CSV
    │   ├── photos/process.ts                      Fotos verkleinern
    │   ├── state/                                 globaler Zustand, Trainingsaktionen
    │   └── ui/                                    Komponenten, Bildschirme, Styles
    ├── tests/                                     Unit-Tests
    └── e2e/                                       E2E-Tests
```

### Technik

- Vite 8, TypeScript 5.9 (strict), Preact 11, `idb` für IndexedDB, eigener Service Worker
- Hash-Routing (`#/…`), damit die App unter jedem Unterpfad und offline läuft
- Keine Server-Komponente, keine Konten, keine Analyse, keine Daten an Dritte

### Wichtige Dateien in `src/domain/`

| Datei | Inhalt |
|---|---|
| `types.ts` | Datenmodell: `WorkoutSession`, `SetEntry`, `PlannedWorkout`, `ExerciseDef`, `Settings` |
| `catalog.ts` | Übungskatalog aus `data/` zusammengesetzt |
| `muscles.ts` | 16 Muskelregionen und Zuordnung zur Körperkarte |
| `recommendations.ts` | Richtwerte je Ziel und Übungsart (ACSM-orientiert, keine erfundenen Kilos) |
| `goals.ts`, `settings.ts` | Ziele, Einstellungen, Bereinigung ungültiger Werte |
| `session.ts` | Training anlegen, Sätze, abschließen, korrigieren |
| `calendar.ts`, `recurrence.ts` | Termine, Serien, Ausnahmen |
| `progress.ts`, `history.ts` | Auswertungen, Rekorde, Verlauf |
| `generator.ts` | Workout-Generator |
| `library.ts` | Suche und Filter |

### Bildschirme (`src/ui/screens/`)

| Adresse | Bildschirm |
|---|---|
| `#/` | Start (`Home.tsx`) |
| `#/training`, `#/training/<id>` | Laufendes Training, Übung im Training |
| `#/geschafft/<id>` | Zusammenfassung nach dem Abschluss |
| `#/kalender`, `#/planen` | Kalender, Termin planen |
| `#/uebungen`, `#/uebungen/<id>`, `#/uebungen/neu` | Bibliothek, Übungsseite, eigene Übung |
| `#/fortschritt`, `#/verlauf`, `#/verlauf/<id>` | Fortschritt, alle Trainings, Trainingsdetail |
| `#/generator` | Workout-Generator |
| `#/einstellungen` | Ziele & Vorgaben |
| `#/daten` | Daten & Backup |

---

## 6. Datenregeln (nicht brechen)

1. **Training ≠ Termin.** Nur `WorkoutSession` mit `status: "completed"` zählt als Training. Entwürfe, laufende Trainings und Kalendertermine zählen nie.
2. **Historie ist unabhängig.** Jedes Training speichert Name und Messgröße jeder Übung als Kopie. Spätere Änderungen an Bibliothek oder Vorlagen verändern alte Trainings nicht.
3. **Stabile IDs.** Übungs-IDs der alten App bleiben unverändert. Übernommene Einträge haben abgeleitete IDs (`legacy-day-<Datum>`, `legacy-random-<id>`, `legacy-plan-<id>`), damit nichts doppelt entsteht.
4. **Die alte App wird nur gelesen.** Gelesen werden die localStorage-Schlüssel `form-coach-v5` (sonst `form-trainingscoach-v4…v1`), `form-random-workouts-v1`, `form-calendar-v20`, `form-rest-length`, `form-rest-auto`. Es wird nie in localStorage geschrieben.
5. **Nichts wird gelöscht.** Vor jeder Übernahme und jedem Import wird der vorherige Stand als Sicherung abgelegt. Eigene Fotos werden durch einen Import nie gelöscht.
6. **Datenbank nur erweitern.** IndexedDB `form`, aktuell **Version 3**. Speicherbereiche: `sessions`, `plans`, `templates`, `exercises`, `snapshots`, `kv` (Einstellungen), `photos`. Neue Felder oder Bereiche immer über einen neuen `if (oldVersion < N)`-Schritt in `src/db/db.ts`, nie bestehende Bereiche löschen. Sonst kann die App auf dem Handy die vorhandenen Daten nicht mehr lesen.
7. **Backup-Format** `form-backup`, `schemaVersion: 1`. Neue Felder nur ergänzen, ältere Backups müssen weiter importierbar bleiben.
8. **Ehrlichkeit.** Keine erfundenen Werte, keine vorgetäuschte KI, keine Bilder, die eine andere Übung zeigen. Was fehlt, wird als fehlend angezeigt.

---

## 7. Tests und CI

- **87 Unit-Tests** in `app/tests/`: Übernahme, Speicher, Backup, Fotos, Kalender, Wiederholungen, Training, Bibliothek, Fortschritt, Generator, Einstellungen.
- **78 E2E-Tests** in `app/e2e/`: 39 Abläufe, jeweils auf iPhone SE (320 px) und iPhone 15. Unter anderem echte Übernahme aus der alten App, Offline-Betrieb, Backup auf ein „anderes Gerät“, kein horizontales Scrollen.
- **CI** (`.github/workflows/validate.yml`) bei jedem Push: Prüfung der alten App, Typen, Unit-Tests, Build, `check-next`, E2E-Tests.
- Alles grün auf `main`.
- **Nicht getestet:** echtes Safari auf einem iPhone, die echte Kamera, HEIC-Fotos. Die App läuft auf dem Handy der Nutzerin bzw. des Nutzers, systematisch geprüft ist das aber nicht.

---

## 8. Inhalte und Lizenzen

| Inhalt | Quelle | Lizenz |
|---|---|---|
| Übungsfotos (59 Übungen) | Free Exercise DB | Unlicense (gemeinfrei), jede Serie einzeln geprüft (`app/scripts/photo-review.json`) |
| Körperkarte | Body Muscles Atlas | Apache-2.0, Hinweise in `third-party/` |
| Übungstexte, Richtwerte | selbst erstellt | — |

Neue Bilder nur aus Quellen mit klarer Lizenz, jede Serie vor dem Einbau prüfen und die Quelle im Hinweis vermerken.

---

## 9. Bisheriger Verlauf

| Phase | Inhalt | Dokument |
|---|---|---|
| 1 | Fundament, Datenbank, Übernahme der alten Daten, Backup | `docs/PHASE1_FOUNDATION.md` |
| 2 | Trainingsablauf und Übungsseite | `docs/PHASE2_WORKOUT.md` |
| 3 | Kalender mit Serienterminen und Vorlagen | `docs/PHASE3_CALENDAR.md` |
| 4 | Bibliothek, geprüfte Fotos, Körperkarte | `docs/PHASE4_LIBRARY.md` |
| 5 | Fortschritt, trainierte Muskeln, Workout-Generator | `docs/PHASE5_PROGRESS_GENERATOR.md` |
| 6 | Langfristige Ziele und Vorgaben | `docs/PHASE6_GOALS.md` |
| 7 | Eigene Übungsfotos | `docs/PHASE7_OWN_PHOTOS.md` |

Veröffentlicht: Phasen 1–6 mit Pull Request #1, Phase 7 mit Pull Request #2.

---

## 10. Offen

1. **Fehlende Übungsfotos:** 64 Übungen der Bibliothek haben kein geprüftes Foto und zeigen stattdessen die Muskelkarte. Mögliche freie Quellen: wger.de, Wikimedia Commons. Vermutlich gibt es nicht für alle Übungen passende Bilder; die Lücken lassen sich mit eigenen Fotos füllen.
2. **Rückmeldung aus dem Alltag:** Was beim Training auf dem iPhone hakt oder fehlt, ist die wichtigste Grundlage für den nächsten Feinschliff.
3. **Alte App ablösen:** Erst wenn die neue sich bewährt hat und alle Daten darin sind. Heikel wegen der Daten: Home-Bildschirm-Apps auf dem iPhone haben einen eigenen Speicher, getrennt von Safari.
4. **Hyrox-App:** separates Projekt (`Bigbro42/Hyrox`), getrennt bearbeiten.

---

## 11. Startprompt für ein anderes Sprachmodell

```
Das ist meine Fitness-PWA "FORM.": https://github.com/Bigbro42/form-fitness
Lies zuerst docs/STAND.md vollständig, dann app/README.md und bei Bedarf docs/PHASE*.md.

Regeln:
- Die alte App im Hauptordner nicht verändern. Ihre Daten nur lesen.
- Die IndexedDB nur mit neuen Upgrade-Schritten in app/src/db/db.ts erweitern,
  nie Speicherbereiche oder Daten löschen.
- Ein geplanter Termin zählt nie als Training.
- Keine erfundenen Werte, keine vorgetäuschte KI, keine ungeprüften Bilder.
- Vor jeder Übergabe: npm run typecheck, npm test, npm run build, npm run test:e2e.
  Neue Funktionen bekommen eigene Tests.
- Veröffentlichen: npm run release in app/, next/ mit committen, per Pull Request nach main.
- Ehrlich berichten, was getestet ist und was nicht.

Meine Aufgabe: …
```

---

## 12. Weitere Dokumente

- `app/README.md` – Befehle, Aufbau, Datenregeln, Übernahme aus der alten App
- `docs/PHASE1_FOUNDATION.md` bis `docs/PHASE7_OWN_PHOTOS.md` – Entscheidungen und Details je Phase
- `docs/QUALITY_V26.md` – Qualitätsstand der alten App (Version 26)
- Kopf von `app/src/legacy/convert.ts` – genaue Regeln der Datenübernahme
