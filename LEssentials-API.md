# INFORMATION The API is not integrated in the 7.0 use the 6.5 or wait for the next update 8.0

# LEssentials API
Its an integrated API System for other plugins.
Just like the Economy system of LEssentials is the API easy usable.
The features of the API are made by the users suggestions.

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

## API Features (Last API-Update: 19.05.2024)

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