## Commands
| Permission    | Command       |
| ------------- | ------------- |
| command.help | /help, /help \<command\> |
| command.reload | /reload |

## Permission Commands

| Permission    | Command       |
| ------------- | ------------- |
| permissions.user.addgroup | /perms user addgroup |
| permissions.user.removegroup | /perms user removegroup |
| permissions.user.addperm | /perms user addperm |
| permissions.user.removeperm | /perms user removeperm |
| permissions.group.create | /perms group create |
| permissions.group.delete | /perms group delete |
| permissions.group.addinherit | /perms group addinherit |
| permissions.group.removeinherit | /perms group removeinherit |
| permissions.group.addperm | /perms group addperm |
| permissions.group.removeperm | /perms group removeperm |
| permissions.manage.reload | /perms reload |

## DM Permissions

**Give Powers**
| Permission    |
| ------------- |
| playerdm.login |
| playerdm.forcelogin |
| playerdm.logout |
| dm.give.gold |
| dm.give.xp |
| dm.give.level |
| dm.give.alignment |
| dm.give.item |

**Spawn Powers**
| Permission    |
| ------------- |
| dm.spawn |

**Multi Object Powers**
| Permission    |
| ------------- |
| dm.heal |
| dm.kill |
| dm.invulnerable |
| dm.forcerest |
| dm.immortal |
| dm.limbo |
| dm.toggleai |

**Single Object Powers**
| Permission    |
| ------------- |
| dm.goto |
| dm.possess |
| dm.possess.full |
| dm.lock.toggle |
| dm.trap.disable |

**Misc Powers**
| Permission    |
| ------------- |
| dm.jump |
| dm.jump.allplayers |
| dm.changedifficulty |
| dm.viewinventory |
| dm.spawntrap |

**Local Variable**
| Permission    |
| ------------- |
| dm.local.get |
| dm.local.set |
| dm.local.dump |

**DM Commands**
| Permission    |
| ------------- |
| dm.appear |
| dm.disappear |
| dm.faction.set |
| dm.faction.getreputation |
| dm.faction.setreputation |
| dm.takeitem |
| dm.setstat |
| dm.time.settime |
| dm.time.setdate |

## DM Permission Selectors

For DM powers that target an object, you can further restrict a DM power to a specific type of object.

E.g. To only allow a DM to kill creatures, and not players, you can grant the permission:
`dm.kill.creature`

| Suffix | Targets |
| ------------- | ------------- |
| .self | The player performing the commands. |
| .creature | Any non-player creature. |
| .player | Any player (not creatures). |
| .item | Any item. |
| .encounter | Any encounter. |
| .waypoint | Any waypoint. |
| .trigger | Any trigger. |
| .door | Any door. |
| .placeable | Any placeable. |
| .store | Any store. |


