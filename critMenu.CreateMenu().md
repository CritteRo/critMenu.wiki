# critMenu.CreateMenu()

## Usage:
`TriggerEvent('critMenu.CreateMenu', _menuID, _menuTitle, _menuDesc, _selectText, _upText, _downText, _quitText)`

## Params:

* `_menuID` :: Unique menu ID.
* `_menuTitle` :: Menu title.
* `_menuDesc` :: Menu subtitle.
* `_selectText`, `_upText`, `_downText`, `_quitText` :: Text for select, up, down and exit menu buttons, showing on bottom-right side of the page.

## Screenshot:

![critMenu.CreateMenu() example screenshot](https://i.gyazo.com/5b8f7612d468a3f4c3ae5d285ecebfc4.jpg)

## Notes:

* Whenever you want to add/modify/remove buttons from a menu, _menuID will be used to reference that button.
* You can use `critMenu.ShowMenu(_menuID)` event to show the menu. Should NOT run in a loop.
* Only one menu can be shown at a time. 
