# Volleyball Coaching

Volleyball-App für Trainerinnen und Trainer: Punkte zählen, Spielerstatistik, Kader, Regelkunde, Aufgaben der Offiziellen, Taktikboard, Trainingsplanung und Zuspieler-Analyse. Läuft als Android-App (APK) und als Web-App (GitHub Pages). Alle Daten bleiben auf dem Gerät – kein Konto, kein Tracking, keine Werbung, keine externen Schriften.

**Kurzbeschreibung fürs Repository:**
Volleyball-App für Trainer: Punkte zählen, Spielerstatistik, Kader, Regelkunde, Offizielle, Taktikboard und Trainingsplanung – offline, ohne Konto.

## Funktionen

| Bereich | Funktionen |
|---|---|
| **Neues Spiel** | Nur Scoren, Scoren + Statistik oder nur Statistik · Best of 3/5, Beach, 1 Satz oder eigener Modus · Satzball-Hinweis, Rückgängig |
| **Statistik** | Pro Spieler und Satz: Angriff und Annahme (+/0/−), Block, Service, Sonstiges (+/−) · Startspieler und Reihenfolge pro Satz · Gegner-Angriffspunkte und Eigenfehler (Angriff/Service/Sonstiges) · Bei „Scoren + Statistik“ führen Angriff, Block, Service und Gegner-Buttons den Spielstand automatisch · Crunch Time ab 20 (Tiebreak ab 10) mit eigener Auswertung · Angriffsquote (Anzahl, Erfolg, Effizienz) · Korrekturmodus · Auswertung je Satz, gesamt oder Crunch Time, sortierbar nach Bilanz |
| **Export** | Ganzes Spiel oder einzelner Spieler als WhatsApp-Text, Teilen-Menü, Bild (PNG), PDF (A4) oder CSV (Excel) |
| **Kader** | Mehrere Teams mit Rückennummer, Name und Position · Team beim Spielstart wählen, Spieler pro Spiel ergänzen oder entfernen · Export als JSON/CSV, Import aus Datei, Spielerliste des Verbands (PDF, nur Namen) oder eingefügtem Text (z. B. Teamseite von volleynet.at) |
| **Verlauf** | Bis zu 30 gespeicherte Spiele mit Statistik |
| **Regelkunde** | Reiter Halle (FIVB 2025–2028, NÖVV), Beach (FIVB 2025–2028, ÖVV-Bewerbe) und Änderungen der neuen Saison · Neuerungen markiert · Suche über alle Reiter und Offizielle mit Trefferhervorhebung |
| **Offizielle** | Zeitplan vor dem Spiel ab Anpfiffzeit (Standard/Bundesliga) · Aufgaben von 1. SR, 2. SR, Schreiber, Linienrichter, Coach und Team |
| **Taktikboard** | 3 gg 3, 4 gg 4, 6 gg 6 · Spieler und Ball verschieben, Laufwege zeichnen · 5:1-Annahme im Dreierriegel (Z1–Z2), 4 Abwehrvarianten mit Libero auf Pos. 5, Spielsituationen · Kurzüberblick Spielsysteme |
| **Trainingsplanung** | Zielgruppe nach Altersklasse und Niveau · 54 Übungen in 10 Kategorien mit Suche und Filter · Mehrfachauswahl im Katalog → neue oder bestehende Einheit · Trainingsmappen je Mannschaft mit Suche · Einheit mit Phasen, Minuten, Notizen und Zeitsumme · Als Vorlage oder aus vergangenem Training kopieren · Eigene Übungen mit Skizze vom Taktikboard · Teilen per WhatsApp |
| **Zuspieler-Analyse** | Setter Distribution für Gegner oder eigenes Team, im Match oder Training · Pro Aktion 2 Taps: Annahme (# + − = Abwehr) und Angreifer · Feld in Angriffsformation nach dem Positionswechsel, umschaltbar auf Grundaufstellung · Rotation, Wechsel, Satz, Crunch Time (CT-Button) · Auswertung nach Rotation und Annahmequalität, Angreifer mit Punkt/Fehler/Effizienz · Export WhatsApp, Bild, PDF, CSV |
| **Angriffsanalyse** | Vor dem Start wählen, was erfasst wird (Vorlagen Zuspieler, Angriff, Kompakt oder eigene Bausteine), Erfassung und Auswertung zeigen nur das Gewählte · Ziel im Gegnerfeld antippen, Schlagart hart/Lob/Blockout · Shot-Chart mit Zonen, Linie/Diagonal/Kurz mit Effizienz, Profil je Angreifer, auch über alle Analysen eines Teams · Export WhatsApp, Bild, PDF, CSV |
| **Anleitung** | Menüpunkt am Dashboard: Beschreibung aller Bereiche und „Neu in dieser Version“ |
| **Tutorials** | Schritt für Schritt zum Mittippen mit Beispieldaten: Spielstand, Statistik, Zuspiel-Analyse, Angriffsanalyse · Menüpunkt am Dashboard und „Tutorial“ direkt in jeder Sektion (öffnet das passende Kapitel) · eigene Daten bleiben unverändert |
| **Abschluss** | Nach Spielende bzw. „Beenden“ (Spiel und Zuspieler-Analyse, laufendes Spiel auch direkt auf der Dashboard-Karte): Speichern oder Verwerfen, Verwerfen mit Sicherheitsabfrage |
| **Backup** | Alle Daten als JSON-Datei sichern und auf einem anderen Gerät einspielen, mit Prüfung und Bestätigung |

## Release-Regel

Bei jedem Release (neue `VERSION` in `index.html`):

1. Cache-Name in `sw.js` (`vbc-<version>`) erhöhen.
2. **Anleitung aktualisieren:** `HELP_NEW` („Neu in dieser Version“) ersetzen und die Abschnitte in `HELP` an geänderte Funktionen anpassen.
3. Funktionstabelle in diesem README nachziehen.

## Installation

- **Android:** APK aus dem neuesten Release installieren. Beim ersten Mal fragt Android, ob Installationen aus dieser Quelle erlaubt sind.
- **Web / installierbare App (PWA):** [rennhm.github.io/volleyball-coaching](https://rennhm.github.io/volleyball-coaching/) in Chrome öffnen und über ⋮ → „App installieren“ (Android: „Zum Startbildschirm hinzufügen“ → „Installieren“) installieren. Die App startet dann im eigenen Fenster und funktioniert nach dem ersten Aufruf auch offline. Updates werden beim nächsten Öffnen mit Netz geladen. Die gespeicherten Daten bleiben erhalten, solange die Adresse gleich bleibt.

## Datenschutz

Alle Daten liegen ausschließlich im lokalen Speicher des Browsers bzw. der App. Es wird nichts an einen Server übertragen. Geteilt wird nur, was du selbst über Teilen, WhatsApp oder einen Datei-Export versendest. Unter **Info → Datensicherung** kannst du Daten sichern oder auf ein anderes Gerät übertragen.

Die Web-Version wird über GitHub Pages ausgeliefert. Beim Aufruf verarbeitet GitHub als Hoster technisch notwendige Zugriffsdaten (z. B. IP-Adresse); die App selbst überträgt keine Daten. Spielerdaten anderer, vor allem von Minderjährigen, nur mit Einverständnis weitergeben.

## Quellen und Lizenzen

- **Offizielle & Spielvorbereitung:** zusammengefasst und bearbeitet nach [DiSK – Digitaler Schiedsrichterkurs](https://disk.eduloop.de/loop/DiSK_-_Digitaler_Schiedsrichterkurs) (Gernot Schirmbacher), Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de). Dieser Teil wird unter derselben Lizenz weitergegeben und darf nicht kommerziell genutzt werden.
- **Regelkunde:** Kurzfassung in eigenen Worten nach den FIVB-Regeln 2025–2028 (Halle und Beach), den NÖVV-Bestimmungen 2026 und der ÖVV-Ausschreibung Beach 2026. Verbindlich sind der Originaltext und die Ausschreibung.
- **Trainingsübungen:** in eigenen Worten zusammengefasst, ohne übernommene Abbildungen, nach:
  - mobilepraxis „Volleyball“ (BASPO)
  - Swiss-Volley-Praxisbeilage 2/2011
  - Koordinationsleiter-Drills (volleyballkompass.de)
  - „Volleyball Skills & Drills“ (OHSVCA)
  - ÜL-Unterlagen Volleyball (u. a. M. Plessl)
- **Taktikboard-Formationen (5-1):** neu gezeichnet nach Swiss Volley, „Volleyball für Kinder“.
- **Zuspieler-Analyse:** Methode „Setter Distribution“ und Annahmeskala wie in den Scouting-Programmen Data Volley und VolleyStation, für die Erfassung durch eine Person vereinfacht.
- Die App ist kein offizielles Angebot von ÖVV, NÖVV oder DiSK.

## Haftung

Angaben ohne Gewähr. Verbindlich sind Regelwerk, Ausschreibung und aktuelle Vorgaben des Verbands.

## Offenlegung

Gemäß § 25 Mediengesetz: Medieninhaber Martin Rennhofer, Prinzersdorf (Österreich). Private, nicht kommerzielle Hilfs-App für Volleyball-Trainer, ohne Werbung. Kein offizielles Angebot eines Vereins oder Verbands.
