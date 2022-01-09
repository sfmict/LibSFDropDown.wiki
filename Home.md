## LibSFDropDown

It is a small WoW addon library for dropdown menus.

### Usage

```lua
local lsfdd = LibStub("LibSFDropDown-1.4")
-- Create a DropDown Button
local button = lsfdd:CreateButton(parent, width)
-- or Create a Stretch DropDown Button
local button = lsfdd:CreateStretchButton(parent, width, height, wrap)
-- or Create a frame and set an API for it
local frame = CreateFrame("FRAME")
lsfdd:SetMixin(frame)
-- or Create a table and set an API for it
local menu = lsfdd:SetMixin({})
```

### Links

* [The library methods](https://github.com/sfmict/LibSFDropDown/wiki/API#the-library-methods)
* [The button methods](https://github.com/sfmict/LibSFDropDown/wiki/API#dropdownbuttonmixin-methods)
* [Icon info table](https://github.com/sfmict/LibSFDropDown/wiki/API#icon-info-table)
* [Info table](https://github.com/sfmict/LibSFDropDown/wiki/API#info-table)
* [Examples](https://github.com/sfmict/LibSFDropDown/wiki/Examples)