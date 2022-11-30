Templates are the layout of the backpack that is displayed to the player. It has nothing to do with the storage contents or storage space in the backpack.

Templates are stored in the `/plugins/BackPackPlus/templates` folder. The plugin will attempt to load all `.yml` files in the templates folder as templates. Template file names can't contain spaces or they will not be loaded.

After loading the plugin for the first time, you will see a file called `do-not.delete` in the templates folder. This tells the plugin that all the templates that come with the plugin has already been saved to the templates folder so that if you delete any of the default templates after creating your own, the plugin won't re-add the default templates.

# Creating a template.yml

## Rows and Columns
Before we create a template, we need to understand rows and columns.

Rows are horizontal and there are 6 max rows in a backpack. Columns are vertical and it is fixed to 9 columns in each backpack.

The row and column number can be used to uniquely identify any slot in an inventory.

![image](https://user-images.githubusercontent.com/29605033/204853110-ae098bba-6cf3-4c70-ba68-731732ff1b6c.png)

## inventory-name
Here, you can define the inventory name for the backpack GUI that is shown the the player. The `<page>` placeholder in the name is replaced by the page number and the `<player>` placeholder is replaced by the backpack owner's name.

By default, this is set to 
```YAML
inventory-name: 'Page <page> | <player>'
```
If this is unset, it will default to `Page <page> | <player>`

## defined-items
This follows the same logic as [global_items.yml](https://github.com/minion325/BackPackPlusPlugin/wiki/Configuration#global_itemsyml) but these items are only defined for the specific template. This is to reduce repetitiveness in the template.yml

```YAML
defined-items:
  white-glass: #nameless glass - this can be referenced by using 'white-glass' where the template requires an item.
    type: 'WHITE_STAINED_GLASS_PANE'
    name: '&a'
```

## rows
This just specifies the number of rows the backpack GUI should have. This number can range from `1` to `6`
```YAML
rows: 6
```
The above would result in a GUI with 6 rows availiable.

## decoration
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




