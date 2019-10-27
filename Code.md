### Skript
You may copy and edit our Skript to make it your own. However, **you must not** repost this or the edited version of our Skript as your own.

`#-------------------------------------------------------#
# A simple skript to make LuckPerms easier!
#-------------------------------------------------------#
command /simpleluckperms [<text>]:
	aliases: /slp
	trigger:
		if arg 1 is "help":
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7SLP Help Menu"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send ""
			send "&3> &a/slp"
			send "&3> &a/slp help"
			send "&3> &a/group"
			send "&3> &a/group help
			send "&3> &a/group create <name>"
			send "&3> &a/group remove <name>"
			send "&3> &a/track"
			send "&3> &a/track help
			send "&3> &a/track create <name>"
			send "&3> &a/track remove <name>"
			send "&3> &a/promote <player> <track>"
			send "&3> &a/demote <player> <track>"
			send ""
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7SLP Help Menu"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
		if arg 1 is not set:
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7GSLP Help Menu"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send ""
			send "&3> &a/slp"
			send "&3> &a/slp help"
			send "&3> &a/group"
			send "&3> &a/group help
			send "&3> &a/group create <name>"
			send "&3> &a/group remove <name>"
			send "&3> &a/rank <player> <rank>"
			send "&3> &a/unrank <player> <rank>"
			send "&3> &a/track"
			send "&3> &a/track help"
			send "&3> &a/track create <name>"
			send "&3> &a/track remove <name>"
			send "&3> &a/promote <player> <track>"
			send "&3> &a/demote <player> <track>"
			send ""
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7SLP Help Menu"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
command /track [<text>] [<text>]:
	trigger:
		if arg 1 is "help":
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Track Command Help"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send ""
			send "&3> &a/track help"
			send "&3> &a/track create <name>"
			send "&3> &a/track remove <name>"
			send "&3> &a/promote <player> <track>"
			send "&3> &a/demote <player> <track>"
			send ""
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Track Command Help"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
		if arg 1 is "create":
			if arg 2 is set:
				make player execute command "/lp createtrack %arg 2%"
		if arg 1 is "remove":
			if arg 2 is set:
				make player execute command "/lp deletetrack %arg 2%"
command /promote [<player>] [<text>]:
	description: Easily promote players using LuckPerms with this command!
	permission: slp.promote
	trigger:
		if arg 1 is not set:
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Please specify a player and a track to promote to!"
		else:
			make player execute command "/lp user %arg 1% promote %arg 2%"
command /demote [<player>] [<text>]:
	description: Easily demote players using LuckPerms with this command!
	permission: slp.demote
	trigger:
		if arg 1 is not set:
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Please specify a player and track to demote to!"
		else:
			make player execute command "/lp user %arg 1% demote %arg 2%"
command /rank [<player>] [<text>]:
	description: Easily rank players using LuckPerms with this command!
	permission: slp.rank
	trigger:
		if arg 1 is not set:
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Please specify a player and a group!"
		else:
			make player execute command "/lp user %arg 1% parent set %arg 2%"
command /unrank [<player> <text>]:
	description: Easily remove players ranks using LuckPerms with this command!
	permission: slp.unrank
	trigger:
		if arg 1 is not set:
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Please specify a player and a group!"
		else:
			make player execute command "/lp user %arg 1% parent remove %arg 2%"
command /group [<text>] [<text>]:
	description: Create and remove groups using LuckPerms with this command!
	permission: slp.group
	trigger:
		if arg 1 is not set:
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Group Command Help"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send ""
			send "&3> &a/group help"
			send "&3> &a/group create <name>"
			send "&3> &a/group remove <name>"
			send ""
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Group Command Help"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
		if arg 1 is "help":
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Group Command Help"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send ""
			send "&3> &a/group help"
			send "&3> &a/group create <name>"
			send "&3> &a/group remove <name>"
			send ""
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Group Command Help"
			send "&7&l[&9&lSimple&b&lL&3&lP&7&l] &7Running &bSimpleLuckPerms v1.2"
		if arg 1 is "create":
			if arg 2 is set:
				make player execute command "/lp creategroup %arg 2%"
		if arg 1 is "remove":
			if arg 2 is set:
				make player execute command "/lp deletegroup %arg 2%"
#-------------------------------------------------------#
# Skripted by notblueblob67!
#-------------------------------------------------------#`