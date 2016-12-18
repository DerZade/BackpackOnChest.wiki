### Description:
Creates a new item and stores it in the soldier's chestpack. The item can also be a weapon or a magazine. The item(s) won't be added, if adding them would cause an overflow of the backpack.

### Arguments:
**0:** Unit <_OBJECT_>   
**1:** Item/Magazine/Weapon Classname <_STRING_>   
**2:** Amount <_NUMBER_> (optional | default: 1)  

### Return Value:
Nothing

### Examples:
`[player,"FirstAidKit"] call zade_boc_fnc_addItemToChestpack;`  
`[player,"hgun_P07_F",10] call zade_boc_fnc_addItemToChestpack;`