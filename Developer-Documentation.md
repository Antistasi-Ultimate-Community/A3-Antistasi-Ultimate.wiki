# Utility Functions

### Export Crate To Arms Dealer
    [_target, "modPrefix", "categoryPrefix"] call A3U_fnc_exportCrate;

Can also be used like:

    //crate 1
    this addAction ["copy", {[(_this select 0), "RHS", "rifles"] call A3U_fnc_exportCrate}];
    //crate 2
    this addAction ["copy", {[(_this select 0), "RHS", "snipers"] call A3U_fnc_exportCrate}];

### Draw cargo seats of vehicles, with index
(doesn't always work with sci-fi modded vehicles, due to weird setups)

    [cursorObject] call A3U_fnc_logisticsGrabSeats;

### Logging
    ["Message", _fncPath] call A3U_fnc_log;

### cfgPatches check
    [_class] call A3U_fnc_hasAddon;

### Python Stuff (N/A)