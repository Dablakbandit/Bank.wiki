# Commands | Explination | Permission

/bank add chest | Turns on chest adding mode (click a chest to make it a bank) | Permission: bank.add  
/bank add citizen <name> [type] | Spawns a banker of [type] where you stand (Requires Citizens) | Permission: bank.add  
/bank add entity | Spawns a villager banker where you stand (Requires CustomEntitiesAPI)| Permission: bank.add  

/bank admin open <player> [disable:true/false] | Opens <player> Bank, disable is whether or not to disable the player access to the Bank whilst you are in it.| Permission: bank.admin  
/bank admin openu <uuid> [disable:true/false] | Opens <uuid> Bank, disable is whether or not to disable the player access to the Bank whilst you are in it.| Permission: bank.admin  

/bank exp view | View Bank Exp | Permission: bank.exp  
/bank exp deposit <amount> | Deposit's <amount> exp into your bank | Permission: bank.exp  
/bank exp withdraw <amount> | Withdraws <amount> exp from your bank | Permission: bank.exp  

/bank lock <player> <true/false> | Un/Locks <player> (mysql only) | Permission: bank.lock

/bank money balance | View Bank Balance | Permission: bank.money  
/bank money deposit <amount> | Deposit's <amount> into your bank | Permission: bank.money  
/bank money withdraw <amount> | Withdraw's <amount> from your bank | Permission: bank.money  

/bank open | Opens your bank | Permission: bank.open  

/bank pin reset <player> | Resets <player> pin | Permission: bank.pin  

/bank reload | Reloads the plugin | Permission: bank.reload  

/bank remove chest | Turns on chest removing mode (click a bank chest to remove it as a bank)  | Permission: bank.remove  
/bank remove entity | Turns on entity removing mode (click a villager banker to remove it as a bank)  | Permission: bank.remove  

/bank slots add <player> <amount> | Gives <player> <amount> of slots | Permission: bank.slots  
/bank slots remove <player> <amount> | Removes from <player> <amount> of slots | Permission: bank.slots  
/bank slots set <player> <amount> | Sets <player> slots to <amount> | Permission: bank.slots  
/bank slots reset <player> | Resets <player> slots | Permission bank.slots  
/bank slots resetall | Resets all player slots | Permission bank.slots  

/bank update <player> | Update players permission slots | Permission: bank.update  

Permissions:  
To place signs: bank.signs.place  
To use signs: bank.open.sign  
To use NPC/Entity: bank.open.entity  
To use chest: bank.open.chest  

Slots Permissions: bank.slots.<i>  