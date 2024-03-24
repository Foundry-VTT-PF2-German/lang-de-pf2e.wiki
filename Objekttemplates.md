**Abstammungsfähigkeiten, Klassenmerkmale und Talente**

* Voraussetzungen sind in einem separaten Datenfeld gepflegt, deshalb sind diese nicht in die Beschreibung zu übernehmen.
* Zugänge sind im Beschreibungstext zu pflegen und werden von der restlichen Beschreibung mittels `<hr />` separiert
* Beispiel für einen korrekt formatierten Eintrag  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/6bdddc18-2fa6-42d8-8998-bf38714e91f3)

**Archetypen**

- Für die Erstellung der Archetyp-Seiten Notizbüchern gibt es ein Coding, das bei Erstellung des Moduls die relevanten Talente zusammensucht und ergänzt. Aus diesem Grund sind bei der Übersetzung einer solchen Seite nur die allgemeine Beschreibung sowie die zusätzlichen Talente einzutragen.
- Den Abschluss eines Archetyp-Eintrags bildet der Name des Zugangs auf Englisch in <> (z.B. `<Acrobat Dedication>`). Dieser Ausdruck wird zur Laufzeit des Build-Scripts durch die Auflistung der Talente ersetzt.
- Der Ausdruck erlaubt es auch Talente auszuschließen (z.B. `<Kineticist Dedication;block:Extended Kinesis>`), wenn z.B. aufgrund Namensgleichheit ansonsten falsche Talente eingefügt werden.

**Ausrüstung**

* In der Gegenstandsbeschreibung enthaltener Fluff-Text wird mit übernommen
* Verwendung von horizontalen Linien bei Aktivierungsfähigkeiten
  * Ein `<hr />` wird gesetzt zwischen dem allgemeinen Text des Ausrüstungsgegenstands und den Aktivierungsfähigkeiten
  * Zwischen der Zeile mit der Angabe der Aktion zum Aktivieren eines Gegenstands und dem Aktivierungseffekt wird keine Linie eingefügt
  * Mehrere Aktivierungsfähigkeiten werden ebenfalls voneinander getrennt
  * Innerhalb einer Aktivierungsfähigkeit erfolgt keine weitere Trennung mittels horizontaler Linien
* Die Aktivierung mit Angabe der Aktionen und Kategorien ist immer in einem eigenen `<p>`-Block
* Sonderfähigkeiten, die z.B. klassenabhängig sind, werden mittels einer einspaltigen `<table>` separiert
* Herstellungsvoraussetzungen werden mittels `<hr />` separiert, sofern nicht zuvor bereits eine eindeutige Trennung durch eine Tabelle erfolgt ist
* Angaben zu Last, Händen etc. ist nicht in den Beschreibungstext einzufügen, da es hierfür separate Felder im Gegenstand gibt
* Bei Giften und anderen Leiden wird der Aktivieren-Block unter die Beschreibung verschoben, auch wenn dies im Original über der Beschreibung platziert wurde, also: Beschreibungstext, `<hr />`, Aktivieren-Block, weiter Parameter wie Rettungswurf etc. Weiterhin wird bei Leiden generell eine einheitliche Benennung verwendet, da sich diese in den Büchern teils unterscheidet:
  * Offset wird zu Verzögerung
  * Duration wird zu Maximale Wirkungsdauer
  * Stage wird zu Phase
* Beispiel eines korrekt übersetzten Ausrüstungsgegenstands  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/3f83dc8a-78d3-402a-96fe-4bac840179a4)

**Gottheiten**

Der Eintrag zu einem Gott folgt immer dem folgenden Muster
1. Titel (sofern vorhanden) in `<h3>`
2. Einflussbereiche
3. Gebote
4. Anathema
5. Ein kurzer Beschreibungstext zur Gottheit. Sofern eine Gottheit mehrfach abgedruckt ist (z.B. im Grundregelwerk, in Götter & Magie, in Zorn der Elemente, ...), dann wird immer der aktuellste Texteintrag verwendet, sofern dieser hinreichend kurz ist. Umfassende Beschreibungstexte wie z.B. die der Hauptgottheiten aus Götter & Magie werden ignoriert. Das PF2-System nutzt für die Beschreibungen der Götter hier teilweise Fluff-Text aus den Pathfinder 1-Büchern. Sofern im PF2-System kein passender Text vorliegt ist das auch für die deutsche Übersetzung erlaubt.
6. Der Text `<Anhängervorteile>`. Dieser wird zur Laufzeit des Build Scripts durch eine Auflistung der Anhängervorteile (z.B. Gewährte Zauber, Bevorzugte Waffe, ...) ersetzt
7. Die Beschreibung des Avatars, sofern vorhanden, mit Avatar in `<h2>` als Überschrift

Beispiel für einen korrekt übersetzten Eintrag  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/b6603b61-d6db-49b6-934b-e2224833d891)


**Hintergründe**

- In der Hintergrundbeschreibung enthaltener Fluff-Text wird mit übernommen
- Zugangsvoraussetzungen werden im Beschreibungstext eingefügt und vom Rest der Beschreibung mittels `<hr />` separiert
- Gewährte Fertigkeitstalente werden verlinkt
- Das Feld trainedLore enthält die gewährte Kenntnis. Hier ist direkt der Name der Kenntnis einzutragen, also z.B. `Zirkus` statt `Kenntnis (Zirkus)`
- Beispiel für einen korrekt übersetzten Eintrag  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/b4b9e472-96f1-496c-8554-5f984c680efd)