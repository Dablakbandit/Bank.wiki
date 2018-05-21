This plugin saves either to File or MySQL. All item information like custom names, lore, enchantments, attributes and unbreakable tag's are all saved as well so no need to worry about that.
    
File:    
For File it will create 2 files per players under /plugins/Bank/players/banks/<uuid>.bank and /plugins/Bank/players/config/<uuid>.yml the .bank file stores all the players items and the yml stores the players bank size. I use a bank file because I save the Items just like how minecraft saves them which is very compressed and results in a very small file even if you have hundreds of items. It will also create a usernames.db which will store past usernames/uuids so that you can open players Banks when they are offline.
    
MySQL:    
For MySQL it will create 2 tables in your MySQL database bankplayers and usernames, bankplayers will store their info and usernames will store past usernames/uuids so that you can open players Banks when they are offline.
    
The MySQL lock system works like this. A player joins a server via bungee-cord, it creates the info in the database for them and locks them in it. When the player connects to a different server via the bungee-cord, they connect to the other server before the last can save. So on the new server it will see the player in locked and wont load anything. Once the server they left finishes saving it will then unlock the player. When the player tries to open the bank it will see that it is unlocked and will then load the player and lock them. If for some reason they are locked and shouldn't be, if it has been more than 10 seconds it will automatically unlock and load the player.

Converting:    
To convert savetype's go into the config.yml set Convert to true, make sure the mysql.yml is correct and reload/restart the server.

When converting it will kick everyone and start converting, it will display in console how far through converting it is.