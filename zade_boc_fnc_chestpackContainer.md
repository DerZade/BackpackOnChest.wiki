### Description:
Returns the cargo container of a unit's chestpack. Note that this is only a prop and does not contain any items. Items which were added with vanilla commands like 'addWeaponCargo' etc. will be ignored. You have to use the provided [functions](https://github.com/DerZade/BackpackOnChest/wiki/Functions) instead.


### Arguments:
**0:** Unit _\<OBJECT\>_   

### Return Value:
Cargo Container or objNull _\<OBJECT\>_

### Examples:
`_container = [player] call zade_boc_fnc_chestpackContainer;`