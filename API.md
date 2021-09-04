LibSFDropDown is designed to be embedded into the addons that use it.
The user should never have to worry about what version of the library they have, or even really be aware of the library’s existence.

Embedding the library is a fairly simple task. Simply include LibSFDropDown.xml in your addon’s files and add it into your TOC to be loaded.  
Make sure that you include [LibStub](https://wowpedia.fandom.com/wiki/LibStub) as well, and that it loaded before LibSFDropDown.

## Pulling the library into your addon

```lua
local lsfdd = LibStub("LibSFDropDown-1.1")
```
<br>

## The library methods

```lua
local button = lsfdd:CreateButton([parent[, width]])
```
Creates a button with DropDownButtonMixin applied
| Arg    | Type   | Description              |
| ------ | ------ | ------------------------ |
| parent | frame  | the parent of the button |
| width  | number | the width of the button  |
<br>
<br>

```lua
local button = lsfdd:CreateStretchButton([parent[, width[, height[, wrap]]]])
```
Creates a stretch button with DropDownButtonMixin applied
| Arg    | Type    | Description              |
| ------ | ------- | ------------------------ |
| parent | frame   | the parent of the button |
| width  | number  | the width of the button  |
| height | number  | the height of the button |
| wrap   | boolean | 'true' to wrap text      |
<br>
<br>

```lua
lsfdd:SetMixin(frame)
```
Applies DropDownButtonMixin to the frame and returns the same frame
| Arg   | Type         | Description                                              |
| ----- | ------------ | -------------------------------------------------------- |
| frame | frame, table | the frame to whitch DropDownButtonMixin will be applied  |
<br>

## DropDownButtonMixin methods

```lua
button:ddSetSelectedValue(value, [level[, anchorFrame]])
```
<br>
<br>

```lua
button:ddSetSelectedText(text[, icon[, iconInfo]])
```
<br>
<br>

```lua
button:ddSetAutoSetText(enabled)
```
<br>
<br>

```lua
button:ddInitialize([level[, value]], initFunction)
```
<br>
<br>

```lua
button:ddSetInitFunc(initFunction)
```
<br>
<br>

```lua
button:ddSetDisplayMode(displayMode)
```
<br>
<br>

```lua
button:ddSetNoGlobalMouseEvent(enabled[, frame])
```
<br>
<br>

```lua
button:ddHideWhenButtonHidden([frame])
```
<br>
<br>

```lua
button:ddToggle(level, value, anchorFrame[, xOffset[, yOffset]])
```
<br>
<br>

```lua
button:ddRefresh([level[, anchorFrame]])
```
<br>
<br>

```lua
button:ddCloseMenus([level])
```
<br>
<br>

```lua
button:ddAddSeparator([level])
```
<br>
<br>

```lua
button:ddAddSpace([level])
```
<br>
<br>

```lua
button:ddAddButton(info[, level])
```