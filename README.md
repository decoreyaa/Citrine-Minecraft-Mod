Citrine

Citrine is a data-driven content mod for Minecraft (Forge, 1.16.5). Instead of hardcoding items, blocks, and entities directly in Java, Citrine loads content definitions from JSON, registers them dynamically at runtime, and layers procedural generation on top — letting new content be added or tweaked without recompiling the mod.

Features
Data-driven registry system — items, blocks, and entities are defined in JSON and registered dynamically, rather than being hardcoded.
Procedural generation — noise-based terrain shaping and weighted loot table resolution for varied, biome-aware world content.
In-game configuration menu — built on Forge's native GUI framework, letting players adjust settings without editing config files by hand.
Installation
Install Minecraft Forge for Minecraft 1.16.5.
Download citrine-1.16.5-1.0.jar from this repo.
Drop the jar into your .minecraft/mods folder.
Launch Minecraft using the Forge profile.
Requirements
Minecraft 1.16.5
Minecraft Forge (matching version)
Usage

Once installed, Citrine's content loads automatically. Configuration and content definitions can be found in the mod's config directory (generated on first launch) and edited to customize registered items, blocks, and generation behavior.

Roadmap
 Hot-reloading of content definitions without a game restart
 Expanded loot table and biome placement options
 Additional documentation for the JSON schema


Author

Built by decoreyaa.
