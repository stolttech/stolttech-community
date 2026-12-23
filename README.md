<img src="https://github.com/user-attachments/assets/1fe702bb-df97-4c70-8eee-4775a44b85b0" width="72" alt="STOLTTECH" />

# STOLTTECH Community Edition · 0.2

**[Deutsch herunterladen](dashboard-de.yaml) · [Get the English YAML](dashboard-en.yaml)**

Welche Lampen sind noch an? Welche Batterie braucht Aufmerksamkeit? Die kostenlose Übersicht zeigt auch, wenn ein Sensor keinen Wert liefert. Die YAML-Datei funktioniert ohne Kauf und ohne STOLTTECH-Konto.

Check lights, open contacts and low batteries at a glance. Missing readings are listed separately. No purchase or STOLTTECH account required.

![Community Edition in Home Assistant with card-mod, showing lights and a low battery](https://github.com/user-attachments/assets/26a8128a-bb4c-462e-b9db-17f3f727f5b7)

*Demo mit card-mod · Without card-mod the cards inherit your theme.*

## Dashboard-Konfigurator · Dashboard Studio

**[Designs im Browser ausprobieren · Try the interactive preview](https://stolttech.de/)**

Wechsle im Shop zwischen Desktop, Tablet und Smartphone und teste die Designs mit Beispielwerten. Beim Kauf eines Premium-Designs erhältst du den **Konfigurator Dashboard-Studio**. Dort wählst du Karten aus, ordnest deine Geräte zu und exportierst YAML für Home Assistant. Die kostenlose Community Edition oben ist eine eigenständige Vorlage ohne Studio.

Preview designs with sample data on desktop, tablet or phone. Paid designs include **Dashboard Studio**, a visual configurator for choosing cards, mapping your devices and exporting Home Assistant YAML. The free Community Edition is a separate template and does not include Studio.

<details>
<summary>Black &amp; Gold · Shop-Vorschau / Premium preview</summary>

![Black and Gold simulated desktop preview with device selectors](https://github.com/user-attachments/assets/c69f65e1-b7cf-4a24-a2ed-bc4847c8a4f3)

</details>

## Install

For anthracite cards and turquoise highlights, install card-mod via HACS and reload the browser. The last Markdown card in the second stack links to our shop. Remove it to hide the link.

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
