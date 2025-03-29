The Dark Alley App SDK allows you to work with protected Dark Alley content. This allows you to build **_fully authenticated_** custom apps for your creators when you have a special use case Dark Alley does not cover out of the box.

## Supported experiences
1. Fullscreen apps - Great for creating first-class fullscreen apps that can integrate with the entire Adobe Experience Cloud
2. Library plugins - Great for enabling integrations into DA's library.

## Example

### You will need

1. **A site** - ex: https://main--geometrixx--aemsites.aem.live
2. **A page** - ex: https://main--geometrixx--aemsites.aem.live/tools/tags.html
3. **An app** - ex: https://main--geometrixx--aemsites.aem.live/tools/tags/tags.js

### Build

#### Note
The SDK is based on the secure [PostMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) API. This API allows the SDK to securely pass messages between DA and your application. While not required, importing the SDK in HTML is recommended as it will ensure your application is ready to receive messages from DA.

#### /tools/tags.html

```html
<!DOCTYPE html>
<html>
  <head>
    <title>DA App SDK Sample</title>
    <meta name="viewport" content="width=device-width, initial-scale=1"/>
    <link rel="icon" href="data:,">
    <!-- Import DA App SDK -->
    <script src="https://da.live/nx/utils/sdk.js" type="module"></script>
    <!-- Project App Logic -->
    <script src="/tools/tags/tags.js" type="module"></script>
  </head>
  <body>
  </body>
</html>
```

##### Optional / Experimental: Add Super Lite components
If you wish to get some OOTB styling, you can add the following in your html head:

```
<style>body { display: none; }</style>
<script src="https://da.live/nx/public/sl/components.js" type="module"></script>
```

#### /tools/tags/tags.js
```js
// Import SDK
import DA_SDK from 'https://da.live/nx/utils/sdk.js';

// Import Web Component
import './tag-browser.js';

(async function init() {
  const { context, token, actions } = await DA_SDK;
  const tagBrowser = document.createElement('da-tag-browser');
  tagBrowser.project = context.repo;
  tagBrowser.token = token;
  tagBrowser.actions = actions;
  document.body.append(tagBrowser);
}());
```

#### /tools/tags/tagbrowser.js
```js
import { LitElement } from 'https://da.live/deps/lit/lit-all.min.js';

export default class DaTagSelector extends LitElement {
  static properties = {
    project: { type: String },
    token: { type: String },
    actions: { type: Object },
    parent: { type: Object },
  };

  myButtonClicked(e) {
    e.preventDefault();

    // ... collect the text to insert in the document
    const newText = ...

    this.actions.sendText(newText); // Put the text at the cursor in the doc
    this.actions.sendHtml(newHtml); // Put the HTML at the cursor in the doc
    this.actions.closeLibrary();    // Optional, this will close the plugin widget
  }
```


#### Optional: /tools/sidekick/config.json
If you wish to create a **library plugin**, you will need to add a plugin entry in your sidekick config.json.

```js
"plugins": [
    {
        "id": "da-rollout",
        "title": "Rollout",
        "environments": ["edit"], // Ensures Helix will accept this plugin in config bus
        "daLibrary": true,        // Signals DA to use this plugin
        "experience": "dialog",   // Optional - Specify if you want a medium size dialog.
        "includePaths": ["DA"],   // Optional - Use if project could be opened in SharePoint / Google Drive
        "icon": "https://{{URL}}.png", // Must be PNG due to CORs restrictions
        "url": "https://da.live/nx/public/plugins/rollout.html"
      }
]
```

#### Test
Visit (fullscreen): https://da.live/app/aemsites/geometrixx/tools/tags?ref={branch-name}

Visit (library plugin): https://da.live/edit?ref={branch-name}#/aemsites/geometrixx/drafts/developer/plugin-demo

For local development, you can use a branch name of `local` which will send requests to `http://localhost:3000`.

## Notify your users
The best way to notify your users of the fullscreen apps you build is to use Sidekick.

### /tools/sidekick/config.json
```json
{
  "project": "Block Collection"
  "apps": [
    {
      "title": "App demo",
      "description": "This is a sample app using the DA SDK.",
      "image": "https://main--da-block-collection--aemsites.hlx.page/media_1061934561e8a4f01907e616a0ce0e4b74d63b92e.jpeg",
      "url": "https://da.live/app/aemsites/da-block-collection/tools/demo-app"
    }
  ]
}
```

### Visit
https://da.live/apps#/aemsites/da-block-collection

At the top of the page you will see a section for the apps you list in Sidekick.
