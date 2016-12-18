### Description:
Checks if given item can be stored into soldier's chestpack.

### Arguments:
**0:** unit <_OBJECT_>   
**1:** item/magazine/weapon classname <_STRING_>   
**2:** amount <_NUMBER_> (optional | default: 1)

### Return Value:
can add item? <_BOOL_>

### Examples:
`_bool = [player,"FirstAidKit",2] call zade_boc_fnc_canAddItemToChestpack;`