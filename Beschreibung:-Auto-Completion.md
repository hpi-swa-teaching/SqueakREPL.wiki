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
