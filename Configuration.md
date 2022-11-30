# global_items.yml

Items defined in global_items.yml can be used in all templates without having to redefine them in each template.

This method of defining items works globally in BackPackPlus and not only in global_items.yml

The only requirement for an item to be valid is that the item's type is set.
```YAML
name-tag:
  type: 'NAME_TAG'
```

The amount of the item can also be set
```YAML
name-tag:
  type: 'NAME_TAG'
  amount: 3
```

However, to configure the item more, you can set the item's name. Color codes are supported in item names.
```YAML
name-tag:
  type: 'NAME_TAG'
  amount: 3
  name: '&aCool Name Tag'
```

Lore can be modified on the item as such:
```YAML
name-tag:
  type: 'NAME_TAG'
  name: '&aCool Name Tag'
  amount: 3
  lore:
    - 'Lore line 1'
    - 'Lore line 2'
    - ''
    - 'Lore line above was empty'
```

If you are using a custom texture pack, the custom model data of the item can also be configured.
```YAML
name-tag:
  type: 'NAME_TAG'
  name: '&aCool Name Tag'
  amount: 3
  custom-model: 100
  lore:
    - 'Lore line 1'
    - 'Lore line 2'
    - ''
    - 'Lore line above was empty'
```

The above in your global_items.yml would allow you to reference `name-tag` in all of your templates and result in the above-configured name tag.

If you are using Minecraft version 1.12 or below, you will not have access to a material type for each color/variation of an item. As a result, you will need to use durability to modify the item's color/type.

Here is an example with a skull. The `damage` must be set to `3` in order to get a player head.

```YAML
left-arrow:
  type: 'SKULL_ITEM'
  damage: 3
  name: '&aPrevious Page'
  lore:
    - ''
    - '&7Go to the previous page'
    - ''
    - '&7<page>/<num-pages>'
```

You can also add textures to a player's head using the texture URL
```YAML
left-arrow:
  type: 'SKULL_ITEM'
  damage: 3
  url: 'http://textures.minecraft.net/texture/3866a889e51ca79c5d200ea6b5cfd0a655f32fea38b8138598c72fb200b97b9'
  name: '&aPrevious Page'
  lore:
    - ''
    - '&7Go to the previous page'
    - ''
    - '&7<page>/<num-pages>'
```