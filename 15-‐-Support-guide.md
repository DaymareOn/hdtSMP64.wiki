# Support guide

This page is for the people who answer FSMP questions on Nexus and Discord. Each answer is short and links to the page that holds the details, so the answer can be pasted as it is.

# Choosing a file

## "Which file do I download?"
The stable file: the one named **FSMP** followed by a version number. **FSMP Beta** is the release candidate, for players who want the next version now. Never both at once. Details: [Which file do I download?](02-‐-Installation#which-file-do-i-download)

## "What is FSMP Beta? Is it safe to use?"
It is the release candidate: the build that becomes the next stable version once it has been tried. A player who meets a problem with it goes back to the stable file and reports the problem (see [A problem with the release candidate](#a-problem-with-the-release-candidate) below). What it changes: [Changelog](10-‐-Changelog).

## "Should I take the release candidate?"
Only for one of its fixes. The [Changelog](10-‐-Changelog) lists them under **Bug Fixes** and **VR**. The lines under **For mod authors and plugin developers** change nothing in game: a player has nothing to do about them.

## "Which version does this player have?"
Ask for the version shown by their mod manager, or for the first line of their `hdtSMP64.log`: see [Which version do I have?](02-‐-Installation#which-version-do-i-have). The in-game menu does not show whether the build is a release candidate.

# Common problems

## "FSMP does not load on VR with the release candidate"
The release candidate needs VR Address Library **0.207.0 or later**. FSMP shows a message naming the version to install. See [Requirements](02-‐-Installation#requirements).

## "The FSMP menu does not show"
The menu is drawn by the [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352), which the player installs separately. If the framework is installed and the FSMP pages still do not show, the cause can be that SKSE loaded FSMP before the framework: the release candidate fixes that case. See [The FSMP config menu](03-‐-The-FSMP-config-menu).

## "I get lots of popups when the game starts"
If they say "This tag isn't set in the loading file", they come from an old SkyUI MCM: the one of an FSMP before 3.0.4, or the separate FSMP MCM mod. FSMP 3.5.0 and FSMP 4 do not show them. See [I get lots of popups when I start the game](02-‐-Installation#i-get-lots-of-popups-when-i-start-the-game).

## "Physics are broken on one armor, hair or body"
The cause is almost always that mod's physics files. The player runs `smp report` in the console: see [Validating your mods with smp report](11-‐-Validating-your-mods-with-smp-report).

## A problem with the release candidate
The player installs the stable file in its place, checks whether the problem is gone, and reports it on GitHub with the release candidate's version and the logs: see [How to do a bug report?](05-‐-Solving-problems#how-to-do-a-bug-report).
