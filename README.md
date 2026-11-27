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

## Build-Historie (Auszug)

| Thema | Build | Notiz |
|---|---|---|
| Termine aus Fotos | Kamera und Teilen-Knopf da (Build 27, nach Aufgabe 22) | Fotos/Screenshots/PDFs aus Mail, WhatsApp, Fotos, Dateien; **offen:** Qualität mit echten Elternbriefen testen, Text teilen |
| Ganztägige Termine | da (Build 23) | Leiste über dem Zeitstrahl, mehrtägig, auch als Serie (Geburtstag jährlich), Übernahme aus und Eintrag in iPhone-Kalender |
| Erinnerungen | da (Build 12, Hintergrund ab Build 18) | lokal je Gerät, Neuplanung auch bei Änderungen anderer |
| iPad | da (Build 12) | gleiche Oberfläche, alle Ausrichtungen |
| Terminserien | da (Build 21, Übernahme/Vorabend ab Build 22) | täglich bis jährlich, 26 Wochen rollierend; Zuständigkeit für ganze Serie; Vorabend-Abfrage mit „Übernehme ich“ in der Mitteilung |
| Freiraum-Finder | da (Build 25) | gemeinsame freie Zeit ausgewählter Personen, Dauer, Tageszeit, Wochenende/Werktage; Tippen legt Termin an |
| Hintergrundabgleich (Kalender, Erinnerungen) | da (Build 18) | stille CloudKit-Mitteilungen + BGAppRefresh; Zeitpunkt bestimmt iOS |
| Familientermine in iPhone-Kalender | da (Build 22) | eigener Kalender „Family Planner“, nur in diese Richtung, je Gerät Aus/meine/alle |
| Widgets | da (Build 25) | „Nächste Termine“ (klein/mittel/groß, Sperrbildschirm) und „Offene Zuständigkeiten“; Zifferblatt-Elemente der Watch ab Build 26 (nach Aufgabe 21) |
| Apple-Watch-App | Grundfunktion da (Build 19) | Heute/Morgen/Übermorgen, offene Zuständigkeiten, „Übernehme ich“; Zifferblatt-Elemente ab Build 26 (nach Aufgabe 21) |
| Termin in andere Personenspalte ziehen | da (Build 27) | halten und seitlich ziehen; Zuständigkeiten bleiben |
| iCloud-Status sichtbar | da (Build 28) | Hinweis bei offline, abgemeldet, Speicher voll, Abgleich gestört |
| Haushalt löschen / verlassen | da (Build 28) | Familie → ganz unten |
| Sicherung (.ics) | da (Build 28) | Familie → Sicherung |
| Erste Schritte | da (Build 28) | einmal je Gerät: wer bin ich, Kalender, Erinnerungen |
| Barrierefreiheit | Build 28 | große Schrift, VoiceOver-Texte und -Aktionen; Prüfung nachts |
| UX-Korrekturen | Build 29 | Rückgängig nach Ziehen, Ziehen nur senkrecht oder seitlich, „Übernehme ich“ im Termin, Foto-Knopf, Datum wählen und „Heute“, Einladung direkt nach dem Anlegen, Löschen mit Namenseingabe |
| UX-Feinschliff | Build 30 | durchgehend „Du“, „Wer bringt?/Wer holt?“, Editor mit Wichtigem oben, Antippen zeigt Details, eine Leiste für Personen/Tag-Woche/Zoom, Personenfilter blendet aus, Zeitstrahl passt sich an frühe/späte Termine an |
| Monatsübersicht | Build 33 | Ansicht-Menü → Monat: Punkte je Person, ganztägige Termine als Balken, Tippen öffnet den Tag |
| Text teilen / einfügen | Build 34 | Teilen-Knopf nimmt Text an (z. B. WhatsApp); „Foto oder Text“ → „Kopierten Text einfügen“ |
| Bessere Erkennung ohne KI | Build 34 | deutsche Schreibweisen: 14.10., 14. Oktober, 12.–14.10. (ganztägig), 19.30 Uhr, 15–16:30 Uhr, „Dienstag 19 Uhr“; Titel aus der Zeile davor |
| Woche/Monat sofort gefüllt, kurzer Tagestitel | Build 35 | Woche und Monat zeigen Termine schon beim ersten Öffnen; „Di., 29. Sept.“ statt abgeschnittenem Wochentag; offene Zuständigkeit in schmalen Spalten als „2 ?“ unten rechts |
| Übernehmen oben in der Termin-Ansicht | Build 36 | „Noch offen“ mit „Übernehme ich“ direkt unter dem Titel; seitliches Ziehen ohne Tageswechsel-Wischen; Titel-Trefferfläche 44 pt |
| Ziehen nach unten wieder korrekt | Build 37 | Rücknahme aus Build 36 (Termin landete zu früh); Diagnose für seitliches Ziehen im Test |
| Ziehen folgt dem Finger | Build 38 | Bewegung in globalen Koordinaten (vorher halbe Strecke); seitlich in die Spalte einer anderen Person ziehen |
| Familientest-Wünsche | Build 39 | Bringt/Holt bei Terminen aus dem iPhone-Kalender; neue offene Aufgaben anderer werden gemeldet; Einladungsfehler mit CloudKit-Code |
| Absturz beim Einladen behoben | Build 40 | Fehler aus Apples Einladungsdialog wird angezeigt statt die App zu beenden |
| Keine doppelten Mitglieder, Einladungsfehler sichtbar | Build 41 | gleicher Name oder gleiches Kürzel wird beim Anlegen abgewiesen |
| Barrierefreiheit | Build 42 | Hinweis offene Zuständigkeiten bricht um und hat vollen Kontrast; Ansicht-Knopf nur mit Symbol |
| Einladen hängt nicht mehr | Build 43 | Teilen, Freigabe lesen, Einladung annehmen und Haushalt löschen laufen außerhalb des Hauptthreads (Absturzberichte 01.10. und 08.10., 0x8BADF00D); Uhrzeitspalte als Text. Familientest 10.10.2026: Einladung angenommen, Haushalt geteilt (App muss beim Empfänger vorher über TestFlight installiert sein) |
| Einreich-Build | Build 44 | Barrierefreiheit: Uhrzeitspalte wächst mit der Schrift, Abzeichen „Holt ?“ und Hinweis offene Zuständigkeiten ohne Kürzung; Beispieldaten Mo–Fr; Watch-Beispieldaten für Bildschirmfotos (8a58da5) |
| Korrektur nach App Review 15.10. | Build 46 | Guideline 4: Watch-Symbol mit hellem Hintergrund; Guideline 5.1.1(iv): Knopf vor Kalender-Abfrage „Weiter“, bei Ablehnung „Einstellungen öffnen“ (1860395) |
| Kalendertermine: Bringen oder Holen? | Build 48 | Übernommene Termine mit Uhrzeit tragen „?“, bis „Bringen/Holen/Nicht nötig“ beantwortet ist; Hinweis in der Tagesansicht, Frage im Termin, Mitteilung beim Übernehmenden, Kalenderserien erben die Antwort (CLAUDE.md Regel 21). Kalendertermine per Ziehen in die Spalte eines anderen Mitglieds, bleibt mit dem Kalender verknüpft, Serie auf Wunsch mit (Regel 22) |
| Kurzanleitung | Build 48 | Ansicht-Menü (Tag/Woche/Monat) → „Kurzanleitung“: wichtigste Funktionen zum Aufklappen |
| Eigener Kalender statt Zusatzkalender | Build 49 | Eintragen direkt in den eigenen Kalender (alter Kalender „Family Planner“ wird aufgeräumt); bei Kalenderterminen weitere Personen unter „Für wen“; Mitteilung „Neu für dich“ und Hinweis, wenn Eintragen aus ist (Regel 23) |

## Wichtige Dateien im Repository

| Datei | Inhalt |
|---|---|
| `CLAUDE.md` | verbindliche Regeln 1–23, Arbeitsweise |
| `AUFGABEN-DAVID.md` | Aufgaben, die nur der Kontoinhaber erledigen kann |
| `APP-STORE.md` | Store-Texte, Prüfhinweise, Datenschutzangaben |
| `TESTS.md`, `UX-REVIEW.md` | Testkonzept, UX-Prüfung |
| `docs/` | Support- und Datenschutzseite |
