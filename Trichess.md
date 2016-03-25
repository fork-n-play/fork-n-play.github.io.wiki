### Main repository

`fork-n-play/trichess`

* `master` – Empty, original repository
* `gh-pages` – Two API calls:
  - [`GET /repos/:owner/:repo`](https://developer.github.com/v3/repos/#get) shows `forks_count` (hosted games).
  - [`GET /repos/:owner/:repo/forks`](https://developer.github.com/v3/repos/forks/#list-forks) shows games along with `forks_count` (number of players, must know if more players needed) and `open_issues_count` (pending moves).

#### Flow owner xxxxxx:

1. On main site I see "fork-n-play".
1. I fork `fork-n-play/trichess` and got `xxxxxx/trichess`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find an empty repo, ask for first move.
1. First move and commit.
(site deny more moves)

Second player join and move.

1. I find a pull request in my `xxxxxx/trichess` so I merge (closed issue?).
(site deny more moves)

Third player join and move.

1. I find a pull request in my `xxxxxx/trichess` so I merge (closed issue?).
1. Site ask for my second move.

#### Flow joiner yyyyyy:

1. On main site I see a fork (game) with `forks_count: 1` (need 2 more players) and "fork-n-play"
1. I fork `xxxxxx/trichess` and got `yyyyyy/trichess`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find first move, ask for second move.
1. Second move and pull request (issue) to `xxxxxx/trichess`.
(site deny more moves)

#### Flow joiner zzzzzz:

1. On main site I see a fork (game) with `forks_count: 2` (need 1 more players) and "fork-n-play"
1. I fork `xxxxxx/trichess` and got `zzzzzz/trichess`, I edit `gh-pages/README.md` with my profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find second move, ask for third move.
1. Third move and pull request (issue) to `xxxxxx/trichess`.
(site deny more moves)

### Turns

* [watching-repositories](https://help.github.com/articles/watching-repositories/)  
  When you watch a repository, you get notifications for any new **pull requests** and issues that are created, including those not mentioning you.

* [create-a-pull-request](https://developer.github.com/v3/pulls/#create-a-pull-request)  
  `POST /repos/:owner/:repo/pulls` – Required: the name of the tag.