Authpack helps you prevent unauthenticated users from accessing specific pages of your website. This is done by adding route guards onto the pages you wish to protect.

## Redirect Unauthenticated Users

By default, a route guard will prevent any unauthenticated users from accessing your web page. To add the route guard, you will need to add the following code into the `<head></head>` section of the page you wish to protect.

```html
<meta
  data-authpack="guard"
  data-redirect="/home.html"
/>
```

On the pages where the route guard is present, Authpack will hide the contents of these pages while checking the user's current login status. If the user is not logged in, they will be redirected to the location that you specify in the `data-redirect` property.

## Redirect Authenticated Users

Some website may want to prevent logged in users from viewing a web page. For example; you would not want an authenticated user to see the login page as they are already logged in. Authpack route guards allow you to do this easily by adding some extra values to your existing route guard.

```html
<meta
  data-authpack="guard"
  data-redirect="/app.html"
  data-property="user"
  data-validate="missing"
/>
```

The above route guard has 2 new attributes i.e. `data-property` and `data-validate` which allow you to create more complex route guards. The properties mean the following:

1. `data-property`: the Authpack state property you wish to test i.e. `user` or `team`.
2. `data-validate`: the operation used to test the property i.e. `missing` and `present`.

In this case, the route guard is testing the `user` property is `missing` and will redirect the user if this is *not* the case. This means all when the user does exist, they will be redirected to the `/app.html` page.