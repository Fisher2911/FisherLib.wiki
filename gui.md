## [GuiItem](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/GUIItem.java)

### Example
```java
final MetadataKey<Double> moneyKey = MetadataKey.of(new NamespacedKey(plugin, "money"), Double.class));
final ItemStack itemStack = new ItemStack(Material.GOLD_INGOT);
final GUIItem guiItem = GUIItem.builder(itemStack)
.metadata(Metadata.mutableEmpty())
.metadata(moneyKey, 5.0)
.timer((item, gui) -> item.getItemBuilder.name("Ticks Passed: " + gui.getTimer().getLoopCount())
.onClick(e -> e.getPlayer().sendMessage("Clicked item"))
.build();
```

## [GUI](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/GUI.java)

### Example
```java
final GUI gui = GUI.chestBuilder()
.title("GUI")
.guiItems(new HashMap<>())
.set(GUISlot.of(0), guiItem)
.metadata(Metadata.mutableEmpty()
.listenClose(e -> e.getPlayer().sendMessage("closed inventory"))
.listenOpen(e -> e.getPlayer().sendMessage("opened inventory"))
.listenClick(e -> e.getPlayer().sendMessage("clicked inventory"))
.build();

final GUIManager guiManager = new GUIManager(new HashMap<>());
guiManager.openGUI(gui, player);
```

## [PaginatedGUI](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/PaginatedGUI.java)

### Example
```java
final GUI gui1 = GUI.chestBuilder()
.title("GUI 1")
.guiItems(new HashMap<>())
.set(GUISlot.of(0), guiItem)
.metadata(Metadata.mutableEmpty()
.listenClose(e -> e.getPlayer().sendMessage("closed 1st inventory"))
.listenOpen(e -> e.getPlayer().sendMessage("opened 1st inventory"))
.listenClick(e -> e.getPlayer().sendMessage("clicked 1st inventory"))
.build();

final GUI gui2 = GUI.hopperBuilder()
.title("GUI 2")
.guiItems(new HashMap<>())
.set(GUISlot.of(0), guiItem)
.metadata(Metadata.mutableEmpty()
.listenClose(e -> e.getPlayer().sendMessage("closed 2nd inventory"))
.listenOpen(e -> e.getPlayer().sendMessage("opened 2nd inventory"))
.listenClick(e -> e.getPlayer().sendMessage("clicked 2nd inventory"))
.build();

final PaginatedGUI paginated = GUI.paginatedBuilder(guiManager)
        .addPages(List.of(gui, gui2))
        .build();

guiManager.openGUI(paginated, player);
```

## [Patterns](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/pattern/Pattern.java)

### [BorderPattern](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/pattern/BorderPattern.java) Example
```java
final Pattern pattern = Pattern.borderPattern(
        List.of(
                GUIItem.builder(ItemBuilder.from(Material.BLUE_STAINED_GLASS_PANE)
                                .name(ChatColor.RED + "Border Item").build())
                        .build(),
                GUIItem.builder(ItemBuilder.from(Material.RED_STAINED_GLASS_PANE)
                                .name(ChatColor.RED + "Border Item").build())
                        .build(),
                GUIItem.builder(ItemBuilder.from(Material.BLACK_STAINED_GLASS_PANE)
                                .name(ChatColor.RED + "Border Item").build())
                        .build(),
                GUIItem.builder(ItemBuilder.from(Material.PURPLE_STAINED_GLASS_PANE)
                                .name(ChatColor.RED + "Border Item").build())
                        .build()
        ),
        1
);
```

### [FillPattern](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/pattern/FillPattern.java) Example
```java
final Pattern fillPattern = Pattern.fillPattern(
        Stream.generate(() ->
                GUIItem.builder(
                                ItemBuilder.from(Material.GRAY_STAINED_GLASS_PANE)
                                        .name(ChatColor.RED + "Fill Item - " + atomicInteger.get()).build())
                        .listenClick(e -> e.getPlayer().sendMessage("You clicked the fill item: " + e.getItem().getMetadata().get(fillKey)))
                        .metadata(fillKey, atomicInteger.getAndIncrement())
                        .build()
        ).takeWhile(i -> atomicInteger.get() < 108).toList(),
        slot -> true,
        item -> item.getMetadata().get(fillKey) % 2 == 0,
        2
);
```

### [PaginatedPattern](https://github.com/Fisher2911/FisherLib/blob/master/gui/src/main/java/io/github/fisher2911/gui/gui/pattern/FillPattern.java) Example
```java
final Pattern paginatedPattern = Pattern.paginatedPattern(
        GUIItem.builder(previousPageItem).build(),
        GUIItem.builder(nextPageItem).build(),
        0
);
```

### Example usage of patterns:

https://github.com/Fisher2911/FisherLib/blob/0e58bfc0484e5ebd45b4397e9411fb03b4f4b3e2/testplugin/src/main/java/io/github/fisher2911/testplugin/TestPlugin.java#L53