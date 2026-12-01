# target-destroyed-hud

Source snapshot: source.zip (extract to work on the project). File hashes are in source-manifest.json. AGENTS.md records the required commit-and-push workflow.

target-destroyed-hud-1.1.1+26.3.jar was built from this source snapshot on 2026-12-01 with gradlew build (Java 25, Minecraft 26.3). It targets Fabric Loader 0.19.5 and Fabric API 0.166.2+26.3, the versions the Dawn 26.3 profile runs. Same loot guard as 1.1.0. Not yet tested in-game.

target-destroyed-hud-1.1.0+26.3.jar was built from this source snapshot on 2026-11-30 with `gradlew build` (Java 25, Minecraft 26.3, Fabric API 0.167.0+26.3). The 26.3 build is defined by build.gradle and metadata-26.3; build.ps1 still builds the 26.2 jar. Same loot guard as the 26.2 build. Not yet tested in-game.

target-destroyed-hud-1.1.0+1.21.4.jar was built from this source snapshot on 2026-11-18 with `gradlew build` in friend-1.21.4 (Java 21, Minecraft 1.21.4). It has the same loot guard as the 26.2 build.

target-destroyed-hud-1.1.0+26.2.jar was built from this source snapshot on 2026-11-18 with build.ps1 (Java 25, Minecraft 26.2). Version 1.1.0 adds the loot guard: after you kill an enemy player and no other enemy is within 30 blocks of the body, world clicks lock for 1.5 seconds, and a friend's death always locks them for 2 seconds. It is on by default. `/targethud lootguard true|false` turns it on or off, and `/targethud friend add|remove|list <name>` manages the friends list, whose players are never counted as enemies.

Compiled files are preserved existing builds, not rebuilt or tested during this backup. Desktop installers are in GitHub Releases. Build caches and personal runtime data are excluded.
