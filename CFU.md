### CAW

**Cybernetic Attack Warfare**

> The ultimate development of the tank-type weapon was the **Cybernetic Attack Vehicle**. 

Distributed Ogre<sup>®</sup> upon Git, Future Armored Tank Warfare.  
(The image of the Ogre is registered trademarks. http://www.sjgames.com/general/online_policy.html)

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

### Entities

#### Cyberanks

* IMU – Independent Mobile Units.
* CFU – Cybernetic Offensive Unit.
* APT – Atomic-Powered Treads (90Km/h).
* BPC – Meters of biphase carbide armor.

### Scenario

Cybernetic fighting unit on a strategic command post guarded by an armor battalion.

* **Ogre Mark III** Offense  

* **Armor Battalion** Defense  
  20 Squads of infantry  
  12 Armor Units  
  1 Command Post
  0 Cruise Missiles  

* **Conditions**  
  1. Offense complete victory (all destroyed)  
  1. Offense victory (CP out and escape)  
  1. Offense marginal victory (CP and CFU out)
  1. Defense marginal victory (CP ok and CFU escape)
  1. Defense victory (CP ok and CFU out)  
  1. Defense complete victory (CP and 30 units ok and CFU out)

### Units

* Name/Image
* Operationl/Disabled flag
* Attack
* Range
* Movement
* Defense

#### Types

* INF – Infantry  
  

* HVY – Heavy Tank  
  Off, Def, Mov  

* MSL – Missile Tank  
  Def, Mis  

* LT – Light Tank  
  Scout ½  

* SHVY – Superheavy Tank  
  Split 2*

* HWZ – Howitzer  
  Heavy missile cannon 2*  

* MHWZ – Mobile Howitzer  
  Mobile missile cannon 2*

* GEV – Ground Effect Vehicle  
  Cross water, move twice

* LGEV – Light GEV  
  One man hovercraft

* GEVPC – Hovercraft personnel carrier  
  Three squads of infantry

### Map

* Geomorphic
* Overlays

#### Biomes

* Roads (no terrain penalty)
* Damaged Towns and forests (cut Roads)
* Rubble (swamps)
* Ridges (block some movement, not fire)
* Streams (Slow some movement, not fire)

### Main repository

`fork-n-play/dog` has unlimited players for game and is realtime.

* `master` – Empty, original repository  
  - Should contain `js` scripts too so I can change gh-pages and update new scripts from master.  

* `gh-pages` – Two API calls:
  - [`GET /repos/:owner/:repo`](https://developer.github.com/v3/repos/#get) shows `forks_count` (hosted games).
  - [`GET /repos/:owner/:repo/forks`](https://developer.github.com/v3/repos/forks/#list-forks) shows games along with `forks_count` (number of players) and `https://api.github.com/repos/:username/:reponame/pulls` (pending moves).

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