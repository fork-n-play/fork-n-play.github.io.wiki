## Build

Website is build on `master` branch, build triggered in repository/settings/GitHub-Pages section.  
Check path when merging players pull requests (Travis).  
You can proof master game commits (test command)

## Jekyll

Creating leagues and players create static pages and data files.  
Output is easy, use `_includes` templates for everything.  
Data in markdown format are rendered right away `{{ "Hello **Jekyll**" | markdownify }}`.  
You can store your theme and get it rendered via `{{ sass_code | sassify }}`.

**Tools**

- coffescript
- sass
- github-metadata

**Data**

All the data are in one place and stored in `_data` folder, in `json` format and directly accessible in pages for looping.

System data:
- `settings.json`
- `templates/teams/username.json`
- `templates/series/settings.json`
- `templates/series/matches/match.json`
- `templates/players/player.json`

Game data:
- `teams/:username.json`
- `series/:serie_id/<settings|standings|schedule>.json`
- `series/:serie_id/matches/:match_id.json`
- `players/:player_id.json`

## Forks

**User**

Get the game and create pull request `teams/:username.json`. User logged and owner of the user repository get master `ref` updated when necessary through API `ref`.

**Organization**

Get the game and just POST and PATCH content (commits), and can erase data (teams, players and series) and have a fresh start. Use settings to manage synch with original repository.

## Data hash

## Scripts

- [loggator.js](https://github.com/starsystem/loggator.js)
- check hidden links (guest, owner, org owner)
- json-editor for inputs