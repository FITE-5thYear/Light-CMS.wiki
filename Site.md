>Current modeling, might change in further versions...

# Site
The server uses to Main Controllers as **Routers** for the website.

```
   | Main
   | Admin
```

### Main
Main has the router for urls that start without ```\admin``` keywork, it gets the url params and calls **Main** component to route to the requested menu-item.

### Admin
Admin has the router for urls that starts with ```\admin``` keyword, it routes the admin dashboard...