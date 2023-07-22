## [ItemBuilder](https://github.com/Fisher2911/FisherLib/blob/master/common/src/main/java/io/github/fisher2911/common/item/ItemBuilder.java)

### Example
```java
final ItemStack specialDiamondSword = ItemBuilder.from(Material.DIAMOND_SWORD)
.amount(1)
.name(ChatColor.GREEN + "A special diamond sword)
.lore("", ChatColor.GRAY + "Some special lore")
.unbreakable()
.enchant(Enchantment.MENDING, 1)
.flag(ItemFlag.HIDE_ENCHANTS, ItemFlag.HIDE_ATTRIBUTES)
.pdc(pdc -> pdc.set(new NamespacedKey(plugin, "key"), PersistentDataType.STRING, "some_value"))
.glow(true)
.build();
```


## [Metadata](https://github.com/Fisher2911/FisherLib/blob/master/common/src/main/java/io/github/fisher2911/common/metadata/Metadata.java)

### Example
```java
public class ExampleClass implements Metadatable {
    
    private final Metadata metadata;
    
    public ExampleClass(Metadata metadata) {
        this.metadata = metadata;
    }

    @Override
    public Metadata getMetadata() {
        return this.metadata;
    }
}

final Metadata metadata = new Metadata(new HashMap<>());
final MetadataKey<ItemStack> itemStackKey = MetadataKey.of(new NamespacedKey(plugin, "item"), ItemStack.class);
metadata.set(itemStackKey, new ItemStack(Material.DIAMOND));
final ItemStack itemStack = metadata.get(itemStackKey);
```

## [Placeholders](https://github.com/Fisher2911/FisherLib/blob/master/common/src/main/java/io/github/fisher2911/common/placeholder/Placeholders.java)

The Placeholders class is used to replace placeholders in a string with the objects passed as parameters.

### Example
```java
final Placeholders placeholders = new Placeholders();
// adds the default player placeholders - {player_name} {player_health} {player_uuid}
placeholders.load();

final Placeholder itemStackAmountPlaceholder = Placeholder.fromString("itemstack_amount"); // placeholder value is "{itemstack_amount}"
final Placeholder itemStackTypePlaceholder = Placeholder.fromString("{itemstack_type}"); // placeholder value is "{itemstack_type}"

placeholders.put(ItemStack.class, itemStackAmountPlaceholder, i -> placeholders.castAndParse(ItemStack.class, ItemStack::getAmount));
placeholders.put(ItemStack.class, itemStackAmountPlaceholder, i -> placeholders.castAndParse(ItemStack.class, ItemStack::getType));

final String testString = "An item with {itemstack_amount_0} stack size and a type of {itemstack_type_0}";
final ItemStack itemStack = new ItemStack(Material.DIAMOND, 53);

final String output = placeholders.apply(testString, itemStack);
```