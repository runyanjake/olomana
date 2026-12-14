# Oneblock
A one block survival map with server side mods (better-oneblock for Modrinth)

## Plugins
[PLUGIN REFERENCE](../README.md#active-plugins-last-updated-20261115)

- [Bluemap](https://www.spigotmc.org/resources/bluemap.83557/)

## Mods

- [Better-Oneblock](https://modrinth.com/modpack/better-oneblock)
- [FabricExporter](https://modrinth.com/mod/fabricexporter) - Prometheus exporter (Fabric equivalent of the sladkoff plugin), serves on port `25585`. Installed via `MODRINTH_PROJECTS`.
- [spark](https://modrinth.com/mod/spark) - Supplies TPS/MSPT metrics to FabricExporter. Installed via `MODRINTH_PROJECTS`.

Grafana dashboard for FabricExporter: [14492](https://grafana.com/grafana/dashboards/14492)

## Version Pinning
Everything in `docker-compose.yml` is pinned, because the pack has ~200 mods and any update can break startup. Change **one** pin at a time, redeploy, and confirm the log reaches `Done (...)! For help, type "help"`.

| What | Where | Find new values |
|---|---|---|
| Container image | `image: itzg/minecraft-server:<release>-java21` | [Docker Hub tags](https://hub.docker.com/r/itzg/minecraft-server/tags) (use dated `YYYY.MM.N-java21` tags) |
| Game version | `VERSION` | Must match the modpack version's game version |
| Modpack | `MODRINTH_VERSION` (version id) | [Better OneBlock versions](https://modrinth.com/modpack/better-oneblock/versions) |
| Extra mods | `MODRINTH_PROJECTS` as `slug:versionId` | Version id is in the Modrinth version page URL |
| BlueMap | `image: ghcr.io/bluemap-minecraft/bluemap:<tag>` | [BlueMap releases](https://github.com/BlueMap-Minecraft/BlueMap/releases) |

After changing a modpack-related value, force the image to re-sync the pack:
```bash
rm /pwspool/games/minecraft/minecraft_oneblock/.modrinth-modpack-manifest.json
docker compose up -d --force-recreate minecraft_oneblock
```

Known workarounds (in `docker-compose.yml`, re-check them when upgrading the pack):
- `MODRINTH_FORCE_INCLUDE_FILES: athena`: the pack marks Athena as client-only, but Chipped needs it on the server.
- `MODRINTH_EXCLUDE_FILES: mob-ai-tweaks`: 1.11.6 loads a client-only class and crashes dedicated servers.
- Java 21 image: on Java 25, spark's native profiler segfaults the JVM.
