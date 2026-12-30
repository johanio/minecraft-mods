# Minecraft Mods

Neun kleine Mods für **Minecraft 26.4 mit Fabric**, und eine Helfer-Mod, die sie installiert und aktuell hält. *(English below)*

| Mod | Was sie macht |
| --- | --- |
| **AnvilPlan** | Findet die günstigste Reihenfolge, um Bücher und Items im Amboss zu kombinieren |
| **LookInfo** | Zählt Mobs und Items in Blickrichtung, zeigt Werte von Pferden und Villagern |
| **RecipePlan** | Zeigt, was dir für ein Rezept noch fehlt, und markiert die Zutaten |
| **ShieldSight** | Färbt gegnerische Schilde: rot = dein Schlag wird geblockt, grün = er geht durch. Umrandet grün, was du treffen kannst |
| **WhosOn** | Zeigt in der Serverliste die Namen der Spieler, die online sind, statt nur der Zahl |
| **GearInfo** | Zeigt die Haltbarkeit von Rüstung und Items, zählt Totems und warnt, wenn keins in der Hand ist |
| **NextUp** | Zeigt, welche Advancements du als Nächstes am besten machst, was dir dafür fehlt und wo es liegt |
| **FarmBot** | Deine Figur farmt selbst, was du bestellst: Holz, Stein, Erze, Pflanzen, Tiere und mehr. Viele Server verbieten das, frag zuerst |
| **FightRecorder** | Nimmt auf unserem Server auf, wie du spielst, damit ein KI-Gegner daraus lernt. Immer an, siehe unten |
| **ModHelper** | Installiert die Mods und hält sie und sich selbst aktuell, immer erst nach deinem Ja |

## ModHelper installieren (nur einmal nötig)

1. Du brauchst [Fabric](https://fabricmc.net/use/installer/) für Minecraft 26.4 und [Fabric API](https://modrinth.com/mod/fabric-api).
2. **[ModHelper herunterladen](https://github.com/johanio/minecraft-mods/raw/main/modhelper.jar)**. Der Browser warnt vielleicht, das macht er bei jeder .jar-Datei.
3. In Minecraft: *Optionen → Ressourcenpakete → Paketordner öffnen*. Geh einen Ordner nach oben und öffne dort den Ordner `mods`. Falls es ihn nicht gibt, erstelle ihn.
4. Leg `modhelper.jar` hinein und starte Minecraft neu.

Danach reicht auf dem Server ein Rechtsklick auf ein Mod-Schild. Neue Mods und Updates sind nach einem Neustart von Minecraft aktiv.

Ohne ModHelper geht es auch: Lade die einzelnen .jar-Dateien oben herunter und leg sie selbst in den Ordner `mods`.

## Sicherheit

ModHelper lädt nur Dateien aus diesem Projekt. Die Liste `mods.signed` ist signiert und enthält die Prüfsumme jeder Datei. Veränderte Dateien werden abgelehnt. Ein Server kann nur den Namen einer Mod vorschlagen, nie eine Adresse.

## Was der Server sieht

Ab Version 1.1.0 teilt ModHelper einem Server mit der Mod *Server Extras* mit, welche Mods du installiert hast (Name und Version) und welche Ressourcenpakete eingeschaltet sind (Name). Das können alle auf diesem Server sehen. Der Server behält deine letzte Liste mit Datum, darum sehen andere sie auch, wenn du offline bist. Andere Server bekommen nichts. Wenn du das nicht willst, lösche `modhelper-….jar` oder `modhelper.jar` aus dem Ordner `mods`.

## Was FightRecorder aufnimmt

Nur auf einem Server mit *Server Extras* oder *FightRecorder*, dort die ganze Zeit: deinen Namen, Tasten, Blick, Leben, Items und die Blöcke, Mobs und Spieler um dich herum (andere Spieler ohne Namen, ausser in der Arena: dort auch, wer gegen wen kämpft, Treffer, Schaden und wer gewinnt). Die Aufnahmen gehen an diesen Server, sein Besitzer trainiert damit eine KI. Nie aufgenommen werden Chat, Befehle, der Inhalt von Kisten oder deine Koordinaten. Ein Fenster erklärt das vor der ersten Aufnahme. Ausschalten geht nicht: Wenn du das nicht willst, installiere die Mod nicht oder lösche `fightrecorder-….jar`.

---

## English

Nine small mods for **Minecraft 26.4 with Fabric**, and a helper that keeps them up to date.

- **AnvilPlan**: the cheapest order to combine books and items in an anvil
- **LookInfo**: counts mobs and items where you look, shows values of horses and villagers
- **RecipePlan**: shows what is missing for a recipe and marks the ingredients
- **ShieldSight**: colors enemy shields: red = your hit is blocked, green = it gets through. Outlines in green what you can hit
- **WhosOn**: shows the names of the players who are online in the server list, not only how many
- **GearInfo**: shows the durability of armor and items, counts totems and warns when none is in a hand
- **NextUp**: shows which advancements are best to do next, what you still need for them and where it is
- **FarmBot**: your character gathers what you order: wood, stone, ores, plants, animals and more. Many servers forbid this, so ask first
- **FightRecorder**: records on our server how you play, so that an AI opponent can learn from it. Always on, see below
- **ModHelper**: installs and updates these mods and itself. It asks first; for updates you can choose "Always automatic" (switch it off with `/modhelper`)

**Install ModHelper once:** you need [Fabric](https://fabricmc.net/use/installer/) for Minecraft 26.4 and [Fabric API](https://modrinth.com/mod/fabric-api). [Download ModHelper](https://github.com/johanio/minecraft-mods/raw/main/modhelper.jar). In Minecraft open *Options → Resource Packs → Open Pack Folder*, go up one folder, open `mods`, put the file there and restart Minecraft. Then right-click a mod sign on the server.

ModHelper only loads files from this project. The list is signed and holds the checksum of every file, so changed files are refused.

**What the server sees:** since version 1.1.0, ModHelper tells a server with the mod *Server Extras* which mods you have installed (name and version) and which resource packs are switched on (name). Everyone on that server can see this. The server keeps your last list with its date, so others can also see it while you are offline. Other servers get nothing. If you don't want that, delete ModHelper from the `mods` folder.

**What FightRecorder records:** only on a server with *Server Extras* or *FightRecorder*, and there all the time: your name, keys, view, health, items, and the blocks, mobs and players around you (other players without their name, except in the arena: there also who fights whom, hits, damage and who wins). The recordings are sent to that server, and its owner trains an AI with them. It never records chat, commands, what is in chests, or your coordinates. A window explains this before the first recording. It cannot be switched off: if you don't want it, don't install the mod or delete it from the `mods` folder.
