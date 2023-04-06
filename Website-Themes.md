# Website Themes

Website themes are an important part of the look and feel of your website. The colors used in your website can help to establish your brand identity and make your website stand out.

## Adding Colors to Your Website Theme

To add colors to your website, you need to edit the `config.js` file inside of the `webApp` object. To specify the color for your theme, set the `color` property to the name of the color you want to use. For example, if you want to use the blue color scheme, you would set the `color` property to `'blue'`.

The color scheme files are located in `/public/assets/themes/{YOUR-THEME}.css`. The available themes are:

- Blue
- Pink
- Purple
- Green
- Red

To use a custom color scheme, you can create a new `.css` file in the `/public/assets/themes` directory and reference it in your `config.js` file.

Here is an example of what the `config.js` file would look like with the `color` property set to `'blue'`:

```js
webApp: {
    // Other configuration options here
    theme: 'blue',
    // Other configuration options here
},
