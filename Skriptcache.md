Wie bereits in der README des Projekts erwähnt, gibt es seit Firefox 8.0 eine Art Skriptcache. Dies führt dazu, dass Änderungen von Skripten (Konfiguration/Texte usw.) nach einem "normalen" Neustart nicht aktiv werden.

Es gibt folgende Methoden, um den Skriptcache zu löschen:

* Aufruf des Firefox mit einer speziellen Verknüpfung: `"C:\Programme\Mozilla Firefox\firefox.exe" -purgecaches`
* Einsatz von Skripten:
 * https://github.com/ardiman/userChrome.js/tree/master/addrestartbutton
 * https://github.com/ardiman/userChrome.js/tree/master/restartfirefox
 * https://github.com/ardiman/userChrome.js/tree/master/restartfirefoxbutton
* Der lange Weg:
 * Skript anpassen
 * Die Erweiterung userChromeJS deaktivieren
 * Firefox neu starten
 * Die Erweiterung userChromeJS aktivieren
 * Firefox neu starten