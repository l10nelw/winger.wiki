This document assumes familiarity with web extension development.

## Request information about windows from Winger

Winger manages and stores certain data associated with windows; this data can be accessed by other extensions via this API. Let's look at some examples first, then an explanation in detail on how to use the API.

### Examples

Get names of all open windows:
```js
const windowInfos = await browser.runtime.sendMessage('winman@lionelw', { 
  type: 'info', 
  properties: ['givenName'],
});
```
Get a window's name and last-focused time:
```js
const windowInfos = await browser.runtime.sendMessage('winman@lionelw', { 
  type: 'info', 
  properties: ['givenName', 'lastFocused'],
  windowIds: [3],
});
```

### Syntax

`'winman@lionelw'` is Winger's extension ID. An information request requires `type: 'info'` in the message object.

- `properties`

  What specific information is being requested, specified as an array of keys to look up. Available keys are:

  - `'givenName'` – Name of a window, assigned by the user via Winger
  - `'lastFocused'` – The last epoch time a window was focused, as recorded by Winger
  - `'firstSeen'` – The epoch time a window was created while Winger was active, or otherwise the first time a window was encountered by Winger

- `windowIds` (optional)

  An array of window IDs. If absent, request information for all open windows.

### Return value

A Promise that fulfills with an array of window objects, each containing the window ID and the requested properties.