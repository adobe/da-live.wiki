### Can I use DA in production?
Yes. DA is an Edge Delivery Services document-based content provider just like SharePoint and Google Drive. It is considered an _early-access technology preview_ but you are encouraged to use it in production if it fits your needs.

**Note:** if you choose to use DA in production context:

1. AEM Edge Delivery Services still provides 99.99% uptime for the delivery of your site.
2. Please reach out on Discord to ensure you are supported through the lifecycle of your project.

### Who is working on and supporting this?
Several teams from Adobe working in collaboration with Adobe partners. You can see the full list: https://github.com/adobe/da-live/graphs/contributors

### Do I have to do another migration if I'm already on Google Drive or SharePoint?
It's a bit nuanced, but the short answer is no. DA stores content in the same format as AEM Edge Delivery Services. This has the following implications: 

1. There's no migration or transformation of content that needs to be done.
2. No changes to your project codebase needs to be done.
3. You can freely move between your existing content provider (SharePoint / Google Drive) and DA.

### Does this mean SharePoint or Google Drive go away?
No.

First, both systems are almost always used when making content that funnels into your web content management system (WCMS).

Also, depending on the persona, the familiarity of SharePoint or Google Drive may still be the preferred authoring tool.

### What is your roadmap?
The current roadmap is based on internal discussions with the team measured against blocking issues for ideal VIP customers. If you're still reading this, here's a few of the current (as of this writing) items:

1. General improvements (see GH issues)
1. Granular authorization (not be be confused with authentication)

### What are the licensing costs?
At the time of writing, DA is available to all Edge Delivery customers as an early-access technology preview.

### Does this mean AEM authoring tools (Touch UI, Universal Editor, etc.) go away?
No.

We believe there's a lot of different use cases to cover, and DA is only one path. DA is not meant to be an SPA editor or an in-context (wysiwyg) editor. It's un-apologetically a document-based editor meant to be compatible with CMD + A, CMD + C, CMD + V workflows from Word or Google Docs.

### What started this?
"Never build your house on someone else's land." - Selling a solution that requires two vendors can be a barrier to entry for customers.

"For not needing to train people on Word, we sure do a lot of training." - The complexity of authoring is in the project knowledge, not the UI of the editor. Often there is training to say what buttons in Word can or cannot impact a page.

"Funny how applying rate limits to the wrong people can spur innovation." - Frustrations with APIs caused unnecessary churn in certain problem domains.