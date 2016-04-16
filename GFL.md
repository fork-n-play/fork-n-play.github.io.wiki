**GIT Football League**  
American Football on Git with [Blood Bowl](http://www.bloodbowlonline.com/LivingRulebook5.pdf) attitude.

* [Players](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#players)
* [League](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#league)
* [Team](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#teams)
* [Story](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#story)
* [Flow](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#flow)

*www.managerzone.com*

* Leagues
* Earnings
* Training
* **Degrado!**
* **Maxati!**
* Stadiums
* Coaches ?
* Market

## Players

**Roles**

* Blitzers
* Catchers
* Throwers
* Linemen

**Actions**

* Move
* Block
* Blitz (Move + Block)
* Pass

**Characteristics**

* **Movement Allowance (MA)**  
  This shows the number of squares the player may move in a turn.

* **Strength (ST)**  
  A player’s Strength represents how physically powerful he is, and is used to block opponents.

* **Agility (AG)**  
  The higher a player’s agility, the more likely they are to be able to avoid tackles attempted by other players, accurately throw the ball, and catch a ball that is thrown to them.

* **Armour Value (AV)**  
  This shows the amount of armour the player is wearing. The higher the number, the more armour the player has on.

* **Skills**  
  In addition to their characteristics, a player may have one or more skills, which represent special talents or abilities.  
  * Block
  * Catch
  * Dodge
  * Pass
  * Sure Hands

**Star Player Points**

* **Star Player Point (SPP)**  
  * 1 Passing completion
  * 2 Casualty
  * 2 Interception
  * 3 Touchdown
  * 5 MVP
    * 0–5 Rookie
    * 6–15 Experienced
    * 16–30 Veteran
    * 31–50 Emerging Star
    * 51–75 Star
    * 76–175 Super Star
    * 176+ Legend

### Trainings

* Improve characteristic
* Degrade characteristic
* Earn Skill

**Races**

* Humans
* Elves
* Orcs
* Dwarfs
* Undeads

## Teams

* Cheerleader
* Healer
* Assistent coaches

## Main repository

`fork-n-play/gfl` has unlimited players in a massive league and is week-based.

* `master` – Empty, original repository
  Should contain `js` scripts too so I can change gh-pages and update new scripts from master.
* `gh-pages` – Two API calls:
  * `GET /repos/:owner/:repo` shows `forks_count` (hosted games).
  * `GET /repos/:owner/:repo/forks` shows games along with `forks_count` (number of players, must know if more players needed) and `open_issues_count` (pending moves).

## Story

You fork and are ready to generate your team and get the playbook ready for next match.  
You'll play against a team of about your same record 12-4-2.  
Buy and sell players, train youths and prepare the next match.  

### Options

- Fork `fork-n-play/gfl` to host a league (or make your own variant).
- Fork some `xxxxxx/gfl` to join a league.

## Flow

#### `xxxxxx`

1. On main site I see "fork-n-play".
1. I fork `fork-n-play/gfl` and got `xxxxxx/gfl`, I edit `gh-pages/README.md` with my league profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Open my gh-pages and paste the token.
1. Site find no league, ask for league generation.
1. Generate league and commit (issue?).  
1. Site find no team, ask for team generation.
1. Generate team and commit.
1. Site wait for second team.