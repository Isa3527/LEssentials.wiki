# LEssentials API
Its an integrated API System for other plugins.
Just like the Economy system of LEssentials is the API easy usable.
The features of the API are made by the users suggestions.
The API is available for LEssentials v8.0+

## API Installation
Add the LEssentials plugin to the Buildpath of your plugin project.

## API Setup
The setup can look like this.

```java
import org.bukkit.plugin.java.JavaPlugin;

import de.isa.lessentials.api.LEssentialsAPI;

public class Main extends JavaPlugin {

	private static LEssentialsAPI lapi;
	
	public static LEssentialsAPI getLApi() {
		return lapi;
	}
	
	public void onEnable() {
		lapi = new LEssentialsAPI(this);
	}
	
}

```

## API Features (Last API-Update: 16.10.2024)
* BanAPI _requires LEssentials_
```java
getLApi().getBanAPI()
```
* EconomyAPI _requires LEssentials_
```java
getLApi().getEconomyAPI()
```
* VaultEconomy 
```java
getLApi().getVaultEconomy()
```
* MuteAPI _requires LEssentials_
```java
getLApi().getMuteAPI()
```
* GuildAPI _requires LEssentials_
```java
getLApi().getGuildAPI()
```
* FriendsAPI _requires LEssentials_
```java
getLApi().getFriendsAPI()
```
* EventAPI _requires LEssentials_
```java
getLApi().getEventAPI()
```
* GiftAPI _requires LEssentials_
```java
getLApi().getGiftAPI()
```
* HoloAPI _requires LEssentials_
```java
getLApi().getHoloAPI()
```
* DiscordAPI 
```java
getLApi().getDiscordAPI()
```
* TranslationAPI _requires LEssentials_
```java
getLApi().getTranslationAPI()
```
* EssentialAPI 
```java
getLApi().getEssentialAPI()
```
* ConfigAPI 
```java
getLApi().getConfigAPI()
```

### LEssentialsAPI
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (sender instanceof Player) {
			Player player = (Player) sender;
			if (Test.getLApi().isPlayerNew(player)) {
				Test.getLApi().changePlayerData(player, "hasPlayed", true);
			} else {
				player.sendMessage(Core.getLanguageText("noPerm", Core.getLanguage(player)));
			}
		} else {
			sender.sendMessage(Core.getLanguageText("noPlayer", Core.getLanguage(sender)));
		}
		return false;
	}

}
```

### Discord API
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		Test.getLApi().getDiscordAPI().setWebhook("hereshouldbeyourwebhook");
		Test.getLApi().getDiscordAPI().sendMessageViaWebhook("This is a regular message in discord");
		Test.getLApi().getDiscordAPI().sendMessageViaWebhook("Title","This is a message with title in discord");
		return false;
	}

}
```

### Config API
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		Test.getLApi().getConfigAPI().createConfig("config", Test.getInstance()); // The File type is automatically set by the API "config.json"
		Test.getLApi().getConfigAPI().getConfig().setDefaultValue("test.user",true);
		Test.getLApi().getConfigAPI().getConfig().setValue("test.user", false); //This is a boolean
		Test.getLApi().getConfigAPI().getConfig().getBoolean("test.user"); //getBoolean, getString, getInt, getLong etc. (for lists: getIntList, getStringList)
		Test.getLApi().getConfigAPI().getConfig().save();
		return false;
	}

}
```

### HoloAPI
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (Core.isPlayer(sender, true)) { // CommandSender to identify and true for it needs to be a player (messages
											// are automatically sent via TranslationAPI)
			Player player = (Player) sender;
			if (Core.hasPermission(player, Core.getPermission("test.use"))) { // Same as player.hasPermission but sends
									// automatically messages if permissions
									// are not given via TranslationAPI
				Test.getLApi().getHoloAPI().createHolo("Hello World!", player.getLocation());
			}
		}
		return false;
	}

}
```

### BanAPI
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (Core.isPlayer(sender, true)) { // CommandSender to identify and true for it needs to be a player (messages
											// are automatically sent via TranslationAPI)
			Player player = (Player) sender;
			if (Core.hasPermission(player, Core.getPermission("test.use"))) { // Same as player.hasPermission but sends
									// automatically messages if permissions
									// are not given via TranslationAPI
				//This example is how u can ban urself via BanAPI
				Test.getLApi().getBanAPI().banPlayer(player, BanReason.HACKING); // Using Enum BanReason
				Test.getLApi().getBanAPI().banPlayer(player, "Hacking"); // Using Custom Reasons
			}
		}
		return false;
	}

}
```

### MuteAPI
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (Core.isPlayer(sender, true)) { // CommandSender to identify and true for it needs to be a player (messages
											// are automatically sent via TranslationAPI)
			Player player = (Player) sender;
			if (Core.hasPermission(player, Core.getPermission("test.use"))) { // Same as player.hasPermission but sends
									// automatically messages if permissions
									// are not given via TranslationAPI
				//This example is how u can ban urself via MuteAPI
				Test.getLApi().getMuteAPI().mutePlayer(player);
			}
		}
		return false;
	}

}
```

### FriendsAPI
```java
public class TestCommand implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (Core.isPlayer(sender, true)) { // CommandSender to identify and true for it needs to be a player (messages
											// are automatically sent via TranslationAPI)
			Player player = (Player) sender;
			if (Core.hasPermission(player, Core.getPermission("test.use"))) { // Same as player.hasPermission but sends
									// automatically messages if permissions
									// are not given via TranslationAPI
				//This example is how u can friend urself via FriendsAPI
				Test.getLApi().getFriendsAPI().sentFriendRequest(player, player); // Sending the request
				Test.getLApi().getFriendsAPI().acceptFriendRequest(player, player); // Accepting the request
			}
		}
		return false;
	}

}
```