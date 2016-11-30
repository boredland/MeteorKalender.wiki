#
**Anleitung**

JSDoc ist eine hilfreiche Erweiterung um unseren Code besser verstehen zu können.
Durch JSDoc wird unser Code übersichtlicher und leichter zu verstehen sein.

JSDoc wandelt eine Example.js Datei in ein HTML Datei um, diese kann dann per Browser aufgerufen werden, um eine detaillierte und übersichtliche Ansicht von unserem Code anzuzeigen.
#
**How to Install JSDoc**

Habe eine bessere Methode zum installieren gefunden, dann braucht man keine eigenständige Instanz von Nodejs:
`meteor npm install -g meteor-jsdoc`


1. Man braucht erst einmal Node.js, falls man dies nicht hat, https://nodejs.org
2. JSDoc von https://github.com/jsdoc3/jsdoc als ZIP herunterladen und entpacken
3. UNIX/Linux Systeme: Terminal öffnen -> cd <JSDoc Ordner> -> sudo npm install —save -g -> Fertig
Windows System: ?

Jetzt wurde JSDoc global auf dem Rechner installiert und kann im Terminal bzw. Webstorm durch die Eingabe von <jsdoc Example.js> aufgerufen werden um die Datei zu kompilieren.

##
**Was muss dokumentiert werden**

namespaces, classes, methods, method parameters, etc.

##
**Wie dokumentiere ich richtig**

Nachdem man eine Funktion erstellt hat wie zb.

var addNumbers = function (number1, number2) {
  return number1 + number2
};

muss man oberhalb der Funktion ein /** einfügen und dann einfach nur Enter drücken, den Rest füllt meistens schon Webstrom aus.
Diese würde dann so aussehen

/**
*
* @param number1
* @param number2
* @returns {*}
*/

Diese kann man detaillierter dokumentieren wie zb.

/**
* das hier ist eine Additions Funktion von Zwei numbers
* @param number1
* @param number2
* @returns {*}
*/

var addNumbers = function (number1, number2) {
return number1 + number2};


Es hat zwar die Parameter automatisch übernommen aber bei return/Ausgabewert hat er ein {*} eingefügt, diese muss natürlich umgeändert werden, in unserem fall wäre hier ein {number} die richtige Lösung.

Webstrom kann auch diese manuelle Verbesserung und automatisch erledigen.
Windows: Shift + Ctrl + A
Mac: Shift + CMD + A

Es wird jetzt ein Fenster aufgerufen, hier geben wir „Fix doc document“ ein, drücken Enter und Webstrom erledigt den Rest, trotzdem sollte man nochmal nachschauen ob Webstrom alles richtig übernommen hat.

#
**Datei Kompilieren**

Um eine Datei zu Kompilieren müssen wir den Terminal öffnen der sich unten links in Webstrom befindet. Wir stellen sicher das wir in dem Ordner sind, wo unsere Example.js Datei ist.
Nun geben wir „jsdoc Example.js“ ein.
Es wird ein Ordner „Out“ erstellt worin sich dann die kompilierte Datei „index.html“ befindet.