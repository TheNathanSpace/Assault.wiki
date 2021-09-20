# How to Play!

The premise of Assault is two opposing teams build defenses around their base, then take turns assaulting each other’s bases. When the game starts, you’ll be assigned to one of two teams. The game takes place over two phases, the Building phase and Attacking phase.

## Building Phase

During the Building phase, both teams build their defenses at the same time. Each player starts with 100 coins (configurable), which they can use to buy blocks to defend their base. The objective of the attackers is to get to your Nether Star, so focus your defenses around protecting that.

The Building phase lasts for 3 minutes (configurable). When the Building phase is done, the Attacking phase begins!

## Attacking Phase

During the Attacking phase, each team defends their Nether Star while the opposing team attacks them, one at a time. The attacking team's goal is to reach the Nether Star. After all rounds are completed, the team with the fastest attacking time wins!

### Resources

#### Coins
- Every player gets 8 coins every 5 seconds.
- Players also get coins by killing players on the enemy team.
- Coins are used to purchase items from the NPC item shop. Items can be used for combat, utility, or bolstering defenses.

#### Gamer Points (GP)
- Gamer Points are shared among the entire attacking team.
- Attackers get 1 GP when they kill a defender, which is deposited into the team GP bank. Gamer Points can be used by anyone on the team to purchase team-wide buffs from the NPC team buff shop. Defenders do not get GP.

##### Team Buffs

 - Haste (II)
 - Speed (II)
 - Healing (Regeneration II)
 - Protection (I)
 - Sharpness (I)
 - Double Jump

#### Emeralds
- Emeralds spawn every 20 seconds (configurable) at specific points on the map.
- Players can pick up emeralds and use them to purchase very powerful items: obsidian and TNT.

### Other

- Attacking rounds last 8 minutes (configurable).
- Players can vote to forfeit using the `/forfeit` command. If >2/3 of the team has voted to forfeit, the round will end.
- Tools stay with you when you die/respawn—you only need to buy them once. You can upgrade axes and pickaxes with coins in the item shop, and they're downgraded when you die.
- Players cannot enter off-limit areas, including enemy spawn areas and map bases that their team shouldn't be in.
- Combat type (1.8 vs. 1.9+) depends on the server's version.

## Modifiers

There are a few modifiers that change gameplay. Players vote for modifiers before the building phase starts. To be enabled, a modifier must have >1/2 of the total player's votes.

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