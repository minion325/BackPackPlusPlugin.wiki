Templates are the layout of the backpack that is displayed to the player. It has nothing to do with the storage contents or storage space in the backpack.

Templates are stored in the `/plugins/BackPackPlus/templates` folder. The plugin will attempt to load all `.yml` files in the templates folder as templates. Template file names can't contain spaces or they will not be loaded.

After loading the plugin for the first time, you will see a file called `do-not.delete` in the templates folder. This tells the plugin that all the templates that come with the plugin has already been saved to the templates folder so that if you delete any of the default templates after creating your own, the plugin won't re-add the default templates.
# Rows and Columns
Before we create a template, we need to understand rows and columns.

Rows are horizontal and there are 6 max rows in a backpack. Columns are vertical and it is fixed to 9 columns in each backpack.

The row and column number can be used to uniquely identify any slot in an inventory.

![image](https://user-images.githubusercontent.com/29605033/204853110-ae098bba-6cf3-4c70-ba68-731732ff1b6c.png)

# Creating a template.yml


## inventory-name
**This is not required for a template to load**

Here, you can define the inventory name for the backpack GUI that is shown the the player. The `<page>` placeholder in the name is replaced by the page number and the `<player>` placeholder is replaced by the backpack owner's name.

By default, this is set to 
```YAML
inventory-name: 'Page <page> | <player>'
```
If this is unset, it will default to `Page <page> | <player>`

## defined-items
**This is not required for a template to load**

This follows the same logic as [global_items.yml](https://github.com/minion325/BackPackPlusPlugin/wiki/Configuration#global_itemsyml) but these items are only defined for the specific template. This is to reduce repetitiveness in the template.yml

```YAML
defined-items:
  white-glass: #nameless glass - this can be referenced by using 'white-glass' where the template requires an item.
    type: 'WHITE_STAINED_GLASS_PANE'
    name: '&a'
```

## rows
**This is required for a template to load**

This just specifies the number of rows the backpack GUI should have. This number can range from `1` to `6`
```YAML
rows: 6
```
The above would result in a GUI with 6 rows availiable.

## decoration
**This is not required for a template to load**

This is where we can set items in the backpack GUI that "decorate" the gui. These items are not functional. If you do not want any decoration items, this can be removed.
```YAML
decoration:
  'row-6':
    '1':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '2':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '3':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '4':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '5':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '6':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '7':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '8':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
    '9':
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
```

The above sets the entire row 6 (last row) to White stained glass pane with no name.
However, if you want to set all slots of a row an item, the following can be done

```YAML
  'row-6':
    all:
      type: 'WHITE_STAINED_GLASS_PANE'
      name: '&a'
```

This can be shortened even further if the white stained glass was defined in `global_items.yml` or `defined-items` as above.
```YAML
  'row-6':
    all: 'white-glass'
```
## first-unbought-slot-item
**This is required for a template to load**

This item is displayed as the next slot the player can purchase. In the image below, the first-unbought-slot-item is the yellow glass pane.

![image](https://user-images.githubusercontent.com/29605033/204909335-b5bc0b52-f2b1-41f8-b473-d0ff1eb8d5bb.png)

To set up this item, you can either specify an item defined in `defined-items` or in `global_items.yml` or configure it yourself as below.

You can set two placeholders for this which are `<slot>` and `<price>`
* `<slot>` - This will be replaced with the slot number to be bought.
* `<price>` - This will be replaced with the price of the slot to be bought.
```YAML
first-unbought-slot-item:
  type: 'YELLOW_STAINED_GLASS_PANE'
  name: '&aSlot <slot>'
  lore:
    - ''
    - '&7Price: $<price>'
    - ''
```
## unbought-slot-item
**This is required for a template to load**

This item is displayed for all unbought slots except the first one. The principle is the same as above.

However, you can only set one placeholder for this which is `<slot>`.
* `<slot>` - This will be replaced with the slot number represented by the item.

```YAML
unbought-slot-item:
  type: 'RED_STAINED_GLASS_PANE'
  name: '&aSlot <slot>'
  lore:
    - ''
    - '&cYou must purchase all the slots before this one before you can purchase slot <slot>'
    - ''
```

## unobtainable-slot-item
**This is required for a template to load**

This item is displayed in all slots that cannot be bought. ie. Slots after the max slots for a player's backpack.

```YAML
unobtainable-slot-item:
  type: 'IRON_BARS'
  name: '&cThis slot cannot be purchased'
```

## storage-slots
**This is required for a template to load**

This is used to set which slots are storage slots as well as the order in which they are unlocked.

The format used to define a slot is `<row>`:`<column>`.

eg. `3:1` is `Row 3` `Column 1`

```YAML
storage-slots:
  - '1:1' #corresponds to slot 1
  - '1:2' #corresponds to slot 2
  - '1:3' #corresponds to slot 3
  - '1:4' #corresponds to slot 4
  - '1:5' #corresponds to slot 5
  - '1:6' #corresponds to slot 6
  - '1:7' #corresponds to slot 7
  - '1:8' #corresponds to slot 8
  - '1:9' #corresponds to slot 9
  - '2:9' #corresponds to slot 10
  - '2:8' #corresponds to slot 11
  - '2:7' #corresponds to slot 12
  - '2:6' #corresponds to slot 13
  - '2:5' #corresponds to slot 14
  - '2:4' #corresponds to slot 15
  - '2:3' #corresponds to slot 16
  - '2:2' #corresponds to slot 17
  - '2:1' #corresponds to slot 18
```

If the above is used in the plugin, the first and second rows will be used for storage. However, due to the ordering, the first row will be unlocked from left to right whereas the second row is unlocked from right to left.


## Menu Items

Menu items such as `next-page-slot`, `prev-page-slot`, `close-backpack-slot` are referred to as menu items.

None of these items are required for a template to load.

All of these items are defined as such

```YAML
menu-item:
  row: 6
  column: 9
  item: SEE BELOW FOR MORE DETAILS
```
Such an item as defined above will show up in the last inventory slot.

If you wish for this item to appear in multiple spots, define the menu-item as follows

```YAML
menu-item:
  slots:
    - '6:7'
    - '6:8'
    - '6:9'
  item: SEE BELOW FOR MORE DETAILS
```

The above would place the item in columns 7,8 and 9 or row 6.

For more details about specific menu items or placeholders see below.

### next-page-slot
**This is not required for a template to load**

This is used to set where the next page GUI button is located and what that item should be.

In order to set this, you need to set the row,column and item.

The placeholders for the item is `<page>` and `<num-pages>`
* `<page>` - This is the page of the backpack you are currently on
* `<num-pages>` - This is the number of pages in the backpack with the current template.

```YAML
next-page-slot:
  row: 6
  column: 9
  item:
    type: 'PLAYER_HEAD'
    url: 'http://textures.minecraft.net/texture/dfbf1402a04064cebaa96b77d5455ee93b685332e264c80ca36415df992fb46c'
    name: '&aNext Page'
    lore:
      - ''
      - '&7Go to the next page'
      - ''
      - '&7<page>/<num-pages>'
```
### prev-page-slot
**This is not required for a template to load**

This is used to set where the previous page GUI button is located and what that item should be.

In order to set this, you need to set the row,column and item.

The placeholders for the item is `<page>` and `<num-pages>`
* `<page>` - This is the page of the backpack you are currently on
* `<num-pages>` - This is the number of pages in the backpack with the current template.

```YAML
prev-page-slot:
  row: 6
  column: 1
  item:
    type: 'PLAYER_HEAD'
    url: 'http://textures.minecraft.net/texture/3866a889e51ca79c5d200ea6b5cfd0a655f32fea38b8138598c72fb200b97b9'
    name: '&aPrevious Page'
    lore:
      - ''
      - '&7Go to the previous page'
      - ''
      - '&7<page>/<num-pages>'
```

### close-backpack-slot
**This is not required for a template to load**

This is used to set where the close backpack GUI button is located and its item.

Setting this up is similar to `next-page-item` and `prev-page-item`

```YAML
close-backpack-slot:
  row: 6
  column: 5
  item:
    type: 'BARRIER'
    name: '&cClose Backpack'
```

## no-next-page-item
**This is not required for a template to load**

This is what replaces the next page item in the last page (when there are no more next pages)
It is just an item.

```YAML
no-next-page-item: 'white-glass'
```
## no-prev-page-item
**This is not required for a template to load**

This is what replaces the previous page item in the first page (when there are no more previous pages)
It is just an item.

```YAML
no-prev-page-item: 'white-glass'
```

## Sounds

Sounds provided to the plugin can either be in the Spigot format in which you can see all the values via the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html). Alternatively, you can use the minecraftt keys for the sound which allows you to use custom sounds.

### page-turn-sound
**This is not required for a template to load**

This is the sound played when a backpack page is turned.

A list of sounds for the latest Spigot version can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)

```YAML
page-turn-sound: 'item.book.page_turn'
```

### success-sound
**This is not required for a template to load**

This is the sound played when a new backpack slot is successfully purchased.

```YAML
success-sound: 'ENTITY_PLAYER_LEVELUP'
```

### failure-sound
**This is not required for a template to load**

This is the sound played when a new backpack slot cannot be purchased due to an insufficient balance.

```YAML
failure-sound: 'BLOCK_ANVIL_BREAK'
```