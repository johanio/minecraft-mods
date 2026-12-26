# Minecraft Mods

Vier kleine Client-Mods für **Minecraft 26.4 mit Fabric**, und eine Helfer-Mod, die sie installiert und aktuell hält. *(English below)*

| Mod | Was sie macht |
| --- | --- |
| **AnvilPlan** | Findet die günstigste Reihenfolge, um Bücher und Items im Amboss zu kombinieren |
| **LookInfo** | Zählt Mobs und Items in Blickrichtung, zeigt Werte von Pferden und Villagern |
| **RecipePlan** | Zeigt, was dir für ein Rezept noch fehlt, und markiert die Zutaten |
| **ShieldSight** | Färbt gegnerische Schilde: rot = dein Schlag wird geblockt, grün = er geht durch. Umrandet grün, was du treffen kannst |
| **ModHelper** | Hält die Mods und sich selbst aktuell und installiert AnvilPlan, LookInfo und RecipePlan, immer erst nach deinem Ja |

## ModHelper installieren (nur einmal nötig)

1. Du brauchst [Fabric](https://fabricmc.net/use/installer/) für Minecraft 26.4 und [Fabric API](https://modrinth.com/mod/fabric-api).
2. **[ModHelper herunterladen](https://github.com/johanio/minecraft-mods/raw/main/modhelper.jar)**. Der Browser warnt vielleicht, das macht er bei jeder .jar-Datei.
3. In Minecraft: *Optionen → Ressourcenpakete → Paketordner öffnen*. Geh einen Ordner nach oben und öffne dort den Ordner `mods`. Falls es ihn nicht gibt, erstelle ihn.
4. Leg `modhelper.jar` hinein und starte Minecraft neu.

Danach reicht auf dem Server ein Rechtsklick auf ein Mod-Schild. Neue Mods und Updates sind nach einem Neustart von Minecraft aktiv.

ShieldSight ist noch nicht auf den Mod-Schildern: Lade beim ersten Mal die Datei `shieldsight-….jar` oben herunter und leg sie in den Ordner `mods`. Updates macht danach ModHelper.

Ohne ModHelper geht es auch: Lade die einzelnen .jar-Dateien oben herunter und leg sie selbst in den Ordner `mods`.

## Sicherheit

ModHelper lädt nur Dateien aus diesem Projekt. Die Liste `mods.signed` ist signiert und enthält die Prüfsumme jeder Datei. Veränderte Dateien werden abgelehnt. Ein Server kann nur den Namen einer Mod vorschlagen, nie eine Adresse.

---

## English

Four small client mods for **Minecraft 26.4 with Fabric**, and a helper that keeps them up to date.

- **AnvilPlan**: the cheapest order to combine books and items in an anvil
- **LookInfo**: counts mobs and items where you look, shows values of horses and villagers
- **RecipePlan**: shows what is missing for a recipe and marks the ingredients
- **ShieldSight**: colors enemy shields: red = your hit is blocked, green = it gets through. Outlines in green what you can hit
- **ModHelper**: updates these mods and itself and installs AnvilPlan, LookInfo and RecipePlan, always after your Yes

**Install ModHelper once:** you need [Fabric](https://fabricmc.net/use/installer/) for Minecraft 26.4 and [Fabric API](https://modrinth.com/mod/fabric-api). [Download ModHelper](https://github.com/johanio/minecraft-mods/raw/main/modhelper.jar). In Minecraft open *Options → Resource Packs → Open Pack Folder*, go up one folder, open `mods`, put the file there and restart Minecraft. Then right-click a mod sign on the server. ShieldSight is not on the signs yet: download `shieldsight-….jar` above and put it in `mods` once, ModHelper updates it from then on.

ModHelper only loads files from this project. The list is signed and holds the checksum of every file, so changed files are refused.
