# Command Line Interface

Das Command Line Interface (CLI) übersetzt (cross-platform) zwischen der Squeak-VM und den [Standard-Datenströmen](http://de.wikipedia.org/wiki/Standard-Datenstr%C3%B6me).

## Infos / Referenzen

Die User Experience lehnt sich an die interaktive Python Shell an.

Es gibt einen Emulator dieser Shell in pure Python, der ggf. interessante Konstrukte enthält (das [Code-Modul](https://github.com/enthought/Python-2.7.3/blob/master/Lib/code.py)).

Für die Erweiterung eines strengen Read-Eval-Print-Loops zu einer interaktiven Shell, reicht es nicht, nur zeilenweise zu parsen. Es muss zu jedem Zeitpunkt etwa ein Druck der Pfeiltaste oder `<Tab>` erkannt werden.

Unter Linux werden zusätzliche Informationen, wie etwa die Cursor-Position, über [ANSI-Escape-Codes](http://en.wikipedia.org/wiki/ANSI_escape_code) kommuniziert. Windows hat eigene Implementierungen, die wir berücksichtigen müssen.

Die Linux-Kontrollsequenzen sind [hier](http://man7.org/linux/man-pages/man4/console_codes.4.html) dokumentiert.

## Features

- Zeilenweises Parsing
- Mehrzeilige Ausdrücke
- Tab-Completion
- History