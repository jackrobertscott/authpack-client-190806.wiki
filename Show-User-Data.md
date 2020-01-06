Once a user has logged into your app, you can show their details - such as name, email, and username - on your website. This helps you provide a more custom experience for your users.

## 1. Show the User's Name

You may use any element on the page to show the user's name. We suggest creating a `<span></span>` tag where ever you wish to show user data as it will prevent any style conflicts, however it is not necessary. To replace the text contents of an element on the page with the user's name, add the `data-authpack` attribute like so:

```html
<span
  data-authpack="replace"
  data-property="user.name"
></span>
```

The above span tag will be populated with the user's name, should the user be logged in and have the filled in their name. Should you only want to show the user's first name, you can set the `data-property` attribute to `user.name_given` instead.

## 2. Show Other Properties

You may replace the contents of a element on the page with a number of different options including:

- `user.name`: the user's full name.
- `user.name_given`: the user's first name.
- `user.name_family`: the user's family name.
- `user.email`: the user's email address.
- `user.username`: the user's username.

If you have enabled Authpack teams, then you will have access to:

- `team.name`: a human friendly name for the team.
- `team.tag`: a unique code created for the team.
- `team.description`: the description of the team.
