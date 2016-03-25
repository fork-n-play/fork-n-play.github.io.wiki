[_Three-Player Chess_](https://en.wikipedia.org/wiki/Three-player_chess#Hexagonal_boards_with_quadrilateral_cells)

### Main repository

`fork-n-play/tpc` has limited players for game (3) and is turn-based.

* `master` – Empty, original repository  
  - Should contain `js` scripts too so I can change gh-pages and update new scripts from master.
* `gh-pages` – Two API calls:
  - [`GET /repos/:owner/:repo`](https://developer.github.com/v3/repos/#get) shows `forks_count` (hosted games).
  - [`GET /repos/:owner/:repo/forks`](https://developer.github.com/v3/repos/forks/#list-forks) shows games along with `forks_count` (number of players, must know if more players needed) and `open_issues_count` (pending moves).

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

Second player join and move.

1. I find a pull request in my `xxxxxx/tpc` from `yyyyyy` so I merge (closed issue?).  
(site deny more moves)

Third player join and move.

1. I find a pull request in my `xxxxxx/tpc` from `zzzzzz` so I merge (closed issue?).  
1. Site ask for my second move.
1. Fourth game move and commit (issue?).  
(site deny more moves)

#### `yyyyyy`

1. On main site I see a fork (game) with `forks_count: 1` (need 2 more players) and "click-it".
1. I go on `xxxxxx/tpc` and find the game is waiting for 2 more players, and "fork-n-play".
1. I fork `xxxxxx/tpc` and got `yyyyyy/tpc`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find first move, ask for second move.
1. Second game move and pull request (issue) to `xxxxxx/tpc`.  
(site deny more moves)

Third player join and move.

1. (optional) I find game repository `xxxxxx/tpc` changed (https://developer.github.com/v3/git/refs/#update-a-reference) so I update and see the move.  
(site deny more moves)

First player make his second move.

1. I find game repository `xxxxxx/tpc` changed (https://developer.github.com/v3/git/refs/#update-a-reference) so I  update and see the move(s).
1. Site ask for my second move.
1. Fifth game move and pull request (issue) to `xxxxxx/tpc`.  
(site deny more moves)

#### `zzzzzz`

1. On main site I see a fork (game) with `forks_count: 2` (need 1 more players) and "click-it".
1. I go on xxxxxx/tpc and find the game is waiting for 1 more player, and "fork-n-play".
1. I fork `xxxxxx/tpc` and got `zzzzzz/tpc`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find second move, ask for third move.
1. Third game move and pull request (issue) to `xxxxxx/tpc`.  
(site deny more moves)

Second player make his second move.

1. I find game repository `xxxxxx/tpc` changed (https://developer.github.com/v3/git/refs/#update-a-reference) so I  update and see the move(s).
1. Site ask for my second move.
1. Sixth game move and pull request (issue) to `xxxxxx/tpc`.  
(site deny more moves)

#### `wwwwww`

1. On main site I see a fork (game) with `forks_count: 3` (need no more players).
1. I go on xxxxxx/tpc and find the game is complete.
1. I fork `xxxxxx/tpc` and got `wwwwww/tpc`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find game is complete.   
(site deny more moves)