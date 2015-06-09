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