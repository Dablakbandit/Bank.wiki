### Commands | Explanation | Permission

> /bank add chest | Turns on chest adding mode (click a chest to make it a bank) | Permission: bank.add  
> /bank add citizen <name> [type] | Spawns a banker of [type] where you stand (Requires Citizens) | Permission: bank.add  

> /bank admin open <player> [disable:true/false] | Opens <player> Bank, disable is whether or not to disable the player access to the Bank whilst you are in it.| Permission: bank.admin  
> /bank admin openu <uuid> [disable:true/false] | Opens <uuid> Bank, disable is whether or not to disable the player access to the Bank whilst you are in it.| Permission: bank.admin  

> /bank cleanup | Cleans up the database of empty rows | Permission: bank.cleanup  

> /bank exp view | View Bank Exp | Permission: bank.exp  
> /bank exp deposit <amount> | Deposit's <amount> exp into your bank | Permission: bank.exp  
> /bank exp withdraw <amount> | Withdraws <amount> exp from your bank | Permission: bank.exp  

> /bank give <name> <json> | Give items to <name> built from <json> | Permission: bank.give  

> /bank json | Sends the item json held in hand | Permission: bank.json

> /bank lock <player> <true/false> | Un/Locks <player> (mysql only) | Permission: bank.lock  

> /bank log <uuid> | Downloads the logs of the user to /plugin/Bank/logs/<uuid>.yml | Permission: bank.log  

> /bank lookup <name> | Looks up the uuid of <name> | Permission: bank.lookup  

> /bank money balance | View Bank Balance | Permission: bank.money  
> /bank money deposit <amount> | Deposit's <amount> into your bank | Permission: bank.money  
> /bank money withdraw <amount> | Withdraw's <amount> from your bank | Permission: bank.money  

> /bank open | Opens your bank | Permission: bank.open  

> /bank pin reset <player> | Resets <player> pin | Permission: bank.pin  

> /bank reload | Reloads the plugin | Permission: bank.reload  

> /bank remove chest | Turns on chest removing mode (click a bank chest to remove it as a bank)  | Permission: bank.remove  
> /bank remove entity | Turns on entity removing mode (click a villager banker to remove it as a bank)  | Permission: bank.remove  

> /bank reload | Reloads bank config files | Permission: bank.reload  

> /bank remove chest | Turns on chest removing mode (click chest to remove) | Permission: bank.remove  
> /bank remove citizen | Turns on citizen removing mode (click to remove) | Permission: bank.remove

> /bank slots add <player> <amount> | Gives <player> <amount> of slots | Permission: bank.adminslots  
> /bank slots remove <player> <amount> | Removes from <player> <amount> of slots | Permission: bank.adminslots  
> /bank slots set <player> <amount> | Sets <player> slots to <amount> | Permission: bank.adminslots  
> /bank slots reset <player> | Resets <player> slots | Permission bank.adminslots  
> /bank slots resetall | Resets all player slots | Permission bank.adminslots  

> /bank time | Displays times until next interest | Permission: bank.time

> /bank top [offset] | Displays the top 10 with offset money holders | Permission: bank.top

> /bank update <player> | Update players permission slots | Permission: bank.update  

### Additional Permissions:  

> Opening:  
> To place signs: bank.signs.place  
> To use signs: bank.open.sign  
> To use NPC/Entity: bank.open.entity  
> To use chest: bank.open.chest  

> Inventory permission:  
> Open Money: bank.money  
> Open Items: bank.items  
> Open Exp: bank.exp  
> Open Loan: bank.loan  

> Slots Permissions: bank.slots.<number>  Eg: bank.slots.100 is 100 slots  
> Max Loan: bank.loan.max.<number> Eg: bank.loan.max.10.5 is 10.5 max  
> Loan Interest Rate bank.loan.interest.<number> Eg: bank.loan.interest.0.1 is 10% interest  
> Loan Custom Payback bank.loan.custom_payback    