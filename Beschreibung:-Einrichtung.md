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