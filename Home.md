Welcome to the fork-n-play.github.io wiki!

* Fork: to play or to host

> As far as the API is concerned, every pull request is an issue, but not every issue is a pull request.

* Update only `master` branch  

  ```js
  function update(){
    url = "https://api.github.com/repos/" + username + "/" + reponame + "/git/refs/heads/master";
    getPATCH( url, playerRef, error, '{"sha":"' + systemSha + '"}' );
  }
  ```

#### DLT

_Distributed Lore Tool_

* [Open_gaming](https://en.wikipedia.org/wiki/Open_gaming)

## Flow

```js
var apiUrl = 'https://api.github.com';
var apiRepos = [apiUrl, 'repos'].join('/');
var apiRepo = [apiRepos, repoOwner, repoName].join('/');
```

## Start

**Reference**

1. Request: `[apiRepo, 'git/refs/heads', 'master'].join('/')`
  - `master.object.sha`

### Loader.js

**Repository**

1. Request: `apiRepo`  
  - `full_name`
  - `owner.type`
  - `permissions && permissions.admin`
  - `fork`
  - `created_at`
  - `parent.owner.login`
  - `parent.name`
  - `parent.created_at`
  - `parent_forks`
  - `parent.full_name`

**Player owner** (check pulls made)

1. Request: `[apiRepos, parent.full_name, 'pulls'].join('/');`  
  Data: `{"base": "teams"}`
  - `pullsArray`

**No Pulls made** (check `teams` ref for both)

1. Request: `[apiRepos, parent.full_name, 'git/refs/heads', 'teams'].join('/')`
  - `parent.teams.object.sha`
1. Request: `[apiRepo, "git/refs/heads", "teams"].join('/')`
  - `teams.object.sha`

**Teams updated** (check `data` for both)

1. Request: `[apiRepos, parent.full_name, "git/refs/heads", "data"].join('/')`
  - `parent.data.object.sha`
1. Request: `[apiRepo, "git/refs/heads", "data"].join('/')`
  - `data.object.sha`

**Data updated** (check `parent.master`)

1. Request: `[apiRepos, parent.full_name, "git/refs/heads", "master"].join('/')`
  - `parent.master.object.sha`

**Master updated** (load files: setup, leagues, team)

1. Request: `[apiRepo, 'contents', 'setup.json' + '?ref=' + branch.object.sha`
  - `content`
  - `sha`
1. Request: `[apiRepo, 'contents', 'leagues.json' + '?ref=' + branch.object.sha`
  - `content`
  - `sha`
1. Request: `[apiRepo, 'contents', 'teams/' + repoOwner + '.json?ref=' + branch.object.sha`
  - `content`
  - `sha`

### Load page script