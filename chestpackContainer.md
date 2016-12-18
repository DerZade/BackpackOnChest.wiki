### Description:
Returns the cargo container of a unit's chestpack. Note that this is only a prop and does not contain any items. Items which were added with vanilla commands like 'addWeaponCargo' etc. will be ignored. You have to use the provided functions instead.


### Arguments:
**0:** Unit <_OBJECT_>   

### Return Value:
Cargo Container or objNull <_OBJECT_>

### Examples:
`_container = [player] call zade_boc_fnc_chestpackContainer;`