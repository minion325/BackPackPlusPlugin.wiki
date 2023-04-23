Here we will discuss the various commands within the plugin and how they can be used.

Fields with `[]` are required for the command to run while fields with `<>` are optional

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
This command is used to manage players' backpacks.

Aliases: `/bagadmin`,`/bpadmin`

## Usage
**All commands in this section use the permission `bpp.command.admin`**

`/bpadmin addmaxslots [player] [slots]` - Adds `[slots]` to `[player]`'s max backpacks slots. This increases the number of slots that can be purchased. 

> `[player]` is not required to be online.

`/bpadmin addslots [player] [slots]` - Adds `[slots]` to `[player]`'s unlocked backpacks slots. This increases the number of slots that can be used. 

> `[player]` is not required to be online.

`/bpadmin clear [player]` - This command clears `[player]`'s backpack. It must be run twice within 5 seconds to execute as this is an irreversible action.
 
> `[player]` is not required to be online.

`/bpadmin givevoucher [player] [voucher] <amount>` - This command gives a voucher of type `[voucher]` to `[player]`. `<amount>` is optional but can range from `1` to `64`. By default, the amount of vouchers given is 1. 

> `[player]` is required to be online.
 
`/bpadmin help` - This command shows the list of subcommands, their usage and description.

`/bpadmin info [player]` - This command gives info about `[player]`'s backpack. 

> `[player]` is not required to be online.

`/bpadmin listtemplates` - This command lists the templates available for use in `/bpadmin settemplate`.

`/bpadmin listvouchers` - This command lists the vouchers available for use in `/bpadmin givevoucher`.

`/bpadmin open [player] <backpack>` - Opens `<backpack>`'s Backpack for `[player]`
* If `<backpack>` is not set it defaults to `[player]` and opens `[player]`'s Backpack for themself.

`/bpadmin setmaxslots [player] [slots]` - Sets `[player]`'s max backpacks slots to `[slots]`. 
* If this is more than the old number of max slots, the player can now purchase more slots. 
* If this is less than the old number of max slots, but more than the number of unlocked slots, the player now has less slots available for purchase. 
* If this is less that the number of slots the player has unlocked, the player's new amount of unlocked slots will be the same as the max slots. **This will result in the loss of player items from the backpack. Use with caution.** 

> `[player]` is not required to be online.

`/bpadmin setslots [player] [slots]` - Sets `[player]`'s unlocked backpacks slots to `[slots]`. 
* If `[slots]` is more than the max slots for this player's backpack, the unlocked slots will be set to the max slots.

> `[player]` is not required to be online.

`/bpadmin settemplate [player] [template]` - Sets `[player]`'s backpack template to `[template]`

> `[player]` is not required to be online.

![image](https://user-images.githubusercontent.com/29605033/204829224-f170d307-52ce-49af-9ee2-98d4d41d0471.png)
