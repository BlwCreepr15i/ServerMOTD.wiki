### Customize config.yml

Some configurations are needed to make it looks more personal and pretty. 
There are detailed explanations inside `config.yml` too, and most of those are self-explanatory, so you do not have to follow the wiki to get started.<br>

- `title` and `subtitle` - To customize the title and subtitle of the displayed MOTD, put it in String format using single quotation marks surrounding it. 
Because the text does not automatically get centered, some spaces or tabs might be needed to make it centered.
Minecraft color codes also work, instead of using the color sign `§`, replace it with `&`. For example, `&a` would display green text after it. <br>

- `player-count` - The maximum player the server would handle. <br>

- `min-player-count` - The minimum online player the MOTD page would show. <br>
- `max-player-count` - The maximum online player the MOTD page would show. <br> 
(Please note that if you want the MOTD menu to show the accurate online player at the moment, put 0 for both min and max. You may not leave them empty!) <br>

- `version-message` - The message that a player would see when pinging the MOTD menu with the wrong version. <br> 
### Adding an icon
To add an icon, you need to rename your icon picture to `icon.png` and place it in the bungeecord server. Restart the server and you should be able to see it on the multiplayer menu.