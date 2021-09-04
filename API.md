LibSFDropDown is designed to be embedded into the addons that use it.
The user should never have to worry about what version of the library they have, or even really be aware of the library’s existence.

Embedding the library is a fairly simple task. Simply include LibSFDropDown.xml in your addon’s files and add it into your TOC to be loaded.  
Make sure that you include [LibStub](http://www.wowwiki.com/LibStub) as well, and that it loaded before LibSFDropDown.

## Pulling the library into your addon

```lua
local lsfdd = LibStub("LibSFDropDown-1.1")
```

## The library methods

```lua
local button = lsfdd:CreateButton([parent[, width]])
```
| Arg    | Type   | Description              |
| ------ | ------ | ------------------------ |
| parent | frame  | the parent of the button |
| width  | number | the width of the button  |

```lua
local button = lsfdd:CreateStretchButton([parent[, width[, height[, wrap]]]])
```
| Arg    | Type    | Description              |
| ------ | ------- | ------------------------ |
| parent | frame   | the parent of the button |
| width  | number  | the width of the button  |
| height | number  | the height of the button |
| wrap   | boolean | 'true' to wrap text      |



