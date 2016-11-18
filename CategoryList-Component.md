>Current modeling, might change in further versions...

# CategoryList Component
It defines a new MenuItemType which is CategoryList, It is responsible for rendering a category items as a list page, hence it adds a custom parameter to every menu item that uses it, which is CategoryId (links a Category to MenuItem).

It implements IMenuItemTypeComponent and overrides Render() and Bootstrap().