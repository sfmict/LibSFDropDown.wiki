## Create default menu
```lua
local lsfdd = LibStub("LibSFDropDown-1.1")
local button = lsfdd:CreateButton(parentFrame)
button:SetPoint("TOPLEFT")
button:ddSetSelectedValue(1)

local function selectFunction(menuButton)
  button:ddSetSelectedValue(menuButton.value)
  -- some code
end

button:ddInitialize(function(self, level)
  local info = {}

  for i = 1, 10 do
    info.text = "Text"..i
    info.value = i
    info.func = selectFunction
    self:ddAddButton(info, level)
  end
end)
```
