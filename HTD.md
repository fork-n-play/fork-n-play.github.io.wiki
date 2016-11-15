## Home Tavern & Dungeon

**Branches**

Ability to reset some branches when `org` fork an `org` with double authentication (insert real GitHub password)

- `master`: system
- `gh-pages`: site
- `users`: users folders
- `world`: region folders
- `home`: home folders (are more homes)
- `tavern`: tavern folders (are some more taverns)
- `dungeon`: dungeons folders (are some other dungeons)
- `settings`: settings
- `modules`: modules and references

**Fork-n-Play**

Forking and setting your region, add a map tile.  

Creation **Pull requests** are subject to comments too (personal board)

- `user creation`: create `users:users/<username>.json` (personal board)
- `world creation`: create `world:regions/<username>.json` (region map and political / encounters)
- `home creation`: create `home:homes/<username>.json` (family tree)
- `tavern creation`: create `tavern:taverns/<username>.json` (encounters and messages)
- `dungeon creation`: create `dungeon:dungeons/<username>.json` (adventure)

**Activation**

When merge an Creation Pull request, system proceed with Activation:

- User: append user `<username>` object in `users:users.json` (with personal board for example)
- World: append region `<username>` object in `world:regions.json (with region map and lore board)
- ? Home: append home `<username>` object in `home:homes.json
- ? Tavern: append tavern `<username>` object in `tavern:taverns.json
- ? Dungeons: append dungeon `<username>` object in `dungeon:dungeons.json

**Procedural steps**

1. Procedural for land: `world` data (biome, other layers, locations)  
1. Procedural for core locations: `world` data (encounters and patrons) and relative folder (home tavern and dungeon)  
1. Procedural for career: `user` data (character, owns)  

**Home player page**

- Personal profile `gh-pages:README.md`
- Personal board at `user creation` commit
- From the region `world:<username>.json` (explore for homes taverns and dungeons).
