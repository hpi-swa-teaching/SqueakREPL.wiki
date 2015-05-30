# Konventionen
Um einen unkomplizierten, nachvollziehbaren wie auch anschaulichen Quelltext der Anwendung zu gewährleisten, setzen wir sämtliche Richtlinien des [_Smalltalk With Style_](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCIQFjAA&url=http%3A%2F%2Fsdmeta.gforge.inria.fr%2FFreeBooks%2FWithStyle%2FSmalltalkWithStyle.pdf&ei=-2FYVYaAAqKvygO8j4HoAg&usg=AFQjCNEX36OoExNDlm8r43szMNKZKu3AUw&bvm=bv.93564037,d.bGQ) genannten Werks um.
# Werkzeuge
* Formatierung sämtlicher Klassen
```squeak
(Smalltalk allClasses
	select: [ :eachClass | #(#'BaselineOfREPL' #'REPL-Core' #'REPL-Tests') includes: eachClass category ])
	do: [ :eachClass | eachClass reformatAll ]
```