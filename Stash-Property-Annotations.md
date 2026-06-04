***(This document is a work in progress)***

## Introduction

Winger's *stash* action turns tabs-in-a-window into bookmarks-in-a-folder, capturing titles, urls and tab order. To capture even more information than that &ndash; namely the window and tab properties listed in this document &ndash; Winger adds ***property annotations*** to the respective folders and bookmarks. Winger's *unstash* action then recognises and reproduces the captured properties in the new windows and tabs accordingly.

An annotation is a **JSON-format string** that encodes one or more properties, **appended to the title** of a folder or bookmark. Not all properties need capture (obviously ones that are absent or have a false-y value), thus not all folders and bookmarks need annotations.

## Window properties

The following properties are supported for **bookmark folder** annotations:

### `incognito`

*(boolean)* `{"incognito":true}`

**This window is private/incognito.**

### `private`

*(boolean)* `{"private":true}`

Alias of [`incognito`](#incognito).


## Tab properties

The following properties are supported for **bookmark** annotations:

### `active`

*(boolean)* `{"active":true}`
	
**This tab is its window's active tab.**

Since a window can only have one active tab, if there's more than one `active`-annotated bookmark inside a folder, only the last one will unstash into an active tab.

### `container`

*(string)* e.g. `{"container":"Work"}`

**This tab is in a container of this name.** If such a container doesn't exist in the current profile, Winger will automatically create one to guarantee containment.

Since private windows cannot have container tabs, when an `incognito`-annotated folder is unstashed, `container` properties on bookmarks inside it are ignored.

Why capture just names of containers? The actual internal tab property associated with containers, `cookieStoreId`, is only unique within a profile and therefore not portable across profiles. The most useful and portable identifying detail of a container is its name; a "Banking" container tab for example, if stashed and synced to another profile, is likely a tab you want reproduced in the other profile's own "Banking" container. 

### `group`

*({ "id": any, "collapsed"?: boolean, "color"?: string, "title"?: string })*  
e.g. `{"group":{"id":1755352783627062}}`  
e.g. `{"group":{"id":1755352783627062,"collapsed":true,"color":"orange","title":"Recipes"}}`

**This tab is a member of a tab group.**

The `group` property requires an `id` sub-property of any value. When a folder is unstashed, all its bookmarks that share the same `group.id` value will become members of a tab group. Unlike grouped tabs, these bookmarks don't need to be adjacent to each other; they only need to be inside the same folder.

A multi-tab group is only fully reproduced by unstashing member bookmarks simultaneously, specifically by unstashing the containing folder. If member bookmarks are unstashed individually, they each produce a single-tab group instead.

Optional sub-properties: The new tab group will have an expanded state/a random color/no title, unless one of the member bookmarks has a `group.collapsed`/`group.color`/`group.title` annotation specifying `true`/a color/a title. If more than one annotation per sub-property is found, the last one will take effect for that sub-property.

Winger uses the original tab group's internal ID as the `group.id`'s value, and captures other sub-properties within the first member bookmark's annotation.

### id

*(any)* e.g.`{"id":17568140614723058}`

No actual effect; nominally indicates that this tab is a "parent" (or "opener") of one or more other tabs in the same window. This property serves as a referential target for one or more [`openerTabId`](#openerTabId)-annotated bookmarks inside the same folder. 

`id` can have any unique value. Winger generates it by taking an epoch time stamp (a number unique to a particular millisecond during the stash operation) and the tab's ID (a number unique only among all tab IDs in the current session), combining them as strings and then converting the result back into a number. (Before v2.12.0, it was a string made from combining the containing folder's ID and the tab's ID.)

Sufficient uniqueness allows for `id`-and/or-`openerTabId`-annotated bookmarks to be freely moved between folders, unlikely to accidentally disrupt or join another "tab family".

When unstashing a folder that has more than one bookmark with the same `id`, only the last of them will become a valid target as the "parent". (Before v2.12.0, duplicate `id` annotations caused an error.)

See [`openerTabId`](#openerTabId) for more details.


### muted

*(boolean)* `{"muted":true}`

**This tab is muted.**


### openerTabId

*(any)* e.g.`{"openerTabId":17568140614723058}`

**This tab is a "child" of another tab (opened from a link in another tab) in the same window.** Extensions like Tree Style Tabs, Sidebery, Select Tabs, etc. can make the relationship tangible and useful.

`openerTabId`'s value should be identical to the value of an [`id`](#id) annotation on another bookmark within the same folder. The relationship is only reproduced by unstashing correctly linked `id`-and-`openerTabId`-annotated bookmarks simultaneously, specifically by unstashing the containing folder.

### parentId

*(any)* e.g.`{"parentId":17568140614723058}`

Alias of [`openerTabId`](#openerTabId).

### pinned

*(boolean)* `{"pinned":true}`

**This tab is pinned.**

Unlike pinned tabs, `pinned`-annotated bookmarks can be positioned anywhere in a folder.
