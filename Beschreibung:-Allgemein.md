# Allgemein

## Starten der REPL
1. Importieren der Quelltexte in die einzelnen Pakete mittels _Monticello_
2. Anpassen der Einstellung `Tools > Preferences > readDocumentAtStartup` auf _not enabled_
3. Ausführen der folgenden Quelltext-Fragmente innerhalb des _Workspace_ 
    
    ```squeak
    Installer ss project: 'Logging'; install: 'ProcessSpecific'; install: 'Logging'; install: 'SimpleLog'.
    SLLog useGlobalLog: true.
    SLLog useTranscript: true.
    ToolSet default: CommandLineToolSet
    ```

4. Eingeben der folgenden Befehle auf der Kommandozeile

    ```
    /Applications/SWT2015.app/Contents/MacOS/Squeak -headless /Applications/SWT2015.app/Contents/Resources/SWT2015.image -repl
    telnet 127.0.0.1 8080
    ```