# Git of the Goose

**Original**

- 63 or 90 tiles
- end tile: exact amount
- one or two dice
- goose: move again same amount (every 9 tiles)
- bridge: jump forward
- jump backwards
- lose one or more turns
- skull: jump to start

**Timeline Events**

Borad: http://codepen.io/Petrosh/pen/xVQNjM?editors=0010  
Events: https://developer.github.com/v3/activity/events/types/

|Number|Tiles|Event|Icon|Effect|
|:-:|:-:|:--|:--|:--|
|152|13|PushEvent|[repo-push](https://octicons.github.com/icon/repo-push/)|-|
|43|4|IssueCommentEvent|[issue-opened](https://octicons.github.com/icon/issue-opened/) + [comment](https://octicons.github.com/icon/comment/)|< back|
|37|5|CreateEvent|[pencil](https://octicons.github.com/icon/pencil/)|> forward|
|29|2|PullRequestEvent|[repo-pull](https://octicons.github.com/icon/repo-pull/)|> double|
|23|2|PullRequestReviewCommentEvent|[git-pull-request](https://octicons.github.com/icon/git-pull-request/) + [comment](https://octicons.github.com/icon/comment/)|< jump back|
|26|2|WatchEvent|[eye](https://octicons.github.com/icon/eye/)|> jump forward|
|9|1|DeleteEvent|[x](https://octicons.github.com/icon/x/)|stop turn|
|5|1|MemberEvent|[person](https://octicons.github.com/icon/person/)|move again|
|7|1|ForkEvent|[repo-forked](https://octicons.github.com/icon/repo-forked/)|move again|
|7|1|IssuesEvent|[issue-reopened](https://octicons.github.com/icon/issue-reopened/)|back to start|
|3|0|CommitCommentEvent|[git-commit](https://octicons.github.com/icon/git-commit/)|< back|
|2|0|GollumEvent|[book](https://octicons.github.com/icon/book/)|> forward|
|2|0|ReleaseEvent|[tag](https://octicons.github.com/icon/tag/)|> double|


`https://api.github.com/events`

```json
{
  "id": "3967550328",
  "type": "PushEvent",
  "actor": {
    "id": 6163528,
    "login": "dstreett",
    "gravatar_id": "",
    "url": "https://api.github.com/users/dstreett",
    "avatar_url": "https://avatars.githubusercontent.com/u/6163528?"
  },
  "repo": {
    "id": 30939881,
    "name": "dstreett/Super-Deduper",
    "url": "https://api.github.com/repos/dstreett/Super-Deduper"
  },
  "payload": {
    "push_id": 1095015988,
    "size": 1,
    "distinct_size": 1,
    "ref": "refs/heads/develop",
    "head": "e1e58acca0d1ff2ce552536245b3649b3ca972f9",
    "before": "a64248c2555352ee4412e41d6e6c02e314296d3a",
    "commits": [
      {
        "sha": "e1e58acca0d1ff2ce552536245b3649b3ca972f9",
        "author": {
          "email": "streett.david@gmail.com",
          "name": "dstreett"
        },
        "message": "Fixed output errors (tab, interleaved, and SE working properly now) and seg fault",
        "distinct": true,
        "url": "https://api.github.com/repos/dstreett/Super-Deduper/commits/e1e58acca0d1ff2ce552536245b3649b3ca972f9"
      }
    ]
  },
  "public": true,
  "created_at": "2016-05-03T16:35:09Z"
}
```

**Tokens**

- http://codepen.io/Petrosh/pen/vGQPve?editors=0011  
  `[ { name: xxx, imageUrl: xxx, slug: xxx } ]`

## Rounds

- http://codepen.io/Petrosh/pen/jqXrwp?editors=0012  
  `n = 2016-05-05T14:28:10.801Z > new Date(n).getTime() = u = 1462458490801 > new Date(u).toISOString()`

> Welcome!  
  Today 5 January 2016, a new "Git of the Goose" round took place at *12:37:21* when *username* made a *PushEvent* on GitHub.  
  A never seen before board was created and the round began for *999* players.

### Branches Files and Folders

#### Master

- Schema
  - setup.json
  - player.json
  - round.json
  - ranks.js
- Scripts
  - loader.js
  - jsoneditor.js
  - home.js
  - login.js
  - setup.js
  - player.js
  - player.setup.js
  - round.js
- Styles
  - style.css

**Setup Schema**

```
{
  "rolls": [
    { "name": "3d6" },
  ],
  "files": [
    {
      "title": "ranks",
      "file": "ranks",
      "day": [ "Sun" ] ,
      "time": "10:10:00"
    },
    { "file": "player", },
    { "file": "round", }
  ]
}
```

#### Gh-pages

- index.html
- Setup/index.html (org owner: manage schema/ranks, schema/player and schema/round)
- Login.html
- Round/index.html (org owner: play round, push data/Rounds/unixtime.json and modify data/ranks.json)
- Player/index.html
- Player/Setup.html (user owner: manage data/Players/username.json)

#### Data

- setup.json
- Players/username.json
- Rounds/1462367069870.json