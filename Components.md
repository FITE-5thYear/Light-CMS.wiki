>Current modeling, might change in further versions...

# Components
Components are the heart of the *CMS*, especially the **Main** component which is responsible for creating the main tables and routers of the *CMS*, where other components may extend existing functionality of the **Main** component or add new ones.

### Component Controller

Every component should have a ```ComponentController``` class which implements ``IComponent`` interface or one of its descendants.

This class is used to register the component in the system and bootstrap its needed configuration at the startup of the server, so every component is responsible for its configuration as a **Seperation of Concerns** principle.

For example, the **Main** component implements ```IComponent``` interface which defines : 
```c#
public void Bootstrap();
```
this ``` Bootstrap() ``` method is called to bootstrap the needed tables and configurations for the **Main** component to function properly.

### Component Interfaces

In the previous paragraph we introduced the ```IComponent``` interface, but for now we have another type of component interfaces which is ``` IMenuItemTypeComponent ``` that inherits ``` IComponent ``` and adds the following method: 
```c#
public IActionResult Render(MenuItem menuItem);
``` 
this method is used with all the **Menu Item Types** in the system so the engine can invoke the component's ```Render()``` to render its menu item properly.

For example, we have now two types of Menu Items which are **Category List Menu Item** and **Single Article Menu Item**, each menu item type is defined as a component : ```CategoryList``` & ```SignleArticle```, each one defines a ```ComponentController``` and implements both ```Bootstrap()``` & ```Render()```.

### Ideas

...