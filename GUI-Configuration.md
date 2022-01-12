## Multiple Pages

By default, HMCCosmetics includes one cosmetic GUI, and one extra GUI (dye-menu.yml). However, you can create as many GUIs as you need.

To do this, just create a second GUI in the `menus` folder, and copy the contents from `main.yml` to that file.

You can create a button to open the next page with the `open-menu: <menu_name>` option.

```yaml
  26:
    material: PAPER
    name: "<#F7DCFA>Next Page"
    amount: 1
    model-data: 1
    open-menu: menu-2
```

WIP