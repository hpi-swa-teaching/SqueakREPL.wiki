# Shortcuts

=> [Shortcut-Liste](#shortcut-liste)

## Allgemeines

Shortcuts sind überall dort verfügbar, wo Code mittels des ```REPLEvaluator```s ausgeführt werden, sprich mittels der ```evaluate:```-Message oder im REPLWorkspace (aktuell noch testweise).

## [Wissenssammlung] Anlegen einer Klasse

```Object subclass: #NAME ...``` 

(siehe Klassen-Definition im Browser)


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