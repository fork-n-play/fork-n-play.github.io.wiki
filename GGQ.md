## GitHub Galaxy Quest

* You conquer a repo and you control that stars

Player: `<username>`  
`/users/:username` > object

* `followers` are friends stars he can summon (Attack)
* `following` is regeneration rate of stars

```js
{
  "type": "User",
  "public_repos": 57,
  "public_gists": 53,
  "followers": 6,
  "following": 7,
  "created_at": "2013-07-12T14:18:21Z",
  "updated_at": "2016-07-07T14:51:05Z"
}
```

Systems: **Repos**  
`/users/:username/repos` > [array](https://api.github.com/users/michael/repos)  
only `"fork": false` considered

* Distance is delta `created_at`
* `stargazers_count` are units: type = `language` (Attack)
* `forks_count` are repo static defensive units: type = any

```js
{
  "size": 3080,
  "created_at": "2012-03-06T18:08:53Z",
  "stargazers_count": 1967,
  "language": "JavaScript",
  "forks_count": 463,
  "open_issues_count": 30,
  "subscribers_count": 78,
  "default_branch": "master",
  "homepage": "http://jlord.github.io/forkngo",
  "has_issues": false,
  "has_wiki": true,
  "has_pages": false
}
```

System: `<reponame>`

`/repos/:username/:reponame/languages` > [object](https://api.github.com/repos/michael/github/languages)
```js
{
  "JavaScript": 136655,
  "HTML": 790,
  "Shell": 676
}
```

`/repos/:username/:reponame/branches` > [array](https://api.github.com/repos/michael/github/branches)
```js
{
  "name": "master",
  "commit": {
    "sha": "96cc1acdfdb2d76013858af38f900d7b4f513713",
    "url": "https://api.github.com/repos/michael/github/commits/96cc1acdfdb2d76013858af38f900d7b4f513713"
  }
}
```

**Organizations**

`/users/:username/orgs` > array

```js
{
  "login": "substance",
  "id": 1441591,
  "url": "https://api.github.com/orgs/substance",
  "description": ""
}
```

**Events**

`/users/:username/events/public` > array

```js
{
  "type": "IssueCommentEvent",
  "repo": {
    "name": "substance/substance",
  },
  "payload": {
    "action": "created"
  }
}
```

**Branches**

Ability to reset some branches when org fork an org with double authentication (insert real GitHub password)

master: system
gh-pages: site
users: users folders
world: data folders
home: home folders
tavern: tavern folders
dungeon: dungeons folders
settings: settings
modules: modules and references
Fork-n-Play

Forking and setting your region, add a map tile.

Pull requests are subject to comments too (personal board)

user creation: create users:<username>/user.json (personal board)
world creation: create world:<username>.json (region map and history / encounters)
home creation: create world:home/<username>.json (family tree)
tavern creation: create world:tavern/<username>.json (encounters and messages)
dungeon creation: create world:dungeon/<username>.json (adventure)
Procedural steps
1. Procedural for land: world data (biome, other layers, locations)
1. Procedural for core locations: world data (encounters and patrons) and relative folder (home tavern and dungeon).
1. Procedural for career: user data (character, owns)

Home player page is personal profile gh-pages:README.md ➕ personal board at user creation commit ➕ personal region world:<username>/region.json (explore for home tavern and dungeon).