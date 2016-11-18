>Current modeling, might change in further versions...

# Main Component

It's the heart of the CMS, for now it creates the following tables:
```
  | Item
  | Category
  | Menu
  | MenuItem
  | MenuItemType
  | Extension
```

and it defines some entities in its ```Bootstrap()``` method like:
```
   | Main Category in Category
   | main-menu in Menus
```

It's responsible for rendering the appropriate MenuItem that is requested from the server (```GetMenuItemView()```).