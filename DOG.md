### DOG

**Distributed Ogre<sup>®</sup> upon Git**  
_Future Armored Tank Warfare_  

> The image of the Ogre is registered trademarks. http://www.sjgames.com/general/online_policy.html

* [Rulebook](http://www.sjgames.com/ogre/products/ogre6e/img/ogre_rulebook.pdf)  
  This edition of Ogre includes the rules and map originally released as G.E.V., plus some material first introduced in the supplements Shockwave, Battlefields, and Ogre Reinforcement Pack.

* [Scenarios](http://www.sjgames.com/ogre/products/ogre6e/img/ogre_scenarios.pdf)

* [Reference sheet](http://www.sjgames.com/ogre/products/ogre6e/img/ogre_ref_sheet.pdf)

### Tribals

*https://www.tribals.it/*

* Expanding circular world ⇄ Expanding map
* Resources to build vehicles ⇄ Land owned
* Schedule wall ⇄ Construction time
* Tribes ⇄ Factions
* Map sectors ⇄ Villages
* Slow grow ⇄ Few vehicles

### Main repository

`fork-n-play/dog` has unlimited players for game and is realtime.

* `master` – Empty, original repository  
  - Should contain `js` scripts too so I can change gh-pages and update new scripts from master.  

* `gh-pages` – Two API calls:
  - [`GET /repos/:owner/:repo`](https://developer.github.com/v3/repos/#get) shows `forks_count` (hosted games).
  - [`GET /repos/:owner/:repo/forks`](https://developer.github.com/v3/repos/forks/#list-forks) shows games along with `forks_count` (number of players) and `open_issues_count` (pending moves).

### Options

- Fork `fork-n-play/dog` to host a galaxy (or make your own variant).
- Fork some `xxxxxx/gsv` to join galaxy.

### Flow

#### `xxxxxx`

1. On main site I see "fork-n-play".  
1. I fork `fork-n-play/gsv` and got `xxxxxx/gsv`, I edit `gh-pages/README.md` with my profile to build site.  
1. Create personal token at https://github.com/settings/tokens and copy it.  
1. Open my gh-pages and paste the token.  
1. Site find no galaxy, ask for new galaxy (seed ⇒ template).  
1. Generate and commit (issue?).  
1. Site find no player, ask for join (seed ⇒ template).  
1. Generate and commit (issue?).  
1. Find no orders, ask for order.
1. Order and commit (issue?).  
(site show progress)
