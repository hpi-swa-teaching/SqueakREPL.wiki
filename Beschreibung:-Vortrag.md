# Anforderungen an das Softwaresystem

- User Stories von Robin
- Requirement Traceability (Mapping User Story <=> Code)
- nicht-funktionale Anforderungen
	- Geschwindigkeit (Einrichten/Bedienen)
	- Plattformunabhängigkeit
	- einfache Erweiterbarkeit (Shortcuts etc.)
	- Mächtigkeit (keine Einschränkungen)
	- Smalltalk-Domäne

 Hierbei sollen die User Stories überblicksartig vorgestellt werden. Dabei
 sollte eine User Story exemplarisch für ein Requirements Tracing genutzt
 werden, d.h. wie wurde diese Anforderung im System (siehe Architektur und
 Funktionsweise) umgesetzt. Neben User Stories (als funktionale Anforderungen)
 möchten wir auch nicht-funktionale Anforderungen präsentiert bekommen.

# Architektur und Funktionsweise des Gesamtsystems

- Klassendiagramm
- Mapping Klassen <=> User Stories
- Sequenzdiagramme/Interaktionsdiagramm/Interaktionsfolge/Workflowdiagramm

 Dieser Teil ist ähnlich zu SWA, sollte aber im geringeren Umfang vorgestellt
 werden. Wie ist eure Architektur aufgebaut? Wie habt ihr dort Anforderungen
 integriert? Wie verhält sich euer System bei der Umsetzung einer Anforderung?
 Falls ihr bestehende Systeme verwendet, wie sind diese in eurer Architektur
 eingebunden? Mit Hilfe einer exemplarischen User Story lassen sich die Punkte
 gut erklären (also am Beispiel).

# zugrunde gelegter Entwicklungsprozess sowie vorgenommene Anpassungen

- Gleiche Teamzusammensetzung
-> Reflektion der letzten Gruppenarbeit
- Wertedefinition
- Werteprinzipien und Praktiken (gemäß XP)
- Kram gut mit Kunden vereinbar
- Probleme: Buffering/Betriebsystem IO/Kompatibilität/Parsen/Kompilieren
- wenig Code == elegante Lösung
- Small Releases
  - wöchentliche User-Stories => wöchentliche Releases
  - fachlich
- Einfaches Design

 Welchen Prozess habt ihr genutzt und wie wurde er angepasst? Wie gut war er
 mit den vorhandenen Systemen, Kunden und ggf. Originalentwicklern vereinbar?
 Wo gab es Probleme bei der Umsetzung und was habt ihr dabei gelernt?
   Dabei sollt ihr auf *zwei Praktiken* oder wichtige Thematiken des
 Entwicklungsprozesses eingehen. Eine dieser Themen haben wir euch schon
 zugeordnet, eine zweite könnt ihr frei wählen. Wir geben zu bedenken, dass,
 wenn alle als zweites Pair Programming oder Reverse Engineering wählen, die
 Vorträge doch etwas eintönig werden könnten.

# Konsequenzen der vorgenommenen Anpassungen (im System und im Prozess)

- NEIN
- Viel Zeit für Verstehen und Erforschung der eigenen Virtuellen Maschinenwelten
- Implementieren dann schnell => einfache Lösung, aber hoher "Forschungs"-Aufwand
- Diskutieren
  - über Architektur/Modularer Aufbau
  - über verwendete Komponenten
  - über Schnittstellen
  - HANA/Python-Schnittstelle (Bottleneck TELNET)
  - Debugging des Squeak-Images
  - Telnet RFC
- Austausch/Festhalten per GitHub-Wiki + Protokolle
- Squeak suckt => schwer zu debuggen/verstehen
  - schlechte Dokumentation(insbes. Primitiven/Compiler-Stuff)
- Werkzeuge
  - ```self halt.``` => Debugging
  - offene Aussprache + Reflektion

 Mussten größere Refactorings/Reengineerings durchgeführt werden? Wie viel
 Zeit habt ihr fürs Verstehen, Implementieren, Diskutieren etc. benötigt? Wie
 habt ihr Erfahrung und Wissen ausgetauscht? Wie leicht oder schwer war es mit
 dem bestehenden System zu arbeiten? Was waren die größten Probleme mit
 vorhandenen Altsystemen/Bibliotheken/Frameworks? Wie habt ihr Probleme gelöst
 (Werkzeuge, Vorgehensweisen, etc.)?

# Projektverlauf

- Zeitstrahl
- Debugging
- Shell
- wöchentliches Kundengespräch + formelle Sitzung
- individuelle zahlreiche Coding-Sessions nach XP Praktiken

 Skizziert uns den zeitlichen Verlauf des Projektes mit Hilfe eines
 Zeitstrahls. Wann wurden welche User Stories umgesetzt? Was wird als nächstes
 entwickelt? Wie integrierte sich das Projekt ins Studium?

# zusammenfassende Bewertung des Projekts

1.0

# Vortrag

- Folienmaster aus SWA
- Einleitung (Demo-Block)
  - Erzähler => "Ich möchte diese ganzen coolen Features"
  - werden nacheinander eingeblendet
- Inhalte in Englisch, Sprache auf Deutsch