# Annotations

## [@Command](https://github.com/Fisher2911/FisherLib/blob/master/command/src/main/java/io/github/fisher2911/command/anotation/Command.java)

### Example
```java
@Command(name = "kingdom", permission = "")
public class KingdomCommand {
// other methods
}
```
## [@SubCommand](https://github.com/Fisher2911/FisherLib/blob/master/command/src/main/java/io/github/fisher2911/command/anotation/SubCommand.java)

### Example - Default
```java
@SubCommand()
public void defaultCommand(Player player) {
    player.sendMessage("In defaultCommand");
}
```

### Example - Simple
```java
@SubCommand(name = "create")
public void createKingdom(Player player, String kingdomName) {
// Create kingdom
}
```

### Example - Multiple commands with the same number of parameters but different types
```java
@SubCommand(name = "invite")
public void inviteToKingdom(Player player, Player invited) {
// Invite a member to a kingdom
}

@SubCommand(name = "join")
public void joinKingdom(Player player, String kingdom) {
// Join a kingdmo
}

@SubCommand(name = "kick")
public void kickMemberFromKingdom(Player player, KUser kicked) {
// Kick member
}
```

### Example - Parent subcommands
```java
@SubCommand(name = "role")
public void role(Player player, Player other) {
// Send info about a player's role
}

@SubCommand(name = "set", parent = "role")
public void setRole(Player player, Role role, KUser other) {
// Set other player's role
}
```

## [@ErrorHandler](https://github.com/Fisher2911/FisherLib/blob/master/command/src/main/java/io/github/fisher2911/command/anotation/ErrorHandler.java)

### Example - Default
```java
@ErrorHandler
public void errorHandler(Player player, ArgumentResult<?> argumentResult, String[] args) {
    final ArgumentResult.Error error = argumentResult.getError();
    // Possible types: EXCEPTION, INVALID_ARGUMENT, NO_PERMISSION 
    final ArgumentResult.Error.Type type = argumentResult.getType();
    switch (type) {
        case EXCEPTION -> {
            final Throwable throwable = error.getObject();
            throwable.printStackTrace();
        }
        case INVALID_ARGUMENT -> {
            player.sendMessage("Invalid argument -> " + error.getObject());
        }
        case NO_PERMISSION -> {
            player.sendMessage("You do not have the permission " + error.getObject());
        }
    }
}
```

### Example - Linked error handlers
```java
@SubCommand(name = "test3", parent = "test2", errorHandler = "test3ErrorHandler2")
public void test3Command(Player player, int value, double test, float f, boolean bool) {
    player.sendMessage("In test3Command: " + player + " " + value + " " + test + " " + f + " " + bool);
}

@ErrorHandler("test3ErrorHandler1")
public void errorHandler2(Player player, ArgumentResult<?> argumentResult, String[] args) {
    final ArgumentResult.Error error = argumentResult.getError();
    if (error == null) return;
    player.sendMessage("Error handler 1: " + error.getObject());
}
```

## Registering arguments

When registering arguments, you must use [ArgumentReader#previous](https://github.com/Fisher2911/FisherLib/blob/342371cf562f699a47e4f5170e24c86ef9ce05b9/command/src/main/java/io/github/fisher2911/command/argument/ArgumentReader.java#L50) when returning an [ArgumentResult.Error](https://github.com/Fisher2911/FisherLib/blob/342371cf562f699a47e4f5170e24c86ef9ce05b9/command/src/main/java/io/github/fisher2911/command/argument/ArgumentResult.java#L85)

### Example - Kingdom argument
```java
public class KingdomArgument extends Argument<Kingdom> {

    private static final KingdomsPlugin PLUGIN = KingdomsPlugin.getPlugin(KingdomsPlugin.class);

    public static final String ID = "kingdom";

    public static KingdomArgument of(Function<ArgumentReader, ArgumentResult<Kingdom>> function) {
        return new KingdomArgument(ID, function);
    }

    public static KingdomArgument create() {
        return new KingdomArgument(ID, (reader) -> {
            final String next = reader.next();
            final Kingdom kingdom = PLUGIN.getKingdomManager().getKingdomByName(next);
            if (kingdom == null) {
                reader.previous();
                return ArgumentResult.invalidArgument(next);
            }
            return ArgumentResult.success(kingdom);
        });
    }

    protected KingdomArgument(String id, Function<ArgumentReader, ArgumentResult<Kingdom>> function) {
        super(id, function);
    }

    public ArgumentResult<Kingdom> parse(ArgumentReader reader) {
        return this.function.apply(reader);
    }

    public Class<Kingdom> getType() {
        return Kingdom.class;
    }

    public int getPriority(Argument<?> argument) {
        return 1;
    }

    @Nullable
    public List<String> getTabCompletions(List<Object> previousArgs, String currentArg, CommandSender sender) {
        if (!(sender instanceof final Player player)) return null;
        final KUser user = PLUGIN.getUserManager().getUser(player.getUniqueId());
        if (user == null) return null;
        return PLUGIN.getKingdomManager().getKingdoms()
                .stream()
                .map(Kingdom::getTeamInfo)
                .map(TeamInfo::getName)
                .filter(name -> name.startsWith(currentArg))
                .collect(Collectors.toList());
    }

}
```

## Registering a command

```java
private CommandManager commandManager;

@Override
public void onEnable() {
    this.commandManager = new CommandManager(new HashMap<>());
}

private void registerCommands() {
    final ArgumentSupplier supplier = new ArgumentSupplier(new HashMap<>(), new HashMap<>());
    supplier.argument(KingdomArgument.create());
    this.commandManager.register(KingdomCommand.class, supplier);
}
```