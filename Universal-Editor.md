Universal Editor is supported on Author Bus via Adobe's Early Access Technology program. You can store your content in Author Bus (the repository that powers da.live) while editing the content using Universal Editor.

## Requirements
1. You have a "DX Handle" - ie. `@nameofmycompany` (found in the URL on `experience.adobe.com`)
2. You have a site on da.live.
3. You have AB-compatible UE instrumentation
    1. `component-models.json`
    2. `component-definitions.json`
    3. `component-filters.json`
    4. Any code necessary to make an intuitive authoring experience

**Note:** [da-block-collection](https://github.com/aemsites/da-block-collection) already comes with all UE instrumentation baked in. If you want to get a sense of how much effort it is to add to your own project, please see the original UE [pull request here](https://github.com/aemsites/da-block-collection/pull/7).

## Setup
Add the editor path to your DA Org Config:
```
key          | value
editor.path  | /site/path/to/content=https://experience.adobe.com/#/@adobecomdx/aem/editor/canvas/main--da-block-collection--aemsites.ue.da.live
```
**Three callouts:**
1. If the browsing path is a descendant of config path, users will automatically be taken to Universal Editor. If the user is in the org, they will be presented with an option to open in Universal Editor from a document.
2. Note the `@adobecomdx` handle. You will need to supply your own.
3. Note the final hostname after `/canvas/`. You will need to update this to match your project's subdomain + ue.da.live.

