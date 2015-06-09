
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