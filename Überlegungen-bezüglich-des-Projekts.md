# Ansätze und Erkenntnisse
* Hintergründe verfolgen (Funktionsweise einer "Read–Eval–Print Loop (REPL)", Zugriff auf den Zustand von Objekten, die Autovervollständigung von Quelltexten und die Mechanismen zur Klassendefinition innerhalb von Squeak)
* Implementierungen sichten (http://rmod.lille.inria.fr/coral, Coral)
* Referenzen einsehen (Swt15_00c_ProjectTopics.pptx.pdf, Seite 19)


## Aufbau

![](http://i.imgur.com/yIPgFyn.jpg)

## Lennard

Ich habe es hinbekommen das Paket "CommandShell" bei mir zum laufen zu bekommen, jedoch bisher nur innerhalb von Squeak. Es geht das Tool zu starten im Terminal, aber er hat Probleme beim Verstehen von der Eingabetaste. Daher ist es dort also bisher nutzlos, aber wir könnten das fixen und dann auf Commandshell aufbauen, das scheint schon sehr gut zu funktionieren.

[Squeak Wiki Seite von CommandShell](http://wiki.squeak.org/squeak/1914)

Installation geht mit

`(Installer ss project: 'CommandShell') install: 'CommandShell-dtl.75'`

Falls ihr OSProcess noch nicht habt, das installiert ihr mit

`Gofer new squeaksource:'OSProcess'; package:'OSProcess';load.`

Das Paket brauchen wir alle sowieso wenn das anständig laufen soll am Ende.

![](http://puu.sh/hCbAj/3cee029d90.png)

Falls ihr das extern zum starten bekommen wollt einfach ein Script _repl.st_ mit 

`ExternalCommandShell start`

irgendwo abspeichern und dann im Squeakordner in die Konsole eingeben:

`./Squeak -headless /path/to/SWT2015.image /path/to/repl.st`

Das sieht dann so aus:

![](http://puu.sh/hCbY5/bb46a9fcff.png)


## Tobias
Arbeitsweise einer "Read–Eval–Print Loop (REPL)"
* http://en.wikipedia.org/wiki/Read–eval–print_loop

Argumente für Squeak auf der Kommandozeile
* http://www.squeakvm.org/unix/doc/squeak.html

Coral bietet im Grunde eine Möglichkeit zur interaktiven Auswertung von kleinen Skripten sowie eine Erweiterung zur textuellen Definition von Klassen und Methoden; der Quelltext des Pakets ist nach eingehender Sichtung nicht sonderlich groß und sorgfältig geschrieben, sodass er meines Erachtens eine gute Ausgangsbasis für unsere Entwicklung darstellt; die von Seiten unseres Kunden gewünschte Möglichkeit zur Erhaltung des Zustands über mehrere Eingaben hinweg ist offensichtlich nicht gegeben; zudem ist keine Autovervollständigung der Quelltexte integriert
* http://rmod.lille.inria.fr/coral/index.html

Objective-Smalltalk bietet eine Erweiterung der Syntax von Smalltalk, die über unsere Aufgabe hinausgeht; eine Implementierung für eine einfache Ergänzung derselbigen bezüglich der Definition von Klassen und Methoden bietet Coral ebenfalls; interessant ist hingegen die funktionstüchtige Implementierung einer "Read–Eval–Print Loop (REPL)", die für uns von zentraler Bedeutung ist
* http://objective.st

CommandLineToolSet scheint nicht viel mehr als eine hübsche Fehlerausgabe für die Kommandozeile zu sein
* https://github.com/squeak-smalltalk/squeak-ci/blob/master/CommandLineToolSet.st

Auf der nachstehenden Seite finden sich zahlreiche Kommentare über diverse Pakete bezüglich einer "Read–Eval–Print Loop (REPL)" für Squeak
* http://stackoverflow.com/questions/3067563/using-squeak-from-a-shell