Vouchers are physical items that can be used to redeem slots and max slots.

# Creating a voucher

To create a voucher you need the following:
* Amount of slots to redeem
* Type of voucher - This can either be set to `SLOTS` or `MAX_SLOTS` and determines what the voucher unlocks.
> * `SLOTS` - This adds to the number of storage space that the player has access to in their backpack.
> * `MAX_SLOTS` - This increased the number of slots that the player can purchase.
* Voucher Item - This is the item that represents the voucher.
> For 1.13 and lower, this item should be made unique with name and lore. For 1.14+, the item is made unique to the plugin by adding a NBT Tag

Below is an example of how you can create a voucher by the name of `single-slot`

You can create as many vouchers ad you'd like in vouchers.yml
```YAML
single-slot:
  amount-slots: 1
  voucher-type: 'SLOTS'
  item:
    type: 'NAME_TAG'
    name: '&a&lBackPack Voucher'
    lore:
      - ''
      - '&aThis is a voucher that unlocks 1 storage slot of your BackPack'
      - ''
      - '&8Right click this item to redeem it.'
```

# Giving a voucher
A voucher can be given out by using the following command:
* `/bpadmin givevoucher [player] [voucher] <amount>` - This command gives a voucher of type `[voucher]` to `[player]`. `<amount>` is optional but can range from 1 to 64. By default, the amount of vouchers given is `1`.

> `[player]` is required to be online.