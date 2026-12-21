# Groundhopper

Findet Fußballspiele zum Besuchen, legt den Spielplan des eigenen Vereins an und importiert gesehene Stadien.

Groundhopper ist eine Web-App für Groundhopper, die du selbst auf deinem eigenen Server betreibst. Sie sucht Spiele, die in deine freien Tage passen, schiebt Stadien, in denen du noch nicht warst, nach vorne und zeigt dir, wie weit und wie lange die Anreise ist. Außerdem schaut sie regelmäßig mehrere Wochen voraus. So erfährst du von neuen Terminierungen früh genug, um günstig zu buchen.

> **Status:** in Planung. Es gibt noch keinen lauffähigen Code. Diese README beschreibt, was gebaut werden soll. Offene Entscheidungen stehen unter [Offene Punkte](#offene-punkte).

---

## Funktionen

### Spielsuche im Reisefenster

Du gibst ein Reisefenster an, zum Beispiel *Samstag 18:00 bis Montag 22:00*. Groundhopper zeigt dir alle Spiele in diesem Zeitraum und sortiert sie:

1. Spiele in Stadien, die du **noch nicht besucht** hast, stehen vorne.
2. Bereits besuchte Stadien werden **niedriger gewichtet, aber nicht ausgeschlossen**.
3. Bei gleicher Wertung entscheiden Fahrzeit und Entfernung.

### Spielplan des eigenen Vereins

Du legst den Spielplan deines Vereins an, mit Heim- und Auswärtsspielen, Datum, Uhrzeit und Stand (**fix** oder **offen**). Groundhopper markiert damit Tage, die durch eigene Spiele blockiert sind oder blockiert sein könnten. Steht ein Termin deines Vereins noch nicht fest, wird der ganze mögliche Zeitraum als „vielleicht belegt“ angezeigt.

### Stadion-Import

Du importierst die Stadien, die du schon gesehen hast, samt deinen Besuchen, zum Beispiel aus einer Stadion-App oder aus einer eigenen Liste (CSV). Daraus entsteht deine persönliche Groundhopping-Historie. Auf ihr beruht die Gewichtung in der Spielsuche.

### Reisecheck

Zu jedem Spiel zeigt Groundhopper **Kilometer und Fahrzeit** von deinen Abfahrtsorten, etwa Wohnort, Arbeitsort oder Heimatort der Eltern. Mehrere Abfahrtsorte sind möglich. Angezeigt wird jeweils der passendste.

### Terminierungs-Wächter

Spieltage sind oft wochenlang nur grob angesetzt, die genaue Anstoßzeit kommt erst mit der Terminierung. Groundhopper prüft deshalb automatisch **ein- bis zweimal pro Woche** die Spielpläne für die **nächsten 2–3 Monate** und hält fest, was sich geändert hat:

- **Neu fix:** Ein Spiel hat jetzt Datum und Anstoßzeit. Das ist das Signal zum Buchen.
- **Neu im Zeitraum:** Ein Spiel ist neu in deinem Vorausblick aufgetaucht.
- **Verlegt:** Datum oder Uhrzeit haben sich geändert, besonders wichtig bei Spielen, die du schon vorgemerkt hast.

Jede Änderung wird gegen deine Lage geprüft: Passt das Spiel in ein Reisefenster? Kollidiert es mit einem Spiel deines Vereins? Ist das Stadion neu für dich?

Beim nächsten Öffnen der App siehst du nur das, was neu ist:

```
Neu seit Montag (Check Do 06:00)
✅ FIX      Sa 14.03. 15:30  Heimverein – Gastverein   [neues Stadion]  312 km / 3:20 h  passt
✅ FIX      So 15.03. 13:30  Heimverein – Gastverein   [neues Stadion]  188 km / 2:05 h  passt
⚠️ VERLEGT  Fr 13.03. → Sa 14.03.                      kollidiert mit eigenem Heimspiel
```

---

## Geplant

- **Aktive Benachrichtigungen:** Groundhopper meldet neue oder verlegte Terminierungen von selbst, statt nur in der App anzuzeigen. Der Kanal (z. B. E-Mail, Push oder Messenger) ist noch offen. Diese Benachrichtigungen bauen auf der Änderungsliste des Terminierungs-Wächters auf.
- **Merkliste und Buchungsstatus:** Spiele vormerken und als „gebucht“ markieren, damit Verlegungen gezielt gemeldet werden.

---

## Datenmodell (Entwurf)

| Objekt | Wichtige Felder | Zweck |
|---|---|---|
| **Verein** | Name, Liga, Heimstadion | Spielpläne und eigener Verein |
| **Stadion** | Name, Ort, Koordinaten, Verein(e) | Ziel der Reise, Basis für den Reisecheck |
| **Spiel** | Heim, Gast, Stadion, Wettbewerb, Datum, Anstoß, Stand (`offen` / `fix`), zuletzt geändert | Grundlage für Suche und Wächter |
| **Spieländerung** | Spiel, Art (`neu`, `fix`, `verlegt`), alter Wert, neuer Wert, erkannt am, gesehen am | Änderungsliste des Wächters, später Quelle für Benachrichtigungen |
| **Besuch** | Stadion, Datum, Spiel (optional), Quelle des Imports | persönliche Historie |
| **Abfahrtsort** | Name, Adresse, Koordinaten | Start für Kilometer und Fahrzeit |
| **Reisefenster** | Beginn, Ende, Abfahrtsort(e) | Rahmen der Spielsuche |
| **Eigener Spielplan** | Verweis auf Spiele des eigenen Vereins | blockierte Tage |

Gewichtung in der Spielsuche: Ein neues Stadion zählt am meisten, ein schon besuchtes weniger. Die Reisezeit drückt den Wert, je länger sie ist. Die genaue Formel wird beim Bauen festgelegt und soll einstellbar sein.

---

## Datenquellen

Die Spielpläne sind der schwierigste Teil. Geplanter Umfang für den Start: **deutscher Profifußball, 1. bis 3. Liga**. Regionalligen und Nachbarländer sollen später folgen.

| Bereich | Mögliche Quelle | Einschätzung |
|---|---|---|
| 1.–3. Liga | offene Fußball-Datenschnittstellen | gut verfügbar |
| Regionalligen | Verbandsseiten, fussball.de | dünner, Terminierungen oft kurzfristig |
| Ausland | je Land unterschiedlich | später prüfen |

Für jede Quelle wird vor dem Einbau geprüft, ob ihre Nutzungsbedingungen den automatischen Abruf erlauben.

Für Kilometer und Fahrzeit braucht es einen Routing-Dienst. Für eine selbst betriebene App bietet sich ein selbst gehosteter Dienst auf Basis von OpenStreetMap an. Die Entscheidung steht noch aus.

---

## Installation

> Folgt, sobald der Technik-Stack steht.

Geplant ist ein Betrieb mit möglichst wenig Aufwand auf dem eigenen Server, zum Beispiel per Docker Compose:

```bash
# Platzhalter, noch nicht lauffähig
git clone https://github.com/Burgerlein/Groundhopper.git
cd Groundhopper
docker compose up -d
```

Einzustellen sind dann voraussichtlich die Abfahrtsorte, die beobachteten Ligen, die Zeiten für den Terminierungs-Wächter und der Zugang zum Routing-Dienst.

---

## Offene Punkte

- [ ] Technik-Stack (Backend, Frontend, Datenbank)
- [ ] Datenquellen für Spielpläne festlegen und Nutzungsbedingungen prüfen
- [ ] Umfang der Ligen bestätigen (Start: 1.–3. Liga)
- [ ] Routing-Dienst für Kilometer und Fahrzeit
- [ ] Import-Formate für Stadien und Besuche (CSV-Spalten, unterstützte Apps)
- [ ] Formel für die Gewichtung
- [ ] Kanal für aktive Benachrichtigungen
- [ ] Sprache der README (Deutsch, Englisch oder beides)

Diskussion und Planung laufen in den [GitHub-Issues](https://github.com/Burgerlein/Groundhopper/issues).

---

## Lizenz

[MIT](LICENSE)
