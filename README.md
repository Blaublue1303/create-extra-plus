# Create Extra+

CurseForge-Modpack für Minecraft 1.21.1 mit NeoForge: https://www.curseforge.com/minecraft/modpacks/create-exta

Hier liegen nur die Mod-Liste und die Configs, keine Mod-Dateien. CurseForge lädt die Mods beim Installieren.

| Pfad | Inhalt |
|---|---|
| `pack/manifest.json` | Version, NeoForge-Version und alle Mods (Projekt- und Datei-ID) |
| `pack/modlist.html` | Lesbare Mod-Liste |
| `pack/overrides/` | Configs, die mit installiert werden |
| `CHANGELOG.md` | Ein Abschnitt `## <Version>` pro Version |

## Neue Version veröffentlichen
1. `pack/` und `version` in `pack/manifest.json` aktualisieren, Abschnitt in `CHANGELOG.md` schreiben, in `main` mergen.
2. Actions > Pack > Run workflow auf `main`: baut das Zip und legt das GitHub-Release `v<Version>` an.
3. In `Blaublue1303/curseforge_upload` das Pack `create-extra-plus` mit dieser Version hochladen (zuerst mit Probelauf).

Das Serverpack enthält Mod-Dateien und wird deshalb nicht hier abgelegt, sondern von Hand bei CurseForge hochgeladen.
