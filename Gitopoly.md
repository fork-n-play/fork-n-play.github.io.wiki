- [Conversions](#conversions)
- [Board tile](#board-tile)
- [Space](#space)

## Conversions

**Game**

|Monopoly|Gitopoly|
|:--|:--|
|Token|Avatar|
|Money|Stars|

**Board**

|Monopoly|Gitopoly|
|:--|:--|
|Street Group|Language|
|Property|Repository|

**Utilities**

|Monopoly|Gitopoly|
|:--|:--|
|Electricity|Database|
|Water|Server|

**Railroads & taxes**

|Monopoly|Gitopoly|
|:--|:--|
|Railroad|Software Package|
|Tax|Build Failure|

**Corners**

|Monopoly|Gitopoly|
|:--|:--|
|Jail|Bug|
|Go to Jail|Fatal Error|
|Go|Release|
|Free Parking|Milestone|

**Cards**

|Monopoly|Gitopoly|
|:--|:--|
|Chances|Issues|
|Community Chest|Pull Requests|

To get and loose stars blame: forks, code reviews, merges, rebases, squashes

|Monopoly|Gitopoly|
|:--|:--|
|Collect|Get Stars|
|Pay|Loose Stars|
|jail|Bug|
|Advance|Commit|

**Properties Prices**

|Monopoly|Gitopoly|
|:--|:--|
|Rent|Give Stars|
|Cost|Maintained|
|Mortgage|Unmaintained|
|House|Branch|
|Hotel|Wiki|

## Board tile

**Spaces**

|Repos|Spaces|
|:-:|:-:|
|6|10|
|5|10|
|4|10|
|3|8|
|2|6|
|1|4|
|0|3|

**Normal (10)**

|Repos|Corner|Packages|Pull Requests<br>Issues|Database<br>Server|Build Failure|
|:-:|:-:|:-:|:-:|:-:|:-:|
|4|1|1|2|1|1|
|5|1|1|2|0|1|
|6|1|1|1|1|0|

**Odd**

|Repos|Corner|Packages|Pull Requests<br>Issues|Database<br>Server|Build Failure|
|:-:|:-:|:-:|:-:|:-:|:-:|
|1|1|1|2|1|1|
|2|1|1|2|0|1|
|3|1|1|1|1|0|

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

### Bild failure

- Pay 75★
- Pay 200★
