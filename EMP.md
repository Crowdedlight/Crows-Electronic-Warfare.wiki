### General
Module fires an EMP on the selected spot. If no object is chosen an object symbolizing the EMP bomb is spawned and the EMP is fired outwards from that. Its fired with a radius selected by zeus. Players will hear the EMP effect up to twice the distance of the range. However, the effect and shockwave are only felt for players inside the range of the EMP. 

Units or vehicles can be set as immune against the EMP with the zeus module. If a vehicle is set to immune any unit inside when the EMP goes off will also be immune. 

The EMP will knock out lights, vehicle engines/turrets and other electrical equipment. TFAR SR and LR will still be in inventory, but that specific LR or SL will be unusable from then on. However, picking up another SW or LR that was not affected by EMP will work for the player. (Vehicle radios caught in the blast is also destroyed).

Equipment like GPS, microdagr, minedetector etc. is removed. Any watch other than analog will be replaced with analog watch. 

Zeus can decide if any primary or pistol scope with "intergrated NV/Thermal" should be kept, removed or replaced with an aim-point scope. Any other scope is not touched. 

Any binoculars that are not the standard binoculars or variants that have no electronics will be either removed or replaced with standard binoculars, depending on the setting set by Zeus. This was the only way to remove the NV/Thermal capabilities while still providing the base magnifying effect. 

Some binoculars added by extra mods which are not electrical might still be replaced or removed as I can not cover every single modded item.   

Video of the EMP:
https://www.youtube.com/watch?v=xUDXe-0ticw

### Scripting triggering
You can manually trigger a EMP by script by throwing an CBA serverEvent as shown below. Gets the same setting options as when using the zeus module. 
```sqf
// _pos: position asl
// _unit: the object/unit its placed on, objNull if using position instead of unit
// _range: The range the EMP is effective in meters. It can be seen further away, but this is the range of the "growing half-dome effect" and the radius where units will loose electric equipment
// _spawnDevice: spawning a "device" at position of EMP, or fire the EMP without spawning a device
// _scopeMode: How should it handle scope with built-in NV or Thermal. 0: Do not remove, 1: replace with basegame 1x scope, 2: remove without giving a replacement 
// _binoMode: How should it handle binoculars with built-in NV or Thermal. 0: Do not remove, 1: replace with basegame binocular, 2: remove without giving a replacement 
["crowsEW_emp_eventFireEMP", [_pos, _unit, _range, _spawnDevice, _scopeMode, _binoMode]] call CBA_fnc_serverEvent;

//example: Fire EMP at position with 500m radius without spawning a "device" object and remove any scopes or binos with NV or thermal built-in.  
["crowsEW_emp_eventFireEMP", [[2508.64,5681.47,171.718], objNull, 500, false, 2, 2]] call CBA_fnc_serverEvent;
```