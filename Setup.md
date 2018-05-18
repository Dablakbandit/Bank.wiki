This plugin requires my [Core](https://www.spigotmc.org/resources/core.56780/) plugin

Normal Setup:
1. Download the plugin and drop it into your plugins folder.
2. Restart your server and your good to go

MYSQL Setup:
1. Download the plugin and drop it into your plugins folder.
2. Restart your server
3. Edit the config.yml SaveType to "MYSQL"
4. Edit the mysql.yml to your MySQL information
5. Restart your server again

(Note: Depending on how big the bank sizes are and how many items are in them, with mysql it may take a while to save the bank, please consider this when setting the default slots and max slots in the config.yml)

Entities:
Install citizens (then run the command '/bank add citizen <name> [type]').

Chests:
Run the command '/bank add chest' and click on a chest to make it into a bank chest.

Signs:
Put down a sign and put [bank] on the first line and it will become a sign that you can click and open your bank.

Converters:
This plugin can convert information from other plugins to this one:

BankCraft  
How to enable it:
1. Download the latest version
2. Stop your server
3. You can either remove the Bankcraft jar or leave it. But make sure you leave the Bankcraft files!
4. Add the latest Bank.jar to your server
5. Start your server
6. Go to /plugins/Bank/config.yml
7. Edit "Converters.Bankcraft.Enabled" to true
8. Restart/Reload your server[/SPOILER]

ChestBank  
How to enable
1. Download the latest version
2. Stop your server
3. You can either remove the ChestBank jar or leave it. But make sure you leave the ChestBank files!
4. Add the latest Bank.jar to your server
5. Start your server
6. Go to /plugins/Bank/config.yml
7. Edit "Converters.ChestBank.Enabled" to true
8. Restart/Reload your server[/SPOILER]

Post a request on the discussion page for other converters.