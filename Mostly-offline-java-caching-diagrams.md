The following page operations were switched from from "routed through api.wmo for every operation" to a queued modification system, where all modifications are aggregated and then communicated all at once to api.wmo when the page view is left to return to the project view:

1. element creation
2. element deletion
3. element modification en-place (translation, rotation, zoom)
4. element modification by using the "edit" functionality
4. link element modification by using the "set destination" button

The diagrams of how things work, with java-caching and bulk-save when leaving "page" for "project:

![page-01](https://cloud.githubusercontent.com/assets/177243/8913276/ec4babbe-344c-11e5-8fdf-17d9f7473cdb.jpg)

Updates via the element editor follow the same "track change, only save as part of pre-leave-bulk-call" concept, but getting the data into, and out of, the element editor is a little more work:

![page-2](https://cloud.githubusercontent.com/assets/177243/8913294/0b16f0bc-344d-11e5-8037-8d7995dbc334.jpg)

Updates via tinker mode call `save` on the element before changing view to Tinker mode, so tinker mode simply checks java for data in the `edited-element` cache bin, and puts data back as `edit-element` (these correspond to what element.jsx and page.jsx use, too):

![d2](https://cloud.githubusercontent.com/assets/177243/9016238/43fec3ca-3784-11e5-9566-6580254acd85.jpg)

Updates to the `link button` destination can occur in two different ways, one initiated via the link editor, the other via the "set destination" button while in page view:

![destination](https://cloud.githubusercontent.com/assets/177243/9070389/4034794c-3aa4-11e5-876e-1bc005fb4a36.jpg)
