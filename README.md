# Ruhepunkt – Angsttagebuch

Ein ruhiges, aufgeräumtes Angsttagebuch für den Browser. Halte Momente mit Angstzuständen fest, erkenne Muster und finde heraus, was dir hilft.

Die App besteht aus **einer einzigen HTML-Datei**. Sie braucht keine Installation, keinen Server und keine Internetverbindung. Alle Daten bleiben **ausschließlich auf deinem Gerät**.

> **Hinweis:** Dieses Tagebuch ersetzt keine ärztliche oder psychotherapeutische Behandlung – es kann sie aber gut begleiten.

---

## Funktionen

### Neuer Eintrag
Aufgebaut nach dem Prinzip eines Angstprotokolls aus der kognitiven Verhaltenstherapie (KVT): Angst zeigt sich im **Körper**, in den **Gedanken** und im **Verhalten**.

1. **Der Moment**
   - Datum & Uhrzeit (wird automatisch vorausgefüllt)
   - Ort (optional)
   - **Stärke der Angst** von 1 bis 10 (Dropdown mit Farbbalken)
   - **Situation** – was ist passiert?
   - **Dauer der Belastung** in Minuten, Stunden oder Tagen
2. **Was hast du bemerkt?**
   - Körperliche Symptome (z. B. Herzrasen, Atemnot, Schwindel)
   - Gefühle (z. B. Panik, Sorge, Scham)
   - Automatische Gedanken
   - Mögliche Auslöser (mehrere auswählbar)
   - Reaktion (ausgehalten, verlassen, vermieden, Sicherheitsverhalten …)
3. **Lösung & Bewältigung**
   - Passende Vorschläge, die sich nach Stärke, Symptomen und Reaktion richten
   - Genutzte Bewältigungsstrategien
   - Hilfreicher, realistischer Gedanke (mit Leitfragen)
   - Stärke danach – um zu sehen, was wirkt
   - Notizen und Erkenntnisse

### Einträge
Alle Einträge durchsuchen, sortieren, bearbeiten und löschen.

### Übersicht
- Anzahl der Einträge, Durchschnittsstärke, Einträge der letzten 7 Tage
- Verlauf der letzten 20 Einträge (vorher / nachher)
- Häufigste Symptome und Auslöser
- Welche Strategien die Angst im Durchschnitt am stärksten senken

### Kalender
- Zeitraum wählbar: **Monat**, **6 Monate** oder **Jahr**, mit Pfeilen zurückblättern
- Kennzahlen: Einträge (mit Vergleich zum vorherigen Zeitraum), Tage mit Angst, Ø Stärke, höchste Stärke, Ø Rückgang
- Balkendiagramm: Einträge pro Woche bzw. pro Monat
- Kalender mit markierten Tagen – die Farbe zeigt die höchste Stärke des Tages
- Antippen eines Tages zeigt die Einträge dieses Tages

### Akut-Hilfe
- Geführte Atemübung (4 Sek. ein · 2 Sek. halten · 6 Sek. aus)
- 5-4-3-2-1-Erdungsübung
- Beruhigende Sätze
- Krisennummern (Deutschland): Telefonseelsorge 0800 111 0 111 / 0800 111 0 222, Ärztlicher Bereitschaftsdienst 116 117, Notruf 112

---

## Nutzung

1. `index.html` herunterladen.
2. Per Doppelklick im Browser öffnen (Chrome, Firefox, Safari, Edge).
3. Loslegen.

Alternativ lässt sich die App über **GitHub Pages** bereitstellen: Im Repository unter *Settings → Pages* den Branch `main` als Quelle wählen. Die App ist dann unter `https://<benutzername>.github.io/<repository>/` erreichbar. Auch dann werden die Daten nur im Browser des jeweiligen Geräts gespeichert – nicht auf GitHub.

---

## Datenspeicherung & Datenschutz

- Einträge werden automatisch im **localStorage** des Browsers gespeichert.
- Es werden **keine Daten** an einen Server oder Dritte übertragen. Die App lädt keine externen Skripte, Schriften oder Tracker.
- Die Daten gelten nur für diesen Browser auf diesem Gerät. Wenn du die Browserdaten löschst, sind auch die Einträge weg.

### Sichern und Wiederherstellen

| Button | Funktion |
|---|---|
| **Daten lokal sichern** | Speichert alle Einträge als JSON-Datei (`angsttagebuch-JJJJ-MM-TT.json`) |
| **Daten laden** | Lädt eine gesicherte JSON-Datei. Bereits vorhandene Einträge werden nicht doppelt übernommen. |
| **Als CSV exportieren (Excel)** | Tabelle zum Öffnen in Excel oder Numbers, z. B. für die Therapie |

**Tipp:** Sichere deine Daten regelmäßig. Über „Daten laden“ kannst du sie auch auf ein anderes Gerät übertragen.

### Datenformat (JSON)

```json
{
  "app": "Ruhepunkt",
  "version": 1,
  "exportiert": "2026-12-04T09:44:00.000Z",
  "eintraege": [
    {
      "id": "…",
      "zeitpunkt": "2026-12-04T09:44",
      "ort": "U-Bahn",
      "staerke": 8,
      "situation": "Volle U-Bahn auf dem Weg zur Arbeit",
      "dauer": { "wert": 25, "einheit": "Minuten" },
      "symptome": ["Herzrasen"],
      "gefuehle": ["Panik"],
      "gedanken": "Ich komme hier nicht raus.",
      "verhalten": "Situation ausgehalten",
      "ausloeser": ["Menschenmenge / soziale Situation"],
      "strategien": ["Atemübung"],
      "alternativerGedanke": "Das ist Angst, keine Gefahr.",
      "staerkeDanach": 4,
      "notiz": "",
      "geaendert": "2026-12-04T09:50:00.000Z"
    }
  ]
}
```

---

## Technik

- Reines HTML, CSS und JavaScript, ohne Frameworks und ohne Build-Schritt
- Heller und dunkler Modus (folgt der Systemeinstellung)
- Für Desktop und Smartphone geeignet

---

## Hintergrund

Der Aufbau der Eingabe orientiert sich an gängigen Vorlagen für Angsttagebücher und Gedankenprotokolle, u. a.:

- [KKH – Angstprotokoll (PDF)](https://www.kkh.de/content/dam/kkh/dokumente/flyer-broschueren/angststoerungen-angstprotokoll.pdf)
- [NHS – Thought record](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/thought-record)
- [Psychology Tools – Anxiety Self-Monitoring Record](https://www.psychologytools.com/resource/anxiety-self-monitoring-record)
- [positivepsychology.com – Gedankentagebuch in der KVT](https://positivepsychology.com/de/gedankentagebuch/)
