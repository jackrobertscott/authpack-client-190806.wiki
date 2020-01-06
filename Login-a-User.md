You can login users on your website with Authpack. Once a user has logged in, their account will appear in the Authpack [dashboard](https://v1.authpack.io/). The dashboard gives you full control over editing the user's information, changing the user's password, updating the user's email, and more.

## 1. Install

Please add the following code inside the `<head></head>` tags of your website.

```html
<script
  src="https://scripts.v1.authpack.io/index.js"
  data-key="CLIENT_KEY"
></script>
```

Make sure you replace the `CLIENT_KEY` text with your client key which can be found in the settings section of the Authpack [dashboard](https://v1.authpack.io/). The client key will help Authpack recognise your website.

## 2. Login Button

You can make any element on your website a login button. To do this, simply add the `data-authpack="plugin"` attribute to the element. Once this attribute has been added, clicking on the element will cause the Authpack plugin to appear. Your users may login through this plugin.

Here is an example button:

```html
<button data-authpack="plugin">Login</button>
```

Once the user has logged in, you can display their user details, provide them access to certain web pages, and more.