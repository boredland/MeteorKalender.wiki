# New easy guide:

**Generating the documentation:**
meteor meteor-jsdoc build

**Starting the doc server on localhost:3333**
meteor meteor-jsdoc start

**Stopping the doc server on localhost:3333*
meteor meteor-jsdoc stop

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