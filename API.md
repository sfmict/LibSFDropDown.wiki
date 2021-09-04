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
Creates a button with DropDownButtonMixin applied.
| Arg    | Type   | Description              |
| ------ | ------ | ------------------------ |
| parent | frame  | the parent of the button |
| width  | number | the width of the button  |
<br>
<br>

```lua
local button = lsfdd:CreateStretchButton([parent[, width[, height[, wrap]]]])
```
Creates a stretch button with DropDownButtonMixin applied.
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
Applies DropDownButtonMixin to the frame and returns the same frame.
| Arg   | Type         | Description                                              |
| ----- | ------------ | -------------------------------------------------------- |
| frame | frame, table | the frame to which DropDownButtonMixin will be applied   |
<br>

## DropDownButtonMixin methods

```lua
button:ddSetSelectedValue(value, [level[, anchorFrame]])
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets value for the button.
| Arg         | Type     | Description                                                     |
| ----------- | -------- | --------------------------------------------------------------- |
| value       | optional | the value that will be compared with the value on the menu item |
| level       | number   | menu level                                                      |
| anchorFrame | frame    | anchor frame for the menu                                           |
<br>
<br>

```lua
button:ddSetSelectedText(text[, icon[, iconInfo]])
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets the text and icon for the button.
| Arg      | Type            | Description            |
| -------- | --------------- | ---------------------- |
| level    | string          | menu level             |
| icon     | string, number  | path to icon or iconID |
| iconInfo | table           | icon info table        |
<br>
<br>

```lua
button:ddSetAutoSetText(enabled)
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets to automatically set the text for the button from the selected menu item (Default: `true`).
| Arg     | Type    | Description                          |
| ------- | ------- | ------------------------------------ |
| enabled | boolean | 'true' to automatically set the text |
<br>
<br>

```lua
button:ddInitialize([level[, value]], initFunction)
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets the initialization function and initializes to set the button text.
| Arg          | Type     | Description                                                  |
| ------------ | -------- | ------------------------------------------------------------ |
| level        | number   | menu level                                                   |
| value        | optional | the value that will be passed to the function `initFunction` |
| initFunction | function | a function that adds buttons to the menu `function(self, level, value)`<br>`self` - button frame<br>`level` - menu level<br>`value` - the value that was passed to `ddInitialize` |
<br>
<br>

```lua
button:ddSetInitFunc(initFunction)
```
Sets the initialization function.
| Arg          | Type     | Description |
| ------------ | -------- | ----------- |
| initFunction | function | a function that adds buttons to the menu `function(self, level, value)`<br>`self` - button frame<br>`level` - menu level<br>`value` - the value that was passed to `ddInitialize` |
<br>
<br>

```lua
button:ddSetDisplayMode(displayMode)
```
Sets the style for the menu.
| Arg         | Type   | Description                                                        |
| ----------- | ------ | ------------------------------------------------------------------ |
| displayMode | string | `nil`, `"menu"` or `"customStyle"` for sets the stlyle of the menu |
<br>
<br>

```lua
button:ddSetNoGlobalMouseEvent(enabled[, frame])
```
Sets a flag for a `frame` or `self` that disables closing the menu when you click on it.
| Arg     | Type    | Description                        |
| ------- | ------- | ---------------------------------- |
| enabled | boolean | 'true' to disable closing the menu |
| frame   | frame   | any frame                          |
<br>
<br>

```lua
button:ddHideWhenButtonHidden([frame])
```
Hooks the `OnHide` event from the `frame` or `self` to close the menu.
| Arg   | Type  | Description |
| ----- | ----- | ----------- |
| frame | frame | any frame   |
<br>
<br>

```lua
button:ddToggle(level, value, anchorFrame[, xOffset[, yOffset]])
```
Openes / closes the menu.
| Arg         | Type     | Description                                                  |
| ----------- | -------- | ------------------------------------------------------------ |
| level       | number   | menu level                                                   |
| value       | optional | the value that will be passed to the function `initFunction` |
| anchorFrame | frame    | anchor frame for the menu                                    |
| xOffset     | number   | x-offset from `anchorFrame`                                  |
| yOffset     | number   | y-offset form `anchorFrame`                                  |
<br>
<br>

```lua
button:ddRefresh([level[, anchorFrame]])
```
Refreshes the menu items.
| Arg         | Type   | Description               |
| ----------- | ------ | ------------------------- |
| level       | number | menu level                |
| anchorFrame | frame  | anchor frame for the menu |
<br>
<br>

```lua
button:ddCloseMenus([level])
```
Closes the menu.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| level | number | menu level  |
<br>
<br>

```lua
button:ddAddSeparator([level])
```
Adds a separator to the menu.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| level | number | menu level  |
<br>
<br>

```lua
button:ddAddSpace([level])
```
Adds an empty line to the menu.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| level | number | menu level  |
<br>
<br>

```lua
button:ddAddButton(info[, level])
```
Adds a button to the menu.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| info  | table  | info table  |
| level | number | menu level  |
<br>

##  Icon info table

```lua
{
    tCoordLeft = 0,  --  left for SetTexCoord func
    tCoordRight = 1,  --  right for SetTexCoord func
    tCoordTop = 0, -- top for SetTexCoord func
    tCoordBottom = 1,  --  bottom for SetTexCoord func
    tSizeX = 16,  --  icon width
    tSizeY = 16,  --  icon height
}
```
<br>

## Info table

It's a table with arguments:
| Arg                  | Value   | Description |
| -------------------- | ------- | ----------- |
| text                 |
| value                |
| func                 |
| checked              |
| isNotRadio           |
| notCheckable         |
| isTitle              |
| disabled             |
| hasArrow             |
| keepShownOnClick     |
| arg1                 |
| arg2                 |
| icon                 |
| iconInfo             |
| indent               |
| remove               |
| order                |
| r                    |
| g                    |
| b                    |
| swatchFunc           |
| hasOpacity           |
| opacity              |
| opacityFunc          |
| cancelFunc           |
| justifyH             |
| fontObject           |
| OnEnter              |
| OnLeave              |
| tooltipWhileDisabled |
| OnTooltipShow        |
| list                 |




