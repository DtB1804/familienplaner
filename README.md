# Family Planner – Projektübersicht

Stand: 27.11.2026 · Repository `DtB1804/familienplaner`, Commit `31ef157`

Privater Familienkalender für iPhone, iPad und Apple Watch. Ziel: gemeinsame Termine der
Familie an einem Ort organisieren und klären, **wer bringt, wer holt, wann**. Jede Person
behält ihren eigenen Kalender; Family Planner ergänzt ihn.

Anzeigename „Family Planner“, technischer Name `Familienplaner`.

## Status

| Punkt | Stand |
|---|---|
| App Store | Version 1.0 (Build 49) freigegeben 23.10.2026, abrufbar seit 28.10.2026 |
| Verteilung | „Nicht gelistet“ (nur per Direktlink), genehmigt 21.10.2026, Fall 102994477684 |
| Verfügbarkeit | Deutschland; DSA-Status „kein Händler“ (23.10.2026) |
| Preis | kostenlos, keine Käufe, keine Werbung, kein Tracking |
| Verträge | Vertrag für kostenlose Apps aktiv; Bank/Steuer nicht nötig |
| TestFlight | weiter für Vorab-Tests neuer Builds |

## Kennungen

| | |
|---|---|
| Bundle-ID | `de.barg.familienplaner` |
| iCloud-Container | `iCloud.de.barg.familienplaner` |
| App Group | `group.de.barg.familienplaner` |
| Team-ID | KF96Z9PD9Q |
| Apple-ID der App (App Store Connect) | 6814992718 |
| Plattform | iOS 26, SwiftUI; Watch-App, Widgets, Teilen-Erweiterung |

## Technik in Kürze

- **Daten:** Core Data mit `NSPersistentCloudKitContainer`, kein SwiftData. Drei Stores:
  `private` (Eigentümer), `shared` (Eingeladene, CKShare), `local` (nur Gerät).
- **Kein eigener Server.** Termine liegen in der iCloud des Haushalts-Eigentümers und
  werden per iCloud-Freigabe mit eingeladenen Familienmitgliedern geteilt.
- **Kalender:** Übernahme aus iPhone-Kalendern je Kalender (nicht zeigen / nur „Belegt“ /
  mit Titel), Fenster 7 Tage zurück bis 90 Tage voraus, ohne Notizen. Rückweg: Eintrag in
  den eigenen Kalender (Standard oder gewählt), erkennbar an der URL
  `familyplanner://event/<UUID>`; andere Termine werden nie angefasst.
- **Zuständigkeiten:** Bringen/Holen/Begleiten als offene Aufgabe; Übernahme legt einen
  neuen Datensatz an (konfliktfrei bei gleichzeitigen Übernahmen).
- **Watch und Widgets** lesen nur einen vom iPhone erzeugten Ausschnitt, keine eigene
  Datenhaltung.
- **Foto/Text zu Termin:** Texterkennung auf dem Gerät; Vorschläge werden nie ohne
  Bestätigung zu Terminen.

Verbindliche Architekturregeln (23 Regeln, Begründungen, Arbeitsweise): **`CLAUDE.md`**
im Repository. Vor jeder Codeänderung lesen.

## Funktionen (Stand Build 49)

- Tag (Spalten je Person), Woche, Monat; Zoom; Personenfilter; Suche
- Termine anlegen, Serien (26 Wochen rollierend), ganztägige Termine
- Verschieben per Ziehen (Zeit) und seitlich in andere Personenspalte
- Offene Zuständigkeiten, „Übernehme ich“ (auch für ganze Serie), Vorabend-Abfrage
- Kalendertermine: „?“ bis „Bringen/Holen/Nicht nötig“ geklärt; in andere Spalte ziehen;
  weitere Personen unter „Für wen“
- Mitteilungen: Erinnerungen, neue offene Aufgaben, „Neu für dich“
- Freie Zeit finden; Termine aus Foto, PDF oder Text (auch über Teilen-Knopf)
- Familie: Mitglieder, Einladen (CKShare), Kinderansicht, Sicherung (.ics), Haushalt löschen
- Kurzanleitung im Ansicht-Menü; iCloud-Status-Hinweis; Barrierefreiheit (Dynamic Type,
  VoiceOver)

## Bauen ohne Mac (GitHub Actions)

| Workflow | Auslöser | Ergebnis | Log-Branch |
|---|---|---|---|
| Build | Push auf `main` | Simulator-Build | `ci-log` |
| TestFlight | Push auf `testflight` | signiert, Upload zu TestFlight; Build-Nr. = Laufnummer | `ci-log-testflight` |
| Tests | nachts 2–3 Uhr bei neuem Code (nicht bei reinen `*.md`/`docs/`); sofort per Push auf `run-tests` nur auf Wunsch | Unit-, UI-, Barrierefreiheitstests | `ci-log-tests` |
| Screenshots | Push auf `screenshots` | App-Store-Bildschirmfotos | `ci-screenshots` |
| AdHoc-Development | siehe Workflow | Ad-hoc-Build (Development-CloudKit) | `ci-log-adhoc` |
| CloudKit-Schema | Push auf `cloudkit-schema` | neue Felder in CloudKit Development | – |

Log-Branches werden bei jedem Lauf überschrieben: mit Plus-Refspec holen.
Projektdatei wird aus `project.yml` (XcodeGen) erzeugt.

**Modelländerungen:** neue Modellversion → Workflow CloudKit-Schema → im CloudKit-Dashboard
nach Production übernehmen → erst dann TestFlight-Build.

## Betrieb und Zugänge

- **GitHub-Token** (fine-grained, `familienplaner-claude`): läuft **19.01.2027** ab.
  Etwa eine Woche vorher in GitHub → Settings → Developer settings → Personal access
  tokens → Regenerate. Der Token gehört nie ins Repository oder in Projektdokumente.
- App-Store-Connect-Schlüssel und CloudKit-Management-Token liegen nur als GitHub-Secrets.
- Support- und Datenschutzseite: `docs/` über GitHub Pages (Branch `pages`).
- Commits mit Autor `DtB1804 <DtB1804@users.noreply.github.com>`.

## Offen / nächste Version 1.0.1

| Thema | Stand |
|---|---|
| Kontrast Mitglieder-Kürzel, abgeschnittener Hinweistext unter „Familie“ | auf `main` umgesetzt, noch nicht ausgeliefert |
| Tagesansicht: sich überschneidende Termine einer Person verdecken einander | Ursache gefunden (Termine über volle Spaltenbreite); Lösung: Spuraufteilung wie in der Wochenansicht, optional Hinweis „Überschneidet sich mit …“ |
| Antwort „Bringen/Holen“ nachträglich ändern | geht über Schalter im Termin, schlecht sichtbar; Vorschlag: Zeile oben im Termin mit „Ändern“ |
| Kalenderdienste ohne URL-Feld (z. B. Exchange) | nicht belegt; mögliche Folge doppelte Einträge |
| Verfügbarkeit USA | möglich über Verfügbarkeit verwalten; ob „nicht gelistet“ dort automatisch gilt, nicht dokumentiert |
| Einladungstest zweiter Erwachsener, Kinderansicht auf Kindergerät | warten auf Geräte (Aufgaben 6, 16) |

## Wichtige Dateien im Repository

| Datei | Inhalt |
|---|---|
| `CLAUDE.md` | verbindliche Regeln 1–23, Arbeitsweise |
| `AUFGABEN-DAVID.md` | Aufgaben, die nur der Kontoinhaber erledigen kann |
| `APP-STORE.md` | Store-Texte, Prüfhinweise, Datenschutzangaben |
| `TESTS.md`, `UX-REVIEW.md` | Testkonzept, UX-Prüfung |
| `docs/` | Support- und Datenschutzseite |
