You can login users on your website with Authpack. Once a user has logged in, their account will appear in the Authpack [dashboard](https://v1.authpack.io/). The dashboard gives you full control over editing the user's information, changing the user's password, updating the user's email, and more.

## 1. Setup

Ensure that you have correctly installed the Authpack `<script></script>` tag on your website. For more information, please view the setup page in these docs.

## 2. Login Button

You can make any element on your website a login button. To do this, simply add the `data-authpack="plugin"` attribute to the element. Once this attribute has been added, clicking on the element will cause the Authpack plugin to appear. Your users may login through this plugin.

Here is an example button:

```html
<button data-authpack="plugin">Login</button>
```