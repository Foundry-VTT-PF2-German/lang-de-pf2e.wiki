**Abstammungsfähigkeiten, Klassenmerkmale und Talente**

* Voraussetzungen sind in einem separaten Datenfeld gepflegt, deshalb sind diese nicht in die Beschreibung zu übernehmen.
* Zugänge sind im Beschreibungstext zu pflegen und werden von der restlichen Beschreibung mittels `<hr />` separiert
* Beispiel für einen korrekt formatierten Eintrag  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/6bdddc18-2fa6-42d8-8998-bf38714e91f3)

**Archetypen**

- Template zur Übersetzung eines [Archetyps](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/blob/main/templates/archetypes)
- Der Block ab `<h2>` wiederholt sich für alle Talente des Archetyps.
- Generell werden nur die jeweiligen Talente verlinkt, der Rest des Textes sollte möglichst ohne Inline-Buttons sein. Ausnahmen sind beispielsweise spezielle Zugangsvoraussetzungen wie z.B. die Elementarmagie beim Elementarmagier.
- Für die Erstellung der Übersetzung eines Archetypen gibt es auch ein unterstützendes Skript, siehe [Archetypen übersetzen](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/wiki/Archetypen-%C3%BCbersetzen)
- Beispiel eines korrekt übersetzten Eintrags  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/ccc40b34-ee36-492f-bac4-d3fc4a3dd63b)


**Ausrüstung**

* In der Gegenstandsbeschreibung enthaltener Fluff-Text wird mit übernommen
* Verwendung von horizontalen Linien bei Aktivierungsfähigkeiten
  * Ein `<hr>` wird gesetzt zwischen dem allgemeinen Text des Ausrüstungsgegenstands und den Aktivierungsfähigkeiten
  * Zwischen der Zeile mit der Angabe der Aktion zum Aktivieren eines Gegenstands und dem Aktivierungseffekt wird keine Linie eingefügt
  * Mehrere Aktivierungsfähigkeiten werden ebenfalls voneinander getrennt
  * Innerhalb einer Aktivierungsfähigkeit erfolgt keine weitere Trennung mittels horizontaler Linien
* Die Aktivierung mit Angabe der Aktionen und Kategorien ist immer in einem eigenen `<p>`-Block
* Sonderfähigkeiten, die z.B. klassenabhängig sind, werden mittels einer einspaltigen `<table>` separiert
* Herstellungsvoraussetzungen werden mittels `<hr>` separiert, sofern nicht zuvor bereits eine eindeutige Trennung durch eine Tabelle erfolgt ist
* Angaben zu Last, Händen etc. ist nicht in den Beschreibungstext einzufügen, da es hierfür separate Felder im Gegenstand gibt
* Bei Giften und anderen Leiden wird der Aktivieren-Block unter die Beschreibung verschoben, auch wenn dies im Original über der Beschreibung platziert wurde, also: Beschreibungstext, `<hr>`, Aktivieren-Block, weiter Parameter wie Rettungswurf etc. Weiterhin wird bei Leiden generell eine einheitliche Benennung verwendet, da sich diese in den Büchern teils unterscheidet:
  * Offset wird zu Verzögerung
  * Duration wird zu Maximale Wirkungsdauer
  * Stage wird zu Phase
* Beispiel eines korrekt übersetzten Ausrüstungsgegenstands  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/3f83dc8a-78d3-402a-96fe-4bac840179a4)

**Gottheiten**

- Wir fügen die kurzen Beschreibungen der Götter aus dem Grundregelwerk sowie aus Götter & Magie ein. Die umfangreichen Texte der Hauptgottheiten aus Götter & Magie übernehmen wir nicht, hier ist der Kurztext aus dem Grundregelwerk führend.
- Das PF2-System nutzt für die Beschreibungen der Götter hier teilweise Fluff-Text aus den Pathfinder 1-Büchern.
- Für eine bessere Übersicht der mechanischen Effekte der Gottheit fügen wir abweichend zum PF2-System einige weitere Informationen in den Beschreibungstext ein, die im Details-Reiter ebenfalls aufgeführt sind.
- Template zur Übersetzung einer [Gottheit](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/blob/main/templates/deities)
- Nicht vorhandene Informationen sind wegzulassen
- Die Domänen sind aus dem Kompendium PF2 Notizbücher --> Domänen zu verlinken
- Beim Göttlichen Quell ist nicht Zutreffendes zu entfernen
- Die Zauber sind zu verlinken unter Angabe des Grads, z.B. `<p><strong>Klerikerzauber</strong> 1. @UUID\[Compendium.pf2e.spells-srd.0uRpypf1Hi7ahvTl\]{Berstender Edelstein}, 2. @UUID\[Compendium.pf2e.spells-srd.aXoh6OQAL57lgh0a\]{Rasches graben}, 4. @UUID\[Compendium.pf2e.spells-srd.2BV2yYPfVJ5zirZt\]{Steinhaut}</p>`
- Beispiel für einen korrekt übersetzten Eintrag  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/b6603b61-d6db-49b6-934b-e2224833d891)


**Hintergründe**

- In der Hintergrundbeschreibung enthaltener Fluff-Text wird mit übernommen
- Zugangsvoraussetzungen werden im Beschreibungstext eingefügt und vom Rest der Beschreibung mittels `<hr>` separiert
- Gewährte Fertigkeitstalente werden verlinkt
- Das Feld trainedLore enthält die gewährte Kenntnis. Hier ist direkt der Name der Kenntnis einzutragen, also z.B. `Zirkus` statt `Kenntnis (Zirkus)`
- Beispiel für einen korrekt übersetzten Eintrag  
![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/b4b9e472-96f1-496c-8554-5f984c680efd)