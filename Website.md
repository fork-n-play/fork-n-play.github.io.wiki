## Build

website is build on `master` branch, triggered in repository/settings/GitHub-Pages section.

Just check path when merging players pull requests.

## Jekyll

Creating leagues and players create static pages and data files.

Output is easy, use `_includes` templates for everything.

Data in markdown format are rendered right away.

**Tools**

- coffescript
- sass
- github-metadata

**Data**

All the data are in one place and stored in `_data` folder, in `json` format and directly accessible in pages for looping.

Examples:
- `settings.json`
- `teams/:username.json`
- `series/:serie_id/<settings|standings|schedule>.json`
- `series/:serie_id/matches/:match_id.json`
- `players/:player_id.json`

User logged and owner of the user repository get master `ref` updated when necessary.

## Forks

**User**

Get the game and create pull request `teams/:username.json`. Get synched through API `refs`.

**Organization**

Get the game and just POST and PATCH content (commits), and can erase data (teams, players and series) and have a fresh start. Use settings to manage synch with original repository.

## Problems

- json data can be base64 encoded adn printed encoded by jekyll, a javascript script can loop through elements and decode.

## Scripts

- loggator