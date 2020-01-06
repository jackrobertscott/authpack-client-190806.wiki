You can also show and hide entire sections of your website depending on the current user's authentication status. This can be useful when wanting to hide certain functionality on your page when a user is not logged in or alternatively when they are logged out.

## 1. Show an Element

You can show and hide any element on your web page. For this example; we are going to show a div to a user only once they have logged in. To do this, you need to add the `data-authpack="show"` attribute to the div.

```html
<div
  data-authpack="show"
  data-property="user"
  data-validate="present"
>User is Logged In</div>
```

Similar to how page guards work; the `show` and `hide` methods need `data-property` and `data-validate` attributes to determine when to work. In the above example, the div will only show when the `user` is `present` a.k.a. logged in.

## 2. Hide an Element

You can hide an element in the same way that you show an element.

```html
<div
  data-authpack="hide"
  data-property="user"
  data-validate="missing"
>User is Logged In</div>
```

The above example hides the div when the `user` is `missing` a.k.a. the user is logged out.