The scripts are run every time you are prompted to choose an ability in a pet battle.
Instead of choosing an ability, the script will run, from top to bottom, and an ability will be selected. Each script action should go on its own line.

# Actions
Script actions will cause something to happen - usually this is selecting an ability, but support is also provided for passing, forfeiting, swapping pets and more. For a full list of actions and action details, see [API Actions](https://github.com/DengSir/tdBattlePetScript/wiki/API#actions).

A simple script containing an action could look like this:
```
ability(Moonfire)
```
This script will select and use the ability "Moonfire" every time. If the ability cannot be used (eg its on cooldown) then the line will be skipped. As there are no other lines, we have reached the end of the script and therefore nothing else will happen - you will have to manually choose an ability to use!

Lets improve the script:
