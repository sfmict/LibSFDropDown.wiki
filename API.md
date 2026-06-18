LibSFDropDown is designed to be embedded into the addons that use it.
The user should never have to worry about what version of the library they have, or even really be aware of the library’s existence.

Embedding the library is a fairly simple task. Simply include LibSFDropDown.xml in your addon’s files and add it into your TOC to be loaded.  
Make sure that you include [LibStub](https://wowpedia.fandom.com/wiki/LibStub) as well, and that it loaded before LibSFDropDown.

## Pulling the library into your addon

```lua
local lsfdd = LibStub("LibSFDropDown-1.5")
```
<br>

## The library methods

```lua
local button = lsfdd:CreateButton([parent[, width]])
```
Creates a button with [DropDownButtonMixin](https://github.com/sfmict/LibSFDropDown/wiki/API#dropdownbuttonmixin-methods) applied.
| Arg    | Type   | Description              |
| ------ | ------ | ------------------------ |
| parent | frame  | the parent of the button |
| width  | number | the width of the button  |
<br>
<br>

```lua
local button = lsfdd:CreateModernButton([parent[, width]])
```
Creates a button with [DropDownButtonMixin](https://github.com/sfmict/LibSFDropDown/wiki/API#dropdownbuttonmixin-methods) applied.
| Arg    | Type   | Description              |
| ------ | ------ | ------------------------ |
| parent | frame  | the parent of the button |
| width  | number | the width of the button  |
<br>
<br>

```lua
local button = lsfdd:CreateStretchButton([parent[, width[, height[, wrap]]]])
```
Creates a stretch button with [DropDownButtonMixin](https://github.com/sfmict/LibSFDropDown/wiki/API#dropdownbuttonmixin-methods) applied.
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
Applies [DropDownButtonMixin](https://github.com/sfmict/LibSFDropDown/wiki/API#dropdownbuttonmixin-methods) to the frame and returns the same frame.
| Arg   | Type         | Description                                              |
| ----- | ------------ | -------------------------------------------------------- |
| frame | frame, table | the frame to which [DropDownButtonMixin](https://github.com/sfmict/LibSFDropDown/wiki/API#dropdownbuttonmixin-methods) will be applied   |
<br>
<br>

```lua
lsfdd:IterateCreatedButtons()
```
Iterates the created buttons.
<br>
<br>

```lua
lsfdd:IterateCreatedModernButtons()
```
Iterates the created modern buttons.
<br>
<br>

```lua
lsfdd:IterateCreatedStretchButtons()
```
Iterates the created stretchable buttons.
<br>
<br>

```lua
lsfdd:GetMenu([level])
```
Returns the menu of the specified level.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| level | number | menu level  |
<br>
<br>

```lua
lsfdd:IterateMenus()
```
Iterates the menus.
<br>
<br>

```lua
lsfdd:IterateMenuButtons([level])
```
Iterates the buttons of the specified menu level.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| level | number | menu level  |
<br>
<br>

```lua
lsfdd:IterateSearchFrames()
```
Iterates the search frames.
<br>
<br>

```lua
lsfdd:IterateSearchFrameButtons([num])
```
Iterates the buttons of the specified search frame.
| Arg | Type   | Description            |
| --- | ------ | ---------------------- |
| num | number | number of search frame |
<br>
<br>

```lua
lsfdd:CreateMenuStyle(name[, overwrite], frameFunc)
```
Creates the menu style. Returns `true` if the style is created.
| Arg       | Type                | Description |
| --------- | ------------------- | ----------- |
| name      | string              | style name  |
| overwrite | boolean             | rewrite if the style with the same name exists |
| frameFunc | function(menuFrame) | the function that returns a style frame |
<br>
<br>

```lua
lsfdd:SetDefaultStyle(name)
```
Sets the default menu style.
| Arg       | Type                | Description |
| --------- | ------------------- | ----------- |
| name      | string              | style name  |
<br>
<br>

```lua
lsfdd:SetMenuStyle(name)
```
Sets style with name "menu".
| Arg       | Type                | Description |
| --------- | ------------------- | ----------- |
| name      | string              | style name  |
<br>

## DropDownButtonMixin methods

```lua
button:ddSetSelectedValue(value, [level[, anchorFrame]])
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets value for the button.
| Arg         | Type              | Description                                                     |
| ----------- | ----------------- | --------------------------------------------------------------- |
| value       | optional          | the value that will be compared with the value on the menu item |
| level       | number            | menu level                                                      |
| anchorFrame | frame or "cursor" | anchor frame for the menu                                       |
<br>
<br>

```lua
button:ddGetSelectedValue()
```
Returns the value of the button.
<br>
<br>

```lua
button:ddSetSelectedText(text[, icon[, iconInfo[, iconOnly[, fontObject[, font]]]]])
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets the text and icon for the button.
| Arg        | Type            | Description                     |
| ---------- | --------------- | ------------------------------- |
| text       | string          | text that's set to the button   |
| icon       | string, number  | path to icon or iconID or atlas |
| iconInfo   | table           | [icon info table](https://github.com/sfmict/LibSFDropDown/wiki/API#icon-info-table) |
| iconOnly   | boolean         | stretches the texture to the width of the button |
| fontObject | fontObject      | the font object for button text |
| font       | font            | the font for button text        |    
<br>
<br>

```lua
button:ddSetAutoSetText(enabled)
```
Only for the button that was created by `lsfdd:CreateButton()`.  
Sets to automatically set the text for the button from the selected menu item (Default: `true`).
| Arg     | Type    | Description                          |
| ------- | ------- | ------------------------------------ |
| enabled | boolean | `true` to automatically set the text |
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
| initFunction | function | a function that adds buttons to the menu `function(self, level, value)`<br>`self` - button frame<br>`level` - menu level<br>`value` - the value that was passed to `ddInitialize` or `ddToggle` |
<br>
<br>

```lua
button:ddSetInitFunc(initFunction)
```
Sets the initialization function.
| Arg          | Type     | Description |
| ------------ | -------- | ----------- |
| initFunction | function | a function that adds buttons to the menu `function(self, level, value)`<br>`self` - button frame<br>`level` - menu level<br>`value` - the value that was passed to `ddToggle` |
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
button:ddSetMenuButtonHeight(height)
```
Sets the height of the menu button
| Arg    | Type   | Description                     |
| ------ | ------ | ------------------------------- |
| height | number | menu button height (default 20) |
<br>
<br>

```lua
button:ddSetMaxHeight(height)
```
Sets the maximum height of the menu if the menu is higher then scrolling is added.
| Arg    | Type   | Description         |
| ------ | ------ | ------------------- |
| height | number | maximum menu height |
<br>
<br>

```lua
button:ddSetMinMenuWidth(width)
```
Sets the minimum width of the menu.
| Arg   | Type   | Description         |
| ----- | ------ | ------------------- |
| width | number | minimum menu height |
<br>
<br>

```lua
button:ddSetOpenMenuUp(enabled)
```
Sets the menu opening direction.
| Arg     | Type    | Description                 |
| ------- | ------- | --------------------------- |
| enabled | boolean | if `true` the menu opens up |
<br>
<br>

```lua
button:ddIsOpenMenuUp()
```
Return `true` if the menu opens up.
<br>
<br>

```lua
button:ddSetValue(value)
```
Sets the `value` that will be passed to the `initFunction` function if the `value` passed in `ddToggle` is nill.
| Arg    | Type | Description         |
| ------ | ---- | ------------------- |
| height | any  | any value           |
<br>
<br>

```lua
button:ddToggle(level, value, anchorFrame[, point][, rPoint][, xOffset[, yOffset]])
```
Openes / closes the menu.
| Arg         | Type              | Description                                                  |
| ----------- | ----------------- | ------------------------------------------------------------ |
| level       | number            | menu level                                                   |
| value       | optional          | the value that will be passed to the function `initFunction` |
| anchorFrame | frame or "cursor" | anchor frame for the menu                                    |
| point       | string            | point of frame                                               |
| rPoint      | string            | point of relative frame                                      |
| xOffset     | number            | x-offset from `anchorFrame`                                  |
| yOffset     | number            | y-offset form `anchorFrame`                                  |
<br>
<br>

```lua
button:ddRefresh([level[, anchorFrame]])
```
Refreshes the menu items.
| Arg         | Type              | Description               |
| ----------- | ----------------- | ------------------------- |
| level       | number            | menu level                |
| anchorFrame | frame or "cursor" | anchor frame for the menu |
<br>
<br>

```lua
button:ddIsMenuShown([level])
```
Returns `true` if the menu is open for that button.
| Arg         | Type              | Description               |
| ----------- | ----------------- | ------------------------- |
| level       | number            | menu level                |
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
button:ddGetSeparatorInfo()
```
Returns separator info table.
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
button:ddGetSpaceInfo([level])
```
Returns space info table.
<br>
<br>

```lua
button:ddAddButton(info[, level])
```
Adds a button to the menu.
| Arg   | Type   | Description |
| ----- | ------ | ----------- |
| info  | table  | [info table](https://github.com/sfmict/LibSFDropDown/wiki/API#info-table)  |
| level | number | menu level  |
<br>
<br>

```lua
button:ddEasyMenu(menuList, anchorFrame[, xOffset, yOffset[, displayMode]])
```
Sets and opens the menu from the menuList table.
| Arg         | Type              | Description                                                    |
| ----------- | ----------------- | -------------------------------------------------------------- |
| menuList    | table             | menuList table                                                 |
| anchorFrame | frame or "cursor" | anchor frame for the menu                                      |
| xOffset     | number            | x-offset from `anchorFrame`                                    |
| yOffset     | number            | y-offset from `anchorFrame`                                    |
| displayMode | string            | `nil`, `menu` or `customStyle` for sets the stlyle of the menu |
<br>

##  Icon info table

It's a table with arguments:
| Arg          | Value         | Description                   |
| -------------| ------------- | ----------------------------- |
| tCoordLeft   | [0.0 - 1.0]   | left for SetTexCoord func     |
| tCoordRight  | [0.0 - 1.0]   | right for SetTexCoord func    |
| tCoordTop    | [0.0 - 1.0]   | top for SetTexCoord func      |
| tCoordBottom | [0.0 - 1.0]   | bottom for SetTexCoord func   |
| tSizeX       | [number]      | icon width                    |
| tSizeY       | [number]      | icon height                   |
| tWrap        | [nil, string] | horizontal wrapping type from SetTexture function |
| r            | [0.0 - 1.0]   |  -- r for SetVertexColor func |
| g            | [0.0 - 1.0]   |  -- g for SetVertexColor func |
| b            | [0.0 - 1.0]   |  -- b for SetVertexColor func |
| a            | [0.0 - 1.0]   |  -- a for SetVertexColor func |
<br>

## Info table

It's a table with arguments:
| Arg                  | Value                                      | Description    |
| -------------------- | ------------------------------------------ | -------------- |
| text                 | [string, function(self, arg1, arg2)]       | the text of the button or function that returns the text |
| value                | [optional]                                 | the value that is set to button.value |
| func                 | [function(self, arg1, arg2, checked)]      | the function that is called when you click the button |
| checked              | [nil, true, function(self, arg1, arg2)]    | check the button if true or function returns true |
| isNotRadio           | [nil, true]                                | check the button uses radial image if false check box image if true |
| notCheckable         | [nil, true]                                | shrink the size of the buttons and don't display a check box |
| isTitle              | [nil, true]                                | if it's a title the button is disabled and the font color is set to yellow |
| disabled             | [nil, true, function(self, arg1, arg2)]    | disable the button and show an invisible button that still traps the mouseover event so menu doesn't time out |
| hasArrow             | [nil, true]                                | show the expand arrow for multilevel menus |
| hasArrowUp           | [nil, true]                                | the same as `hasArrow` but opens the menu up |
| keepShownOnClick     | [nil, true]                                | don't hide the dropdownlist after a button is clicked |
| arg1                 | [optional]                                 | this is the first argument used by `info.func` |
| arg2                 | [optional]                                 | this is the second argument used by `info.func` |
| icon                 | [texture]                                  | an icon or an atlas for the button |
| iconOnly             | [nil, true]                                | stretches the texture to the width of the button |
| iconInfo             | [table]                                    | [icon info table](https://github.com/sfmict/LibSFDropDown/wiki/API#icon-info-table) |
| indent               | [number]                                   | number of pixels to pad the button on the left side |
| remove               | [function(self, arg1, arg2)]               | the function that is called when you click the remove button |
| removeDoNotHide      | [nil, true]                                | don't hide menu when clicking remove button |
| order                | [function(self, delta, arg1, arg2)]        | the function that is called when you click the up or down arrow button |
| hasColorSwatch       | [nil, true]                                | show color swatch or not, for color selection |
| r                    | [0.0 - 1.0]                                | red color value of the color swatch |
| g                    | [0.0 - 1.0]                                | green color value of the color swatch |
| b                    | [0.0 - 1.0]                                | blue color value of the color swatch |
| swatchFunc           | [function]                                 | function called by the color picker on color change |
| hasOpacity           | [nil, ture]                                | show the opacity slider on the colorpicker frame |
| opacity              | [0.0 - 1.0]                                | percentatge of the opacity, 1.0 is fully shown, 0 is transparent |
| opacityFunc          | [function]                                 | function called by the opacity slider when you change its value |
| cancelFunc           | [function(previousValues)]                 | function called by the colorpicker when you click the cancel button (it takes the previous values as its argument) |
| justifyH             | [nil, "CENTER", "RIGHT"]                   | justify button text |
| fontObject           | [fontObject]                               | the font object replacement for Normal and Highlight |
| disabledFontObject   | [fontObject]                               | the font object replacement for `info.disabled` |
| rightFontObject      | [fontObject]                               | the font object replacement for `info.rightText` |
| font                 | [font]                                     | the font replacement for Normal and HighLight |
| disabledFont         | [font]                                     | The font replacement for `info.disabled` |
| rightFont            | [font]                                     | the font replacement for `info.rightText` |
| OnEnter              | [function(self, arg1, arg2)]               | handler `OnEnter` |
| OnLeave              | [function(self, arg1, arg2)]               | handler `OnLeave` |
| tooltipWhileDisabled | [nil, true]                                | show the tooltip, even when the button is disabled |
| OnTooltipShow        | [function(self, tooltipFrame, arg1, arg2)] | handler tooltip show |
| ---                  | ---                                        | --- |
| widgets              | [table]                                    | A table of widgets, that adds mini buttons to the button, looks like <pre>{<br>  {<br>    width = [nil, number], -- width of widget, default 16<br>    height = [nil, number], -- height of widget, default 16<br>    icon = [texture], -- An icon or an atlas for the widget<br>    iconInfo = [nil, table], -- [icon info table](https://github.com/sfmict/LibSFDropDown/wiki/API#icon-info-table)<br>    OnClick = [function(infoBtn, arg1, arg2)] -- The function that is called when you click the button<br>    OnEnter = [function(infoBtn, arg1, arg2)] -- Handler OnEnter<br>    OnLeave = [function(infoBtn, arg1, arg2)] -- Handler OnLeave<br>    OnTooltipShow = [function(infoBtn, tooltipFrame, arg1, arg2)] -- Handler tooltip show<br>  },<br>}</pre> |
| ---                  | ---                                        | --- |
| customFrame          | [frame]                                    | Allows this button to be a completely custom frame |
| fixedWidth           | [nil, true]                                | If nil then custom frame is stretched |
| OnLoad               | [function(customFrame)]                    | Function called when the custom frame is attached |
| ---                  | ---                                        | --- |
| search               | [function(searchString, infoText, infoRightText, btnInfo, highlightColorCode, defaultFunc)] | Optional custom search function, must return `true/false, textHighlighted/nil, rightTextHighlighted/nil` |
| highlightColor       | [nil, hex color]                           | A color for highlighted found text, default `ffd200` |
| hideSearch           | [nil, true]                                | Remove SearchBox if info.list displays as scroll menu |
| autoFocus            | [nil, true]                                | Auto focus SearchBox if it's visible |
| listMaxSize          | [nil, number]                              | Number of max size info.list, after a scroll frame is added, default `20` |
| searchAlways         | [nil, true]                                | Always displays search, regardless of list size |
| list                 | [table]                                    | the table of info buttons, if there are more than 20 buttons, a scroll frame is added |