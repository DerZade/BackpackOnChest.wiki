### Description:
Checks if given item can be stored into soldier's chestpack.

### Arguments:
**0:** Unit _\<OBJECT\>_   
**1:** Item/Magazine/Weapon classname _\<STRING\>_   
**2:** Amount _\<NUMBER\>_ (optional | default: 1)

### Return Value:
Can add item? _\<BOOL\>_

### Examples:
`_bool = [player,"FirstAidKit",2] call zade_boc_fnc_canAddItemToChestpack;`