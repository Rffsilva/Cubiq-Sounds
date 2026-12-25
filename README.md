# Cubiq Sounds

10,968 real sound recordings for the [Cubiq engine](https://github.com/Rffsilva/Cubiq-Engine): impacts, blades, explosions, footsteps, animals, vehicles, nature, household, voices, bells and more. Every one is CC0 or CC-BY, stored as Ogg Vorbis.

Install them with one command, and every game on the machine can use them:

```
cubiq sound-install
```

An AI agent can install them through MCP instead: `sound_library {"install": true}`. Either way, they go into `~/.voxel/sounds/cubiq-sounds`.

- `cubiq-sounds.tsv`: the index. It gives each recording's id, path, licence, author, source, length, tags and measures, plus what a listening model heard in it.
- `CREDITS.md`: the authors of the CC-BY recordings. The engine credits them in a game's CREDITS.md when the game uses their recordings.
- `LICENCES.tsv`: the licence and source of every file.

Licences: CC0-1.0 8,808, CC-BY-3.0 1,487, CC-BY-4.0 673.
