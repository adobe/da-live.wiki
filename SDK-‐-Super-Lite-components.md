DA provides a way to add Adobe styles to your applications and plugins. These styles should look and feel familiar to anyone who has looked at Adobe's Spectrum 2 design system.

## Available components
1. `sl-input` - Used for text, number, date, and range inputs.
2. `sl-select` - Used for drop downs.
3. `sl-button` - Used for buttons.
4. `sl-dialog` - Used for dialogs / modals.

## API
Super Lite's API is designed to be a drop-in replacement for any existing element.

### Before
```html
<input type="text" name="firstName" placeholder="Enter first name"/>
```

### After
```html
<sl-input type="text" name="firstName" placeholder="Enter first name"></sl-input>
```

Notice that there are zero changes to the attributes. To sl-ify your element, you simply:

1. Add `sl-` to the name of the element.
2. Add a closing tag.

## How to use
```html
<!DOCTYPE html>
<html>
  <head>
    <title>DA App SDK Sample</title>
    <meta name="viewport" content="width=device-width, initial-scale=1"/>
    <style>body { display: none; }</style>
    <script src="https://da.live/nx/public/sl/components.js" type="module"></script>
    <link rel="icon" href="data:,">
  </head>
  <body>
    <form>
      <sl-input type="text" name="firstName" placeholder="Enter first name"></sl-input>
      <sl-select name="hello">
        <option>Hello World</option>
        <option>Goodnight Moon</option>
      </sl-select>
      <sl-button>Submit</sl-button>
    </form>
  </body>
</html>
```
### Notes
1. There is a `display: none` set on the body to prevent FOUC. SL will set an `sl-loaded` class on the body when it is loaded.
2. While SL will give you great styling and accessibility for your elements, you are responsible for the layout of your application.
3. This example uses pure HTML, but you can also load SL in javascript or in your web components.
