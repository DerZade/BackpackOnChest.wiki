### Description:
Checks if given item can be stored into soldier's chestpack.

### Arguments:
**0:** Unit <_OBJECT_>   
**1:** Item/Magazine/Weapon classname <_STRING_>   
**2:** Amount <_NUMBER_> (optional | default: 1)

### Return Value:
Can add item? <_BOOL_>

### Examples:
`_bool = [player,"FirstAidKit",2] call zade_boc_fnc_canAddItemToChestpack;`