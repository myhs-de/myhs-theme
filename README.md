# MYHS Theme

Sechs MYHS-Themes für Home Assistant in einer gemeinsamen, HACS-installierbaren YAML-Datei. Haupttheme: 1.107.2; Hintergrundthemes: 2028-3.

## Installation über HACS

1. HACS öffnen → Menü (⋮) → Benutzerdefinierte Repositories.
2. URL `https://github.com/myhs-de/myhs-theme` eintragen, Kategorie **Theme** wählen und hinzufügen.
3. **MYHS Theme** herunterladen.
4. Falls noch nicht eingerichtet, in `configuration.yaml` aktivieren:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

5. Home Assistant nach einer Änderung der Konfiguration neu starten bzw. die Themes über die Aktion `frontend.reload_themes` neu laden.
6. Das gewünschte Theme im Benutzerprofil auswählen.

Vorhandene manuelle Kopien derselben Themes vorher sichern und aus dem aktiven Theme-Ordner entfernen, damit Namen nicht doppelt definiert sind.

## Enthaltene Themes

- MYHS LOXONE Light
- MYHS LOXONE System
- MYHS LOXONE Dark
- MYHS LOXONE Wallpaper
- MYHS Dark Background 2028
- MYHS Light Background 2028

Die eigenen Hintergrundbilder und Schriftressourcen werden nicht mitgeliefert. Die bestehenden lokalen Pfade für Wallpaper können in der YAML-Datei angepasst werden. Die MYHS-Karten und Navigation werden separat installiert.

## MYHS-Karten

- [Entity Card](https://github.com/myhs-de/myhs-entity-card)
- [Navigation Bar](https://github.com/myhs-de/myhs-navigation-bar)
- [Control Card](https://github.com/myhs-de/myhs-control-card)
- [Fonts](https://github.com/myhs-de/myhs-fonts)

Die Theme-Datei ist als gültiges YAML geprüft. Die Darstellung auf einem konkreten Home-Assistant-System hängt von den installierten Ressourcen und Kartenversionen ab.
