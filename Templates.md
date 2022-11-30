Templates are the layout of the backpack that is displayed to the player. It has nothing to do with the storage contents or storage space in the backpack.

Templates are stored in the `/plugins/BackPackPlus/templates` folder. The plugin will attempt to load all `.yml` files in the templates folder as templates. Template file names can't contain spaces or they will not be loaded.

After loading the plugin for the first time, you will see a file called `do-not.delete` in the templates folder. This tells the plugin that all the templates that come with the plugin has already been saved to the templates folder so that if you delete any of the default templates after creating your own, the plugin won't re-add the default templates.

# Creating a template.yml
## inventory-name
Here, you can define the inventory name for the backpack GUI that is shown the the player. The `<page>` placeholder in the name is replaced by the page number and the `<player>` placeholder is replaced by the backpack owner's name.

By default, this is set to 
```YAML
inventory-name: 'Page <page> | <player>'
```
If this is unset, it will default to `Page <page> | <player>`
