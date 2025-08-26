Zur Erstellung eines neuen Release sind die folgenden Schritte auszuführen:

- Erstellen eines neuen Branches
- Aktualisierung der Datei CURRENT-RELEASE.md mit der neuen Release-Version sowie den Inhalten des Updates
- Aktualisieren der Versionsnummern für das eigene Modul sowie des PF2-Systems und anderer abhängiger Module in der module.json
  - Die Versionierung folgt hierbei immer der Versionsnummer des unterstützten PF2-Releases. Das erste Release des DE-Moduls zur PF2-Version 4.11.2 wäre somit 4.11.2.0
- Pull Request erstellen und in Main mergen
- Auf der GitHub-Seite unter "Actions" in der Seitenleite den Workflow "Release" wählen  
  ![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/5ceefb4f-d637-4e6b-a2a3-7c88c017e936)
- "Run workflow" auswählen, die Checkbox bestätigen und auf "Run Workflow" klicken. Der Job aktualisiert das Changelog und generiert ein neues Release mit der in der module.json angegebenen Versionsnummer  
  ![image](https://github.com/Foundry-VTT-PF2-German/lang-de-pf2e/assets/66370966/2010818a-e064-4edc-b8f0-4cb90007495b)
