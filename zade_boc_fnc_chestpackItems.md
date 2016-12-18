### Description:
Returns array with all items (of any kind, even weapons) in chestpack of the given unit.

### Arguments:
**0:** Unit <_OBJECT_>   
**1:** Return magazines aswell <_BOOL_> (optional | default: true)
### Return Value:
Items  <_ARRAY_>

### Examples:
`_items = [player, false] call zade_boc_fnc_chestpackItems;`