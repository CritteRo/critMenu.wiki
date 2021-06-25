# critMenu.ModifyMenu

## Usage:

`TriggerEvent('critMenu.ModifyMenu', _menuID, _menuTitle, _menuSubtitle, _selectText, _upText, _downText, _quitText)`

## Params:

* `_menuID` :: Existing menu ID that you want to modify. 
* `_menuTitle` :: Menu title.
* `_menuSubtitle` :: Menu subtitle.
* `_selectText`, `_upText`, `_downText`, `_quitText` :: Text for select, up, down and exit menu buttons, showing on bottom-right side of the page.

## Notes:

* Needs to be an existing menu.
* Works on both primary menus and submenus.
* (For submenus) You cannot change the parent menu ID.
* You cannot change from primary menu to submenu or from submenu to primary menu.