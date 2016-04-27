**GIT Football League**  
American Football on Git with [Blood Bowl](http://www.bloodbowlonline.com/LivingRulebook5.pdf) attitude.

###### Table of contents

* [Players](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#players)
* [Playbook](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#playbook)
* [Teams](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#teams)
* [Generate League](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#generate-league)
* [Generate Team](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#generate-team)
* [Main repository](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#main-repository)
* [Story](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#story)
* [Flow](https://github.com/fork-n-play/fork-n-play.github.io/wiki/GFL#flow)

**www.managerzone.com**

* Leagues
* Earnings
* Training
* **Degrade!**
* **Maxed!**
* Stadiums
* Coaches ?
* Market

## Players

**Roles**

* Blitzers
* Catchers
* Throwers
* Linemen

**Races**

* Humans
* Elves
* Orcs
* Dwarfs
* Undeads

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
    * Week record of something (points scored, yard passed/gained, blocks etc)

* **Player level**
  * 0–5 Rookie
  * 6–15 Experienced
  * 16–30 Veteran
  * 31–50 Emerging Star
  * 51–75 Star
  * 76–175 Super Star
  * 176+ Legend

### Playbook

A play means a formation, variables and roles.  
You need at least 1 offensive, 1 defensive, 1 kick, 1 punt default plays.  
Default playbook has no plays, you create and commit.  
All plays are visible (anonymous?) (without variabile), pick any and adopt.  

**Variables**

By default every variabile is at `any`.

* W-L-T
* time
* position
* down
* to go

#### Offense

**Run**

Off keys: Line blocks, C snap, QB handoff or toss, FB, RB.
Def keys: Line blocks, LB, DB, S.

* Inside / Outside / End
* Right / Left
* Runner (QB, FB, RB, END)
* Delay (Fake pass)

**Pass**

Off keys: Pass rush, C snap, QB throw, Receiver.
Def keys: Pass rush, DB, LB, S.

* Screen / Quick / Short / Long
* Routes (Hook, In, Out, Slant, Post/Corner, Stop & Go) 
* Receivers order

**Formations**

* Ends (Tight, Split)
* Backs (1/2/3, i formation, pro set, T, Wing)
* Snap (short/long) 

#### Defense

**Formation**

* 3-4 4
* 4-3 4
* 5-2 4
* 5-3 3
* 5-4 2
* 5-5 1

**Assignments**

* Line Man: Push / Rush / Block.
* Line Backer: Blitz / Block / Area / Men.
* Back: Blitz / Zone / Man / Prevent.

### Trainings

**Improve characteristic**

Select a characteristic or a skill for every player to develop between matches.  

**Maxings**

every characteristic maturation take race's probability for the characteristic and check the first number seeded by player last commit's SHA (even/odd).  
If its maxed, write on player file (public).

**Degrade characteristic**

After reaching race's limit age, every birthday (at match) check for degrade.

## Teams

* Cheerleader
* Healer
* Assistant coaches

## Main repository

`fork-n-play/gfl` has unlimited players in massive leagues (or small divisions) and is match-based.

#### `master`

Empty, original repository, should contain `js` scripts too so I can change gh-pages and update new scripts from master.
```
core/
  scripts/
    init.js
    jsoneditor.js
    
  styles/
    style.css
  json/
    core-schema.json
players/
  petrosh/
    1.json
    2.json
    ...
  giampiex/
    1.json
    2.json
    ...
teams/
  petrosh/
    team.json
    history.json
    roster.json
    strategy.json
  giampiex/
    team.json
    history.json
    roster.json
    strategy.json
leagues/
  petrosh-league/
    league.json
    rank.json
    rounds/
      YYYY-MM-DD/
        petrosh.giampiex.json
```

**Folders and Files**

* `system/`:  
  generated: by the owner.  
  commit: **`core.json`** **`templates.json`** **`script.js`**

* `players/`: Folder `username/`  
  seeded: by `username`, his last team commit `SHA` and player number.  
  generated: at team generations, Senior and Youth type, you can sell (fixed price) and buy.  
  files:
    * `1.json` name, born, stats, maxing?  
      modified on match: evolution, aging, stats, matches
  
* `teams/`: Folder `username/`  
  seeded: by `username` + `JSON.stringify(team-config)`.  
  generated: at team generation.  
  files:
    * `team.json` modified on team page
    * `strategy.json` modified on playbook, roster pages
    * `history.json` modified on match: matches, stats

* `leagues/league/league.json`: stats  
  generated: at league generation  
  modified: never?

* `leagues/league/calendar.json`: stats  
  generated: at league generation  
  modified: never?  
  commit: check rank and generate a match every n days

* `leagues/league/rank.json`: Rank of this league, has participants list  
  generated: empty at league generation  
  modified: every match and when a player join the league (join commit)

* `leagues/league/rounds/`: Folder `YYYY-MM-DD` 
  seeded: by player's teams last commit SHA.  
  generated: on script at first match commit  
  files:
    * `username1.username2.json`: plays, summary

#### `gh-pages`

**Pages as guest**

```
index.html
README.md
/
  index.html
  owner/
    index.html
login/
  index.html
league/
  index.html
  setup/
    index.html
match/
  index.html
team/
  index.html
  setup/
    index.html
  strategy/
    index.html
player/
  index.html
  setup/
    index.html
```

* League: League page.  
  * Show league stats
  * Show rounds list with links at past rounds
  * Show ranks with team links

* Round: Round page.
  * list of matches with link (view/hide scores)

* Team: Team page.
  * stats (team file)
  * players: team strategy file point to players folder
  * matches: team history file

* Player: Player page.
  * stats: player and history file
  * team and matches: history file
  * buy/sold: history file

* Match: Match page.
  * stats (match file)
  * team links (match file)
  * player links (match file)

**Pages as owner**

* League: League page.  
  * Show league stats
  * Show rounds list with links at past rounds
  * Show ranks with team links
  * If not playing and league accept entry, ask to join

* Round: Round page.
  * list of matches with link (view/hide scores)

* Team: Team page.
  * stats (team file)
  * players: team roster file point to players folder
  * matches: team history file

* Player: Player page.
  * stats: player file
  * team and matches: player file
  * buy/sold: player file

* Match: Match page with a match file.
  * stats (match file)
  * team links (match file)
  * player links (match file)

* Match: Match page with past date and no match file.
  * Match is played
  * Commit:
    * match file
    * teams history file
    * players history file

**Two API calls**
- [**`GET /repos/:owner/:repo`**](https://developer.github.com/v3/repos/#get) shows `forks_count` (hosted games).
- [**`GET /repos/:owner/:repo/forks`**](https://developer.github.com/v3/repos/forks/#list-forks) shows games along with `forks_count` (number of players, must know if more players needed) and `open_issues_count` (pending moves).

## Generate League

**Core file**

* League  
  * name (create folder)
  * days between rounds (1+)
  * start on `YYYY-MM-DD`
  * stop on `YYYY-MM-DD` (calculate rounds)
  * Conditions to join (should be even teams or somebody rest)
    * joining in the middle is possible?
    * W-L-T
    * created_at
    * manually accept
* Rolls
* Player gauges  
  * Characteristics (MA, ST, etc.)
  * Skills
  * Physical stats (age, weight, etc.)
* Team gauges
  * Plays
  * Roster

**Templates**

* Race
  * Range for characteristics
  * Probability of maxing for characteristics
  * Race limits

## Generate Team

* Select race: Template > team file + player files
* Join league: if accepted > leagues/league/rank.json
* Select roles for and plays > strategy file.

## Match

Kick off: `YYYY-MM-DDTHH:MM:SSZ`  
Generated: at match page opening by **ANY** owner, and kickoff is past.

* Read first commit of team's files `until=YYYY-MM-DDTHH:MM:SSZ` (got 2 SHA).
* Read SHA files and resolve seeding with a random number.
* Commit match file, modify teams history files, modify player files.

## Story

You fork and are ready to generate your team and get the playbook ready for next match.  
You'll play against a team of about your same record 12-4-2.  
Buy and sell players, train youths and prepare the next match.  

### Options

- Fork `fork-n-play/gfl` to host your leagues (or make your own variant).
- Fork some `xxxxxx/gfl` to join any league.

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

Second player join and created a team.

1. I find a pull request in my `xxxxxx/gfl` from `yyyyyy` so I merge (closed issue?).  
1. League is found running (start dat is past) and with enough teams: commit empty round folder

#### `yyyyyy`

1. On main site I see a fork (league) with `forks_count: 1` (need 1 more player) and "click-it".
1. I go on `xxxxxx/gfl` and find the game is waiting for 1 more player, and "fork-n-play".
1. I fork `xxxxxx/gfl` and got `yyyyyy/gfl`, I edit `gh-pages/README.md` with my team profile to build site.
1. Create personal token at https://github.com/settings/tokens and copy it.
1. Access to gh-pages and paste the token.
1. Site find a league and a team, ask for second team.
1. Generate team and pull request (issue) to `xxxxxx/gfl`.  
(site wait for match time)

#### Anybody (Own page)

1. On my gh-pages I see the match has been played: I "click it".
1. Site find no match file and play it.
1. You made a commit.