>Current modeling, might change in further versions...

# SingleArticle Component

It defines a new **MenuItemType** which is **SingleArticle**, It is responsible for rendering an item as a standalone page, hence it adds a custom parameter to every menu item that uses it, which is ```ItemId``` (links an Item to MenuItem).

It implements ```IMenuItemTypeComponent``` and overrides ```Render()``` and ```Bootstrap()```.