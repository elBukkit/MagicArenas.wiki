# MagicArenas

MagicArenas is a simple yet powerful arena/dueling plugin integrated with Magic.

There is currently not much documentation- I will work on that! In the meantime, if you want to try out the plugin feel free, the tab-completion should be helpful. "/area" is the main command.

## Command Usage

Quick example of how to set up an arena:

```
# do this in the center of the spleef arena
/arena create spleef
# do this in as many places as you want players to spawn
# alternately, you can set up a randomized location - but I forget the command offhand :)
/arena configure spleef add spawn
# do this in the lobby - you can set up separate "prize rooms" for the winners if you want
/arena configure spleef lobby
/arena configure spleef win
/arena configure spleef lose
/arena configure spleef exit
```

## Signs

Simple signs can be set up to allow players to leave and join matches, as well as create a player-skull leaderboard:

```
[Arena]
Join
spleef

[Arena]
Leave

[Arena]
Leaderboard
spleef

```

The last one should be a wall sign, and requires some space - 8 blocks above and one to the right. It will build a sign and skull leaderboard showing the top-ranking players in the arena.

## WGCustomFlags

The WGCustomFlags plugin is extremely useful in limiting spell casting in an arena. Some examples:

```
# Only allow certain categories of spells
/region flag spleef blocked-spell-categories master,engineering
# allow all spells to bypass build checks
/region flag spleef allowed-spells *
```

Or you can block by wand:

```
# Only allow a certain kind of wand
/region flag spleef allowed-spells *
/region flag spleef blocked-wands *
/region flag spleef allowed-wands spleef
```

## Download

Dev builds of MagicArenas can be downloaded from the [elMakers CI server](http://jenkins.elmakers.com/job/MagicArenas/).