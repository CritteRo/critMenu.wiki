# critMenu.CreateSubMenu

## Usage:

`TriggerEvent('critMenu.CreateSubMenu', _menuID, _parentID, _menuTitle, _menuDesc, _selectText, _upText, _downText, _quitText)`

## Params:

* `_menuID` :: Unique menu ID for the sub menu
* `_parentID` :: Parent menu ID. WARNING: Incorrect menuID will break the menu!
* `_menuTitle` :: Sub menu title
* `_menuDesc` :: Sub menu subtitle
* `_selectText` :: "Select" button text
* `_upText` :: "Up" button text
* `_downText` :: "Down" button text
* `_quitText` :: "Close" button text

## Notes:

* 'Closing' a submenu will automatically open the parentID menu. Currently you cannot fully close a submenu.
