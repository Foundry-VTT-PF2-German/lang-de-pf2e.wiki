Um die Übersetzung von Archetypen (in journals.json) zu erstellen, haben wir ein kleines Hilfsskript, welches das Zusammenkopieren der Talente übernimmt. Bevor dies genutzt werden kann, muss
1. Node.js installiert werden (https://nodejs.org/)
2. Alle Talente in der feats.json bereits übersetzt sein
3. Das Addon zur Übersetzung gemeinsam mit dem PF2e-System in den üblichen Foundry-Verzeichnissen sein

Das Skript kann via `npm run archetype-journal "Zombie Dedication"` aufgerufen werden. Hierbei muss lediglich "Zombie Dedication" durch den englischen Namen des passenden Zugangstalents ersetzt werden. Dabei müssen die Anführungszeichen beibehalten werden. Das Skript gibt die Ausgabe direkt in der Konsole aus, woraufhin diese in Crowdin kopiert werden kann. Falls man es bevorzugt, kann man die Ausgabe auch als Textdatei erstellen: `npm run archetype-journal "Zombie Dedication" > zombie.txt`.

Der Text beinhaltet NICHT den Einleitungstext des Archetypen. Weitere Talente und eventuelle Sonderregeln fehlen ebenfalls. Diese müssen abschließend noch manuell eingetragen werden. Es werden NUR die Talente vorbereitet und in korrekter Reihenfolge (Primär nach Level, sekundär alphabetisch) dargestellt. Teilt sich der Archetyp ein Talent mit anderen Klassen oder Archetypen, wird es nicht dargestellt. Das ist in den meisten Fällen auch beabsichtigt, da dies unter Weitere Talente eingetragen wird. Daher sollte abschließend noch einmal überprüft werden, ob die korrekten Talente eingetragen wurden.
