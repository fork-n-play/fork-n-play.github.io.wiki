**GIT Football League**  
American Football on Git with [Blood Bowl](http://www.bloodbowlonline.com/LivingRulebook5.pdf) attitude

*www.managerzone.com*

* Leagues
* Earnings
* Training
* Stadiums
* Coaches ?
* Market

### Main repository

`fork-n-play/gfl` has unlimited players divided in leagues and is week-based.

* `master` – Empty, original repository
  Should contain `js` scripts too so I can change gh-pages and update new scripts from master.
* `gh-pages` – Two API calls:
  * `GET /repos/:owner/:repo` shows `forks_count` (hosted games).
  * `GET /repos/:owner/:repo/forks` shows games along with `forks_count` (number of players, must know if more players needed) and `open_issues_count` (pending moves).

### Options

- Fork `fork-n-play/tpc` to host a match (or make your own variant).
- Fork some `xxxxxx/tpc` to join game.

### Flow

#### `xxxxxx`

1. On main site I see "fork-n-play".
1. I fork `fork-n-play/tpc` and got `xxxxxx/tpc`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Open my gh-pages and paste the token.
1. Site find no moves, ask for first move.
1. First game move and commit (issue?).  
(site deny more moves)
