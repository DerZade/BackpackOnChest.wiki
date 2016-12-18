### Description:
Returns array with all items (of any kind, even weapons) in chestpack of the given unit.

### Arguments:
**0:** Unit _\<OBJECT\>_   
**1:** Return magazines aswell _\<BOOL\>_ (optional | default: true)
### Return Value:
Items  _\<ARRAY\>_

### Examples:
`_items = [player, false] call zade_boc_fnc_chestpackItems;`