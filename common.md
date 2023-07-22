## [ItemBuilder](https://github.com/Fisher2911/FisherLib/blob/master/common/src/main/java/io/github/fisher2911/common/item/ItemBuilder.java)

### Example
```java
ItemStack specialDiamondSword = ItemBuilder.from(Material.DIAMOND_SWORD)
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
