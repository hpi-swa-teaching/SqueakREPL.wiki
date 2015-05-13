# Organisatorisches
* Kundengespräch (15:15 Uhr; Kommunikationszone des Fachgebiets Software-Architekturen)
* Gruppengespräch (15:45 Uhr; Grafikraum)

# Fachliches

## Kundengespräch
* Vorstellung der ersten lauffähigen Version der REPL-Anwendung
   * Alle Funktionen, die vorgestellt wurden, liefen
* Erfassung der positiven wie auch negativen Kritik des Kunden
   * Kunde war völlig zufrieden
* Priorisierung der Wünsche des Kunden für die nächste Veröffentlichung
   * Keine zusätzlichen Anforderungen an die erste Veröffentlichung

## Gruppengespräch

### Formeller Abschnitt
* Aufstellung der hinzuzufügenden Funktionen für die nächste Veröffentlichung (Version 1.0)
   * Der Benutzer kann beliebe Ausdrücke in Smalltalk in die REPL eingeben
   * Der Benutzer erhält bei einer unvollständigen Eingabe die Möglichkeit, weitere Inhalte einzugeben
   * Der Benutzer erhält bei einer vollständigen, korrekten Eingabe ein evaluiertes Ergebnis
   * Der Benutzer erhält bei einer vollständigen, inkorrekten Eingabe eine aussagekräftige Fehlermeldung
   * Der Zustand der Variablen wird für eine Sitzung dauerhaft gespeichert
   * Die REPL kann von der Kommandozeile aus getestet werden
* Funktionen, die für die nächste Version (Version 2.0)
   * Der Benutzer erhält durch Drücken der Tabulatortaste diverse Vorschläge bezüglich seiner Eingabe
   * Der Benutzer kann mit der Eingabe eines Sonderzeichens und darauffolgenden Befehlen zahlreiche ergänzenden Funktionen des Systems nutzen ($help)
   * Der Benutzer kann mit einer neuen Syntax weitere Klassen und Methoden definieren
* Zuteilung der Arbeitspakete für die einzelnen Funktionen
   * Lennard: Wandelt Arbeitspakete in Issues um, sodass sich jeder selbst zuweisen kann
* Festhaltung der Punkte, die in der ersten Iteration gut wie auch schlecht abgelaufen sind, um diese in der nächsten Iteration direkt verbessern zu können
   * Gut
      * Zahlreiche Funktionen wurden geschafft
      * Selbstzuweisung lief hervorragend
      * Exzellente Themenwahl mit REPL
      * Großartige Zusammenarbeit
   * Schlecht
      * Das Kommunikationsmittel ist nicht zweckdienlich => Einrichtung von Slack (Tobias)
      * Morgen auf GitHub läuft nicht wirklich => Schreiben eines Python-Skripts (Daniel)
      * Beteiligung auf der Kommunikationsplattform ist unzureichend => Wird sich mit Slack ändern
* Zuteilung der Aufgaben, welche die Zusammenstellung der Anforderungen von Seiten des Kunden betreffen
   * Erledige ich, Tobias

### Informeller Abschnitt
* Klärung technischer Fragestellungen
* Optimierung der bisherigen Architektur der REPL-Anwendung