Here we will discuss the various commands within the plugin and how they can be used.

***

# `/backpack`
This command is used to open a player's backpack.

Aliases: `/bag`

## Usage
`/backpack` - This opens the backpack of the player that ran the command to the last page they had open. 

* Permission node: `bpp.command.backpack`

`/backpack <page>` - This opens the backpack of the player that ran the command to page `<page>`. It opens the last page of the backpack if the specified page is greater that the max number of pages. 

* Permission node: `bpp.command.backpack`

`/backpack <player>` - This opens the backpack of the specified `<player>` to the first page.

* Permission node: `bpp.command.backpack.others`

`/backpack <player> <page>` - This opens the backpack of the specified `<player>` to the page specified in `<page>`.

* Permission node: `bpp.command.backpack.others`

## Important to note
When a player has the permission `bpp.command.backpack.others`, they are only able to open another player's backpack. To modify another backpack, the permission `bpp.modify.others` is needed
***

# `/backpackadmin`