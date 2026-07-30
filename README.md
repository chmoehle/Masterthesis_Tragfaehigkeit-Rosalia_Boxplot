# Tragfähigkeitsmessungen – Rosalia

Dieses Repository enthält ein Python-Skript zur automatisierten Auswertung und Darstellung der Ergebnisse der durchgeführten Tragfähigkeitsmessungen aus dem Forschungsprojekt **RETForst**.

Das Skript wurde im Rahmen meiner Masterarbeit an der Universität für Bodenkultur Wien (BOKU) entwickelt. Ziel war es, die Ergebnisse der dynamischen Lastplattendruckversuche (Evd) reproduzierbar auszuwerten und Unterschiede zwischen Materialien, Messzeitpunkten sowie Fahrspur und Mittelspur grafisch darzustellen.

Ich bin kein Softwareentwickler oder Informatiker, sondern habe das Skript als Hilfsmittel für meine wissenschaftliche Arbeit erstellt. Die Programmierung erfolgte mit Unterstützung von **ChatGPT (OpenAI)**. Dabei habe ich die fachlichen Anforderungen, Berechnungsmethoden und die gewünschte Darstellung der Ergebnisse definiert sowie die einzelnen Funktionen getestet, überprüft und schrittweise angepasst.

Das Repository dient der transparenten und reproduzierbaren Auswertung der Messdaten und soll Interessierten als Beispiel oder Grundlage für ähnliche wissenschaftliche Anwendungen dienen.

---

# Funktionen

Das Skript ermöglicht:

- Einlesen von Tragfähigkeitsmessungen aus einer Excel-Datei
- Automatische Zuordnung nach Material, Messzeitpunkt und Spur
- Unterscheidung zwischen Fahrspur und Mittelspur
- Erstellung horizontaler Boxplots
- Vergleich aller Messzeitpunkte in einer gemeinsamen Darstellung
- Kennzeichnung des empfohlenen Mindestwertes der Tragfähigkeit
- Berechnung umfangreicher deskriptiver Statistiken
- Export der Statistik nach Excel
- Automatische Speicherung der Abbildung im PNG-Format

Berechnet werden unter anderem:

- Stichprobengröße (N)
- Mittelwert
- Median
- Standardabweichung
- Minimum
- 1. Quartil (Q1)
- 3. Quartil (Q3)
- Maximum

---

# Systemvoraussetzungen

Das Skript wurde unter folgender Umgebung entwickelt und getestet:

- Python 3.14

Verwendete Bibliotheken:

- pandas
- numpy
- matplotlib
- seaborn
- openpyxl

Installation:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

Alternativ können die Abhängigkeiten über eine `requirements.txt` installiert werden:

```bash
pip install -r requirements.txt
```

---

# Eingabedaten

Das Skript erwartet die Excel-Datei

```
25 1021 Daten Christian.xlsx
```

Tabellenblatt:

```
Lastplatte
```

Benötigt werden:

- Messbezeichnung
- Evd-Wert
- Kennzeichnung von Material
- Messzeitpunkt
- Messstelle

Die Messbezeichnungen werden automatisch ausgewertet, um Material, Messzeitpunkt sowie Fahrspur und Mittelspur zu erkennen.

---

# Ausgaben

Das Skript erzeugt automatisch:

- **Vergleich_alle_Zeitpunkte_horizontal.png**
  - gemeinsamer Vergleich aller Tragfähigkeitsmessungen

- **Deskriptive_Statistik.xlsx**
  - vollständige deskriptive Statistik der Tragfähigkeitsmessungen

Alle Ausgabedateien werden automatisch im Ordner

```
Tragfähigkeit
```

gespeichert.

---

# Darstellung

Die erzeugte Abbildung zeigt:

- horizontale Boxplots der Tragfähigkeitsmessungen (Evd)
- getrennte Darstellung von Fahrspur und Mittelspur
- Vergleich der Materialien Referenz, Granit und Kalkmarmor
- Vergleich aller Messzeitpunkte
- Kennzeichnung des empfohlenen Mindestwertes von **40 MN·m⁻²**
- einheitliche Farbgebung für alle Materialien

Dadurch lassen sich Unterschiede zwischen Materialien, Messzeitpunkten und Spuren unmittelbar vergleichen.

---

# Beispielausgabe

<img width="1977" height="1683" alt="Vergleich_alle_Zeitpunkte_horizontal" src="https://github.com/user-attachments/assets/b55a53d0-73cb-4fea-9707-4ca9cc7eeb1a" />


*Abbildung 1: Horizontale Boxplots der Tragfähigkeitsmessungen (Evd) für die untersuchten Materialien und Messzeitpunkte. Die Darstellung ermöglicht einen direkten Vergleich zwischen Fahrspur und Mittelspur sowie die Bewertung anhand des empfohlenen Mindestwertes der Tragfähigkeit.*

---

# Hintergrund

Das Skript entstand ausschließlich als Werkzeug zur Auswertung der im Rahmen meiner Masterarbeit erhobenen Tragfähigkeitsmessungen.

Der Schwerpunkt lag auf einer nachvollziehbaren und reproduzierbaren Analyse der dynamischen Tragfähigkeit verschiedener ungebundener Wegebaumaterialien und nicht auf der Entwicklung einer allgemein nutzbaren Software.

Sollten Fehler oder Verbesserungsvorschläge auffallen, freue ich mich über entsprechende Hinweise oder Beiträge.

---

# Lizenz

Dieses Projekt wird zu wissenschaftlichen Zwecken veröffentlicht.

Die Nutzung, Anpassung und Weiterentwicklung des Skripts sind unter Angabe der ursprünglichen Quelle willkommen.
