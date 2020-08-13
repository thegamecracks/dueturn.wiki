## Introduction
Dueturn is a turn-based combat system that displays its battles in the terminal. The user can integrate this battle engine into their own games and use the additional modules available to design an RPG.
## Basics
The fundamental object in Dueturn is the `Fighter`. The fighter is what sends and receives moves from other fighters.
To set up a battle between two fighters, the `BattleEnvironment` object is used. This provides the fighters with a battle environment containing a set of multipliers that affects the fighters' performances (and optionally some custom data). The `begin_battle` method starts a fight between two given fighters. Using the context manager syntax, every battle that the BattleEnvironment hosts can have their data and multipliers isolated, allowing custom code to modify those variables.
Example:
```py
with BattleEnvironment(fighters=[player_fighter, boss]) as battle:
    battle.begin_battle(player_fighter, boss)
```
# To be completed