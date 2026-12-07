# Subhack.net · Am Rande des Hub

Ein eigenständiges, offline spielbares Terminal-Rätsel von PB Labs. Drei Fälle im fiktiven Nachtarchiv: Spuren lesen, widersprüchliche Angaben einordnen und gezielt entscheiden. Es ist kein Port und enthält weder Dateien noch Grafiken aus Hacknet.

Öffne `index.html`. Auf dem Handy lassen sich Akten und Antworten antippen. Im Terminal gibt es unter anderem `hilfe`, `spur legende` und `status`. Im Dossier unter **Cheatmodus / Werkstatt** kannst du Lösungen anzeigen oder Fälle überspringen. Der Spielstand liegt nur in diesem Browser.

Die Oberfläche führt ausschließlich feste Spielbefehle aus. Sie hat kein Backend, keinen Netzwerkzugriff für Befehle und wertet die Eingabe nicht als Code aus. Auf GitHub Pages genügt ein statisches Deployment aus dem Stammverzeichnis.

## Der REA-Beleg hinter Fall 1

Für das Nachtarchiv gibt es einen eigenen synthetischen SQLite-Snapshot unter `entwicklungsbeleg/`. [REA](https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md) (hier `rea-agents 7.0.0`) hat die Tabelle `verdrahtung` lesend ausgewertet. Der mitgelieferte Auszug enthält die Datensätze und den SHA-256 der Quelldatei. Der Hinweis im Spiel beruht auf diesem Auszug. REA analysiert hier ausschließlich die selbst erstellte Spielwelt; im Browser wird REA nicht installiert oder ausgeführt.
