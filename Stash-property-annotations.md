Stash property annotations
# (This document is a work in progress)

## Introduction

Winger's *stash* action turns tabs-in-a-window into bookmarks-in-a-folder. *Property annotations* are how Winger captures certain properties of windows and tabs within the respective folders and bookmarks. Winger's *unstash* action then recognises and reproduces the captured properties, along with the usual titles and urls, in the new windows and tabs accordingly.

An annotation is a **JSON-format string** that encodes one or more properties, **appended to the title** of a folder or bookmark. Not all properties need capture (obviously ones that are absent or have a false-y value), and thus not all folders and bookmarks have annotations.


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

Since a window can only have one active tab, if there's more than one `active`-annotated bookmark inside a folder, only the last one will unstash into the active tab.

### `container`

*(string)* e.g. `{"container":"Work"}`

**This tab is in a container of this name.** If such a container doesn't exist in the current profile, Winger will automatically create it to guarantee containment.

Since private windows cannot have container tabs, when an `incognito`-or-`private`-annotated folder is unstashed, `container` annotations on bookmarks inside it are ignored.

Why only capture names of containers? The actual tab property associated with containers, `cookieStoreId`, is only unique within a profile and therefore not portable across profiles. The most portable and useful identifying detail of a container is its name; a "Banking" container tab for example, if stashed and synced to another profile, is likely a tab you want reproduced in the other profile's own "Banking" container. 

### `group`

*({ id: any, collapsed?: boolean, color?: string, title?: string })*  
e.g. `{"group":{"id":1755352783627062}}`  
e.g. `{"group":{"id":1755352783627062,"collapsed":true,"color":"orange","title":"Recipes"}}`

**This tab is a member of a tab group.**

The `group` property requires an `id` sub-property of any value. When a folder is unstashed, all its bookmarks that share the same `group.id` value will become members of a tab group. Unlike tabs, these bookmarks don't need to be adjacent to each other; they only need to be inside the same folder.

A multi-tab group is only fully reproduced by unstashing member bookmarks simultaneously i.e. by unstashing the containing folder. If member bookmarks are each unstashed on their own, they each produce a one-tab group.

Optional sub-properties: The new tab group will have a collapsed state/a random color/no title unless one of the member bookmarks has a `group.collapsed`/`group.color`/`group.title` annotation specifying `true`/a color/a title. If more than one annotation per sub-property is found, the last one will take effect for that sub-property.

Winger uses the original tab group's internal id as the `group.id`'s value, and assigns any sub-property annotations to the first member bookmark.


### id

*(any)* e.g.`{"id":17568140614723058}`

No actual effect; nominally indicates that this tab is a "parent" (or "opener") of one or more other tabs in the same window. Technically this annotation serves as a target for one or more [`openerTabId`](#openerTabId)-annotated bookmarks inside the same folder. 

`id` can have any unique value. Winger generates it by taking an epoch time stamp (a number unique to a particular millisecond during the stash operation) and the tab's id (a number unique only among all tab ids in the current session), combining them as strings and then converting the result back into a number. (Before v2.12.0, it was a string made from combining the containing folder's id and the tab's id.)

Sufficient uniqueness allows for `id`-and/or-`openerTabId`-annotated bookmarks to be freely moved between folders, unlikely to accidentally disrupt or join another "tab family".

When unstashing a folder that has more than one bookmark with the same `id`, only the last of them will become a valid "parent". (Before v2.12.0, duplicate `id`s caused an error.)

See [`openerTabId`](#openerTabId) for more details.


### muted

*(boolean)* `{"muted":true}`

**This tab is muted.**


### openerTabId

*(any)* e.g.`{"openerTabId":17568140614723058}`

**This tab is a "child" of another tab (opened from a link in another tab) in the same window.** Extensions can make the relationship tangible and useful e.g. Tree Style Tabs, Sidebery, Select Tabs, etc. 

`openerTabId`'s value should be identical to the value of an [`id`](#id) annotation on another bookmark within the same folder. The relationship is only reproduced by unstashing correctly linked `id`-and-`openerTabId`-annotated bookmarks simultaneously i.e. by unstashing the containing folder.

### parentId

*(any)* e.g.`{"parentId":17568140614723058}`

Alias of [`openerTabId`](#openerTabId).

### pinned

*(boolean)* `{"pinned":true}`

**This tab is pinned.**

A `pinned`-annotated bookmark may be positioned anywhere in a folder; when the folder is unstashed, the reproduced tab will still get pinned to the start of the tab list.
