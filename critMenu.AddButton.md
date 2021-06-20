# critMenu.AddButton

## Usage:

`TriggerEvent('critMenu.ShowMenu', _menuID)`

## Params:

* `_menuID` :: Unique menu ID that you want to show. Using a non-existent menu id will cause a client-side console error.

## Example:

`TriggerEvent('critMenu.CreateMenu', "test", "_menuTitle", "_menuDesc", "_selectText", "_upText", "_downText", "_quitText")`

`RegisterCommand('showmenu', function()
    TriggerEvent('critMenu.ShowMenu', "test")
end)`