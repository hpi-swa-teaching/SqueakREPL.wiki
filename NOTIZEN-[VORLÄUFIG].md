# REPLOCompletion
Mit [dem aktuellen Push](https://github.com/HPI-SWA-Teaching/SWT15-Project-13/commit/ba5a511f865d78d0e10431a2c243a70c356de173) funktioniert nun das Backend der Auto-Completion.

Zur Verfügung steht die Klasse ```REPLOCompletion```. Diese beinhaltet eine ```complete:```-Message, welche eine Liste mit Vorschlägen zurückgibt:

```smalltalk
x := REPLOCompletion new.
x complete: 'REPL'.
```
gibt folgendes zurück:
```
an OrderedCollection(#REPLOCompletion #REPLEvaluator #REPLShortcut #REPLEvaluatorTest #REPLTemporaryClass #REPLCoreParser #REPLCoreCompiler #REPL #'REPL-Core' #'REPL-Tests' #REPLArgument #REPLEvaluationNotificationReceiver #REPLInterface #REPLParser #REPLParserTest #REPLServer #REPLTest)
```

```complete:``` nimmt als Parameter sowohl Strings als auch Symbole an. Wenn der Parameter mit einem **Großbuchstaben** beginnt, dann wird nach **Klassen** gesucht. In allen anderen Fällen wird nach **Nachrichten** gesucht.

# REPLParser

# Verantwortlichkeiten
* Erkennung, ob ein beliebiger Ausdruck abgeschlossen sein könnte
* Erkennung, ob ein beliebiger Ausdruck _shortcuts_ enthalten könnte

# Entscheidungen
* Erkennung der Abgeschlossenheit eines Ausdrucks
    * Unzählige Stunden, in denen ich versucht habe, die Abgeschlossenheit eines Ausdrucks mittels der Manipulation von `String`-Objekten zu erkennen, waren vergebens
    * Auch die Mustererkennung über reguläre Ausdrücke (`RxParser`) schlug fehl, da wahrlich nicht alle Sonderfälle berücksichtigt werden können und jede Suche auf gierige Art und Weise erfolgt
    * Die Lösung war die Klasse `Scanner` des _kernels_ von _Squeak_, welche die Methode `typedScanTokens:` zur lexikalischen Analyse bietet
    * Zudem wurden bei der Implementierung zahlreiche, effiziente Verfahren wie etwa `inject:into:`, `copyReplaceTokens:`, `asBag`, `keysAndValuesDo:` und `occurrencesOf:` ausgenutzt
* Erkennung der Nutzung von _shortcuts_ innerhalb eines Ausdrucks
    * Die Vorgehensweise ähnelt der obigen Beschreibung zur Erkennung der Abgeschlossenheit, wobei wiederum sehr elegant mittels `inject:into:`, `subStrings:`, `asSet` gearbeitet wurde

# Anwendungen
* Erkennung, ob ein `aString` abgeschlossen sein könnte
```squeak
REPLParser new isCompletedExpression: aString
```
* Erkennung, ob ein `aString` _shortcuts_ enthalten könnte
```squeak
REPLParser new makesUseOfShortcuts: aString
```

# REPLShortcut
# Shortcuts

=> [Shortcut-Liste](#shortcut-liste)

## Allgemeines

Shortcuts sind überall dort verfügbar, wo Code mittels des ```REPLEvaluator```s ausgeführt werden, sprich mittels der ```evaluate:```-Message oder im REPLWorkspace (aktuell noch testweise).

## [Wissenssammlung] Anlegen einer Klasse

```smalltalk
Object
	subclass: #MyTestClass
	instanceVariableNames: ''
	classVariableNames:  ''
	poolDictionaries: ''  
	category: 'tests'.
``` 

## [Wissenssammlung] Veränderung einer Klasse/Methode

Zum Verändern muss einfach noch einmal der Anlege-Code mit der veränderten Definition angelegt werden.

Klasseninformationen abfragen:
```smalltalk
MyTestClass superclass
MyTestClass allInstVarNames
MyTestClass allClassVarNames
MyTestClass category
```

Diese können dann beim Ändern mit übergeben bzw. verlängert werden.

## [Wissenssammlung] Anlegen einer Methode

```smalltalk
code := 'sq: x
    ^ x*x.'.
SomeRandomClass compile: code.
```

## [Wissenssammlung] Neuer Shortcut

Gewünschter Shortcut:
```#sq n:2``` oder ```#sq!2```

Einzufügende Methode in ```REPLShortcuts```
```smalltalk
sq: aContext n: aNumber
    ^aNumber * aNumber.
```

Bei Shortcuts mit einem Parameter wird automatisch die Kurzschreibweise (```!```) gemapped. Dazu muss der Parameter allerdings ```n:``` heißen.

## Shortcut-Liste

* _TODO_



# Verantwortlichkeiten
* ...

# Entscheidungen
* ...

# Anwendungen
* ...
```squeak
...
```

1. Importieren der Quelltexte mittels _Monticello_
2. Anpassung der Einstellungen unter `Tools > Preferences > readDocumentAtStartup > not enabled` 
3. Ausführung der folgenden Befehle innerhalb des _Workspace_
```squeak
Installer ss project: 'Logging'; install: 'ProcessSpecific'; install: 'Logging'; install: 'SimpleLog'.
SLLog useGlobalLog: true.
SLLog useTranscript: true.
ToolSet default: CommandLineToolSet.
```
4. Ausführung der folgenden Befehle innerhalb des _Terminal_
4. Eingeben der folgenden Befehle auf der Kommandozeile
```bash
/Applications/SWT2015.app/Contents/MacOS/Squeak -headless /Applications/SWT2015.app/Contents/Resources/SWT2015.image -repl
telnet 127.0.0.1 8080
```


Tests nach grobkörnigem Refaktorisieren.
Tests pro Mini-Feature.
Jeder schreibt Tests für die eigenen Quelltexte.
Unterstützung kann jederzeit angefordert werden!

Refactoring
Kleinigkeiten von Robin, lokale Variablen, Debugging über shorcuts,