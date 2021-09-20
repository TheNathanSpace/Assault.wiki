# How to play!

When playing assault your objective is to defend your star and take your opponents.

## Building round

In the first round which lasts 3 minutes by default, you will have time to purchase blocks for defence using a pool of 100 coins. You then have to place a defence to protect your star against the enemy team.

## Attacking

When attacking you have 8 minutes (unless pre game an option was selected to have unlimited time) to capture the star. When doing so you spawn on the Northern side of the map and have to go to the defenders base and stand on the star, upon doing so you complete the round. You have an amount of coins which is going up constantly allowing you to purchase blocks, tools, potions, & weapons. Emeralds also spawn in a predetermined location in the map which spawns emeralds every 20 seconds*, when you have 4 emeralds you can purchase obsidian or TnT. You also get 'gamer points' for getting kills, you can then spend these on team wide buffs at the buff NPC. After a while you can toggle your vote to forfeit by running /forfeit. If a majority is reached your team will admit to losing.

## Defending

When defending you get a constant supply of money as is the attacker, and have access to emeralds too. Your objective however is to hinder or prevent the capture of the star, you can do this by PvP, placing blocks, or even playing mind games with them.

## Who Wins?
There are two methods of winning in the current game: If pregame you select the first to 5 Stars modifier then the first team to gain 5 stars will win. Otherwise by default the team that has scored in the least time wins!

*\ This value is configurable but the default remains per 20 seconds.

## Modifiers

There are a few modifiers that change gameplay. Players vote for modifiers before the building phase starts. To be enabled, a modifier must have 2/3 of the total player's votes.

### Unlimited Time

This modifier removes the normal attack round time limit (default of 8 minutes). Attack rounds will never end unless the star is captured or a team forfeits or disconnects.

### First to 5 Stars

This modifier makes it so attackers must reach the defender star five times instead of just once. The attack round time limit can be set separately for when this is enabled with `first_to_five_stars_time_limit`.

## Commands

`assaulthelp`: Explains commands.

`all <message>`: Send a chat message to everybody in the game (both teams).

`respawn`: Kills your player and respawns you (useful if you're stuck).

`forfeit`: Toggles your vote for your team to forfeit.

`assaultadmin`: A developer utility command I use for testing.

 - `assaultadmin attack`: Start the attack phase (while in the building phase).

 - `assaultadmin [coins/gp] <amount>`: Add coins or GP to your player.

Command permissions are simple: `assault.command.[command_name]`.