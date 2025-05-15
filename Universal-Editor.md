Universal Editor is supported on Author Bus via Adobe's Early Access Technology program. You can store your content in Author Bus (the repository that powers da.live) while editing the content using Universal Editor.

## Requirements
1. You have a "DX Handle" - ie. `@nameofmycompany` (found in the URL on `experience.adobe.com`)
2. Your IMS Org / DX Handle has Universal Editor enabled (this currently requieres AEM Sites credits)
3. You have a site on da.live.
4. You have AB-compatible UE instrumentation
    1. `component-models.json`
    2. `component-definitions.json`
    3. `component-filters.json`
    4. Any code necessary to make an intuitive authoring experience
5. Currently we support Chrome and Safari browsers only.

For 4. see details below.

**Note:** [da-block-collection](https://github.com/aemsites/da-block-collection) already comes with all UE instrumentation baked in. If you want to get a sense of how much effort it is to add to your own project, please see the original UE [pull request here](https://github.com/aemsites/da-block-collection/pull/7).

## Setup
Add the editor path to your DA org data config `https://da.live/config#/{{name-of-org}}/` (available in the breadcrum on the org):
```
key          | value
editor.path  | /site/path/to/content=https://experience.adobe.com/#/@adobecomdx/aem/editor/canvas/main--da-block-collection--aemsites.ue.da.live
```
**Three callouts:**
1. If the browsing path is a descendant of config path, users will automatically be taken to Universal Editor. If the user is in the org, they will be presented with an option to open in Universal Editor from a document.
2. Note the `@adobecomdx` handle. You will need to supply your own.
3. Note the final hostname after `/canvas/`. You will need to update this to match your project's subdomain + ue.da.live.

## Enable your project

As noted above starting with [da-block-collection](https://github.com/aemsites/da-block-collection) which already comes with all UE instrumentation baked in is a good idea.

Additional UE instrumentation might be needed for you custom blocks. It is recommended to do this in a branch of your project. This is how you can easily add them:

1. Add the block for a (test) page.
This can be done with the document editor. If the block supports different format or block options it is recommended to add each version.

2. Open the page in Universal Editor
The page should full render in UE already.

3. Navigate to the content tree in UE and select the block
The overall site structure is automatically detected by UE. This includes all the block. Blocks in your project without UE instrumentation will be shown as "<block name> (no definition)".
<img width="451" alt="Screenshot 2025-05-02 at 09 54 14" src="https://github.com/user-attachments/assets/aca04c82-3369-4802-ac45-9e9459477481" />


4. Open developer console and change to the network tab

5. Open the block properties
<img width="451" alt="Screenshot 2025-05-02 at 09 54 23" src="https://github.com/user-attachments/assets/c2947798-b935-4fe6-a6a6-a3949d8f520b" />

The properties panel will be empty as the block has no instrumentation yet.

6. Inspect the /details call via the network tab
<img width="1700" alt="Screenshot 2025-05-02 at 09 55 14" src="https://github.com/user-attachments/assets/17abe37f-36d5-47ed-978c-3d8e36d597fd" />

Inspect the call response via the "preview" tab, it should look similar to:
<img width="1704" alt="Screenshot 2025-05-02 at 09 55 41" src="https://github.com/user-attachments/assets/99fd571e-3c84-473c-acd9-804ba261aa80" />

You we get a detailed list of the parsed block content with CSS selectors. These CSS selectors are needed for the next step to create the component definition and component model of your block.

7. Create the block instrumentation

To register a new block for UE, 3 configurations are required for the corresponding JSON files. 

Within you project in the block folder next to the block CSS & JavaScript files create an `<blockname>.json` file with `/ue/models/blocks`. The JSON file has 3 arrays:
    * `definitions`: enables the block for the Universal Editor. The `id` corresponds to block name. Each block has a `da` plugin which defines the initial content structure used by the block when added to the page.
    * `models`: defines all the fields of the UE properties panel, including field type, behavior and validation. Fields are linked to the content of the block via one CSS selector of the previous step
    * `filters`: is only used for container blocks (like [Cards](https://github.com/aemsites/da-block-collection/blob/main/ue/models/blocks/cards.json) or [Accordion](https://github.com/aemsites/da-block-collection/blob/main/ue/models/blocks/accordion.json) block), otherwise an empty array.

Finally, the block must be made “known”. This means it must be added to the section filter list in `/ue/models/section.json`.

For examples see the [da-blockcollection](https://github.com/aemsites/da-block-collection) and review the UE documentation on the available field types and options.

8. Push the branch

9. Change the UE URL to you branch and test
Open UE for your DA site and change the URL to the created branch.

## Additiononal Scripts for UE

In some situations, it is necessary to execute additional JavaScript code only when the page is loaded using the Universal Editor.

The most common cases for this are:
- A block of code that modifies the DOM in such a way that the UE instrumentation (data attributes) is lost. For example, if the code replaces a block `div` with an `ul/li`.
The block needs to react to author actions while loaded inside the editor. For example, an accordion should expand the selected item, or a carousel should jump to the selected item and stop autoscrolling while being edited.

This can be achieved by loading extra JavaScript code via `ue.js`. See the [ue.js of the block collection](https://github.com/aemsites/da-block-collection/blob/main/ue/scripts/ue.js) with examples for both cases explained above.

## Using block options

Some blocks may support one or more block options. Instead of authors writing the block class names in the block header, we have a nice way to achieve this with the Universal Editor.

You can either provide your authors with a block options field. This is usually a single or multiple select component, depending on the block options supported by the block. Of course, a simple text field will also work, but this is rather inconvenient for the author. Unlike content components, block options are not defined by a CSS selected as a name in the component models. The fields are simply named `classes`.

You can also configure multiple block options fields to support more complex combinations. These fields must start with `classes_` and will be combined into a class list during rendering.

## Custom page template for new pages (optional)

Page templates are used when creating new pages. By default, an empty page with only one section is always created. This is an optional configuration if you want to use custom page templates. 

If you want to create pages with initial content or layout, you can create 1 or more page templates. These are simply HTML files in the project Git repository. See https://github.com/mhaack/special-project/blob/main/scripts/ue-template.html. The templates are registered in DA site or org properties on a specific path. A project can use multiple page templates e.g. per language or region or sub site area. See screenshot:

![Screenshot 2025-05-09 at 14 46 07](https://github.com/user-attachments/assets/bf21ddac-0e07-4265-952c-a8080c8262a4)

## Related UE docs
* https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/universal-editor/component-definition
* https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/universal-editor/field-types

## FAQ
### Can I edit the same document in both editors?
Yes.

### If I decide DA today, but want UE tomorrow, am I stuck?
No. If you go with one path today, you can change change at any point down the road.

### Are plugins, extensions, etc. compatible between the two editors?
As of today, these are different implementations. Please reach out if you have an existing plugin / extension you would like in a different editing context.

### Do I need to create UE instrumentation for sections, default content or images.
No. This is already done for you in the [da-block-collection](https://github.com/aemsites/da-block-collection) and can be copied more or less one to one.

### Can I edit content fragments with UE on AB.
At the time of this writing, no.

### Does this mean my investments in XWalk are obsolete?
No. XWalk is still the official, non-early access, expression of Universal Editor.

### If I want to move from XWalk to UE on AB, can I do this?
It's early days, but in theory: yes. The UE instrumentation of your blocks can be mostly reused with some minor adjustments. Please reach out to the team for additional assistance.

### I am a partner, how should I help my customer decide a direction?
First, there is never a right or wrong direction, but a mismatch of needs vs feature set. Adobe's stance is to pick the content repository and editing interface that *actual* authors want to use. As a partner, you should provide the benefits of each authoring modality (WYSIWYG, Forms, Document), let actual authors try each for themselves, and guide them based off their needs and feedback from their experiences.