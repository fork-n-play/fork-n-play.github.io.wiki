- [Conversions](#conversions)
- [Board tile](#board-tile)
- [Space](#space)

## Conversions

- Monopoly: Gitopoly

**GAME**  
- Token: [Octodex](https://octodex.github.com/)  
- Money: Stars

**PROPERTIES**
- Street Group: Language
- Property: Repository

**PROPERTIES PRICES**
- Rent: Give Stars
- Cost: Maintained
- Mortgage: Unmaintained
- House: Branch
- Hotel: Wiki

**UTILITIES**
- Electricity: Database
- Water: Server

**RAILROADS & TAXES**
- Railroad: Software Package
- Tax: Build Failure

**CORNERS**
- Jail: Bug
- Go to Jail: Fatal Error
- Go: Release
- Free Parking: Milestone

**CARDS**
- Chances: Issues
- Community Chest: Pull Requests

To get and loose stars blame: forks, code reviews, merges, rebases, squashes

- Collect: Get Stars
- Pay: Loose Stars
- Jail: Bug
- Advance: Commit

## Board tile

**Spaces**

|Repositories|Corner|Packages|Pull Requests<br>Issues|Database<br>Server|Build Failure|Total spaces|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|0|1|0|1|1|0|3|
|1|1|0|1|0|1|4|
|2|1|1|2|0|0|6|
|3|1|1|2|1|0|8|
|4|1|1|2|1|1|10|
|5|1|1|2|0|1|10|
|6|1|1|1|1|0|10|

![Tile templates](https://docs.google.com/drawings/d/e/2PACX-1vRsBZ1EM0NwAZmjogOapT-14_DAGZxjV0sq6BTPRMgK3c6oLCLnh9DFft6jgOqJYfmJ8wJmPDjG25hw/pub?w=642&h=451)

![Tile queque](https://docs.google.com/drawings/d/e/2PACX-1vSKFRKcvJCLtxxTqdj7uIRbC0ur3zTvYH_RBKJ9nyg6Iy2witXEvWx5Th1TW4brjDqnfzoORaoFe9dQ/pub?w=775&h=100)

**Colors**

- YAML file: https://github.com/github/linguist/blob/master/lib/linguist/languages.yml
- Json file: https://github.com/ozh/github-colors/blob/master/colors.json

## Space

### Properties

**Title deed**

- **`name`** (string)  
  Repository name.

- **`maintained`** (number)  
  Star cost to keep the repository maintained.

- **`rent`** (number)  
  Stars collected by the owner when a player land.  
  Unmaintained repositories collects no stars.  
  Double this rent if group owned.

- **`building`** (number)  
  Star cost to add a branch.  
  Star cost to add a wiki if there are four branches.

- **`unmaintained`** (number)  
  Stars collected by the owner if kept unmaintained.  
  Collects no rent.

- **`branches[1-4]`** (array)  
  Stars collected by the owner when a player land, if repository has branches.

- **`wiki`** (number)  
  Stars collected by the owner when a player land, if repository has a wiki.

**Software packages**

- **`rent`** (number)  
  Rent starts at 25★, then doubles for every other software package owned.

- **`maintained`** (number)  
  Star cost to keep software package maintained (200★).

- **`unmaintained`** (number)  
  Stars collected by the owner if kept unmaintained (100★).  
  Collects no rent.

**Build failure**

- Pay 75★
- Pay 200★

**Utility (server, database)**

- **`rent`** (number)  
  Roll x 4 for one utility kind owner.  
  Roll x 10 if both utilities kind owned.

- **`maintain`** (number)  
  Star cost to maintain server or database (150★).

- **`unmaintained`** (number)  
  Stars collected by the owner if kept unmaintained (75★).  
  Collects no rent.

### Corners

**Mailestone**

- Take no action.

**Release**

- Collect 200★ every time landing or passing a release.

**Fatal error**

- You go to bug fixing.

**Bug fixing**

- You fix the bug if you throw double on the next 3 turns.
- You fix the bug if you pay 50★.
- You fix the bug after 3 turns spent fixing.
