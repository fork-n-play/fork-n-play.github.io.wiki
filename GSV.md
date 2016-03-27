### Culture

- http://web.archive.org/web/20071020033845/http://www.cs.bris.ac.uk/~stefan/culture.html

- https://forums.spacebattles.com/threads/culture-weapons.85426/

- https://en.wikipedia.org/wiki/List_of_spacecraft_in_the_Culture_series

- https://en.wikipedia.org/wiki/Mind_(The_Culture)  

  > Minds can serve several different purposes, but Culture ships and habitats have one special attribute: the Mind and the ship or habitat are perceived as one entity

### Tribals

*https://www.tribals.it/*

* Expanding circular world ⇄ Expanding galaxy
* Resources to build ships ⇄ Systems owned
* Construction time ⇄ Schedule wall
* Tribes ⇄ Factions
* Systems ⇄ Villages
* Slow grow ⇄ Few ships

### Ogre

_Future Armored Tank Warfare_  
_Ogre<sup>®</sup> Meet Git_

> The image of the Ogre is registered trademarks. http://www.sjgames.com/general/online_policy.html

* [Rulebook](http://www.sjgames.com/ogre/products/ogre6e/img/ogre_rulebook.pdf)  
  This edition of Ogre includes the rules and map originally released as G.E.V., plus some material first introduced in the supplements Shockwave, Battlefields, and Ogre Reinforcement Pack.

* [Scenarios](http://www.sjgames.com/ogre/products/ogre6e/img/ogre_scenarios.pdf)

* [Reference sheet](http://www.sjgames.com/ogre/products/ogre6e/img/ogre_ref_sheet.pdf)

### Main repository

`fork-n-play/gsv` has unlimited players for game and is realtime.

* `master` – Empty, original repository  
  - Should contain `js` scripts too so I can change gh-pages and update new scripts from master.
* `gh-pages` – Two API calls:
  - [`GET /repos/:owner/:repo`](https://developer.github.com/v3/repos/#get) shows `forks_count` (hosted games).
  - [`GET /repos/:owner/:repo/forks`](https://developer.github.com/v3/repos/forks/#list-forks) shows games along with `forks_count` (number of players) and `open_issues_count` (pending moves).

### Options

- Fork `fork-n-play/gsv` to host a galaxy (or make your own variant).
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
