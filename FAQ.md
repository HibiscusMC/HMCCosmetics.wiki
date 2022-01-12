
## How do I make my cosmetics dyeable?

HMCCosmetics has an option to allow dyable cosmetics. To do this, you should add these lines to your cosmetic item's configuration:
```YAML
    dyeable: true # Enables dyeable item feature
    color: # Sets default color for item
      red: 5
      blue: 100
      green: 230
    open-menu: dye-menu # Opens the dye-menu when the cosmetic is applied
```

You can customize the dye menu in the `dye-menu.yml` file.
> Please note that this option only works with specific item types, right now those are `POTION` and `LEATHER_ARMOR`. `LEATHER_HORSE_ARMOR` is not currently supported.

