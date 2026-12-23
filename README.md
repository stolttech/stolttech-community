# STOLTTECH Community Edition · 0.2 preview

**Which lights are on? Which windows are open? Which batteries need attention?** One read-only Home Assistant view, built with Markdown cards. No HACS, account with STOLTTECH or custom theme required. For the full anthracite and turquoise style, install card-mod via HACS and reload the browser. Without it, cards inherit your theme. The optional footer links to my commercial shop [STOLTTECH](https://stolttech.de/). Remove the final Markdown card from the second stack to hide it.

## Install

1. Under Settings → Dashboards, create an empty dashboard from scratch. Keep it admin-only while testing.
2. Open that new dashboard, edit it and choose Raw configuration editor from the menu. Replace only the new dashboard’s contents with [dashboard-en.yaml](dashboard-en.yaml). Save.
3. Switch one light on and off and compare the list with Developer Tools → States. Check a door sensor and a battery reading. To uninstall, delete only this new dashboard.

## Installation auf Deutsch

1. Unter Einstellungen → Dashboards ein neues leeres Dashboard anlegen. Zum Testen nur für Administratoren sichtbar machen.
2. Im neuen Dashboard den Bearbeitungsmodus öffnen. Im Menü den Rohkonfigurationseditor wählen. Nur dort den Inhalt durch [dashboard-de.yaml](dashboard-de.yaml) ersetzen und speichern.
3. Eine Lampe ein- und ausschalten, einen Kontakt öffnen und den Batteriestand mit den Entwicklerwerkzeugen unter Zustände vergleichen. Zum Entfernen nur dieses neue Dashboard löschen.

Für das Design in Anthrazit und Türkis installiere card-mod über HACS und lade den Browser neu. Ohne card-mod verwenden die Karten dein Theme. Kein STOLTTECH-Konto erforderlich. Die letzte Markdown-Karte im zweiten Stapel enthält einen optionalen Link zu meinem Shop. Du kannst sie entfernen.

## Coverage / Erfassung

Counts entities, including groups, not physical devices. Tracks all lights, binary sensors classified as door, window, opening or garage_door, and battery sensors reporting percentages below 20. Missing readings are listed separately. Review names before sharing screenshots or granting access. This overview cannot replace an alarm system.

Gezählt werden Entitäten einschließlich Gruppen. Dadurch können Leuchten doppelt erscheinen. Die Ansicht zeigt Kontakte der Klassen door, window, opening und garage_door sowie Batteriesensoren mit Prozentwerten unter 20. Fehlende Messwerte stehen separat. Vor der Freigabe und vor Screenshots die Gerätenamen prüfen. Die Übersicht ersetzt keine Alarmanlage.

## Feedback

Please include your Home Assistant version, screen size and expected vs. actual result. Remove personal data. / Bitte Version, Bildschirmgröße und erwartetes sowie tatsächliches Ergebnis angeben. Persönliche Daten entfernen.

Independent project. Free to use and customize for your own installation. / Unabhängiges Projekt. Kostenlose Nutzung und Anpassung für die eigene Installation. Premium designs are separate / Premium-Designs sind separat erhältlich.
