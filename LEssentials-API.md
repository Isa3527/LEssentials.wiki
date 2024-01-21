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
import de.lemcraft.essentials.api.API;

public class Main extends JavaPlugin {

  private static Main instance;
  private static API api = null;

  public static API getApi() {
    return api;
  }

  public static Main getInstance() {
		return instance;
	}

  public void onEnable() {
		instance = this;
    api = new API();
  }

}
```

## API Features (Last API-Update: 24.11.2023)

### Players API
```java
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;

public class TestApi implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (sender instanceof Player) {
			Player player = (Player) sender;
			if (Main.getApi().getPlayersAPI().isPlayerNew == false) {
				Main.getApi().getPlayersAPI().changeIsNewState(player, Main.getInstance(), true);
			} else {
				player.sendMessage(Core.getLanguageText("noPerm", true, player));
			}
		} else {
			sender.sendMessage(Core.getLanguageText("noPlayer", true, sender));
		}
		return false;
	}

}
```

### Discord API
```java
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;

public class TestApi implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		Main.getApi().getDiscordAPI().setWebhook("hereshouldbeyourwebhook");
		Main.getApi().getDiscordAPI().sendMessageViaWebhook("This is a regular message in discord");
		Main.getApi().getDiscordAPI().sendMessageViaWebhook("Title","This is a message with title in discord");
		return false;
	}

}
```

### Config API
```java
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;

public class TestApi implements CommandExecutor {

	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		Main.getApi().getConfigsAPI().createConfig("config", Main.getInstance()); // The File type is automatically set by the API "config.json"
		Main.getApi().getConfigsAPI().getConfig().setDefaultValue("test.user",true);
		Main.getApi().getConfigsAPI().getConfig().setvalue("test.user", false); //This is a boolean
		Main.getApi().getConfigsAPI().getConfig().getBoolean("test.user"); //getBoolean,getString,getInt,getLong etc. (for lists: getIntList,getStringList)
		Main.getApi().getConfigsAPI().getConfig().save();
		return false;
	}

}
```
