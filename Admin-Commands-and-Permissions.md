# Admin Commands

    **/dueladmin create [duelarenaname]** - creates a duel arena with the given name
    /dueladmin list - list the duel arenas
    /dueladmin remove - remove a duel arena
    /dueladmin addkill [player] - adds a player kill (for testing mysql stats)
    /dueladmin adddeath [player] - adds a player death (for testing mysql stats)
    /dueladmin setspawnpoint1 [duelarenaname] - Sets the spawnpoint of the first player in a duel.
    /dueladmin setspawnpoint2 [duelarenaname] - Sets the spawnpoint of the second player in a duel.

***

# Admin permissions

**duelme.admin.*** - allows access to all permission nodes below

* duelme.admin.info - allows a player to view the info for the duel admin commands
    duelme.admin.create - allows a player to create a duel arena
    duelme.admin.set - allows a player to set locations for the arena
    duelme.admin.remove - allows a player to remove an arena
    duelme.admin.list - allows a player to list the duel arenas
    duelme.admin.addkill - allows a player to add a kill to the stats
    duelme.admin.adddeath - allows a player to add a death to the stats
    duelme.admin.setspawnpoint1 - Allows a player to set the first spawnpoint for a duel arena
    duelme.admin.setspawnpoint2 - Allows a player to set the second spawnpoint for a duel arena
