# config.yml

This section will explain what each of the config options do and how they can be used.

## `default-template`
> This is used to set the template that players are given on their first login

```YAML
default-template: 'default'
```

## `database`
> This allows you to chose how you'd like your data to be saved.

> Data can either be saved in a local file (SQLite) or on your MySQL server.


```YAML
database:
  type: 'sqlite'
  host: 'localhost'
  port: 3306
  username: 'root'
  database: 'root'
  password: 'password'
```
`type` can be set to `'sqlite'` or `'mysql'`.

If type is `'sqlite'`, no further configuration is needed. However, if `type` is `'mysql'`, you would need to configure the login details for MySQL
## `default-owned-slots`

> This is the number of slots a player has unlocked to be used for storage on their first login
```YAML
default-owned-slots: 0
```

## `default-max-slots`
> This is the default for the max number of slots a player would be able to own if they purchase all their slots.
```YAML
default-max-slots: 9
```

## `max-slot-limit`
> This is the limit for the number of Max Slots for any player and is a hard limit on backpack size.

> **If this value is lowered after setting it initially, players with more slots than the new value will have the extra data trimmed off**

> Eg. if a player has 1000 slots and you change the max slot limit to 500, the player will lose data from slots 501-1000

> You can use your item blacklist to determine your `max-slot-limit`. If you allow shulkers in backpacks, you should maybe have a lower limit.
```YAML
max-slot-limit: 300
```

> Setting this to true clears a player's backpack on death without dropping any of the items. If this is set to true it overrides the drop-backpack-on-death setting.
```YAML
clear-backpack-on-death: false
```

> Setting this to true will drop all of a player's backpack items on death. However, if the clear-backpack-on-death setting is also true, then this setting is ignored.
```YAML
drop-backpack-on-death: false
```

## `blacklisted-items`
> Here you can blacklist items you don't want players putting into their backpacks. 
```YAML
blacklisted-items:
  - 'COMMAND_BLOCK'
  - 'BEDROCK'
  - 'WRITTEN_BOOK'
```

***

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