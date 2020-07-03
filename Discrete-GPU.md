The `surface_sam_hps` driver provides support for power control of the discrete GPU (dGPU) on the Surface Book 2 and Surface Book 3.
By default, the dGPU is turned off at boot.

### Controlling the dGPU Power State

The easiest way to change the dGPU power state is to use the [surface][surface-control] command line utility.
With it installed, simply run `sudo surface dgpu set <state>` where `<state>` is either `on` or `off`.
Alternatively, the dGPU power state can be accessed via its sysfs attribute
```
/sys/bus/acpi/devices/MSHW0153:00/physical_node/dgpu_power
```
i.e. it can be queried and set via this attribute using your standard boolean parameter strings (meaning one of `off`/`0`/`n` or `on`/`1`/`y`).

_Warning:_
It is strongly recommended you unload the graphics driver (e.g. `nvidia` or `nouveau`) before disabling the dGPU dynamically.
While it seems possible to disable the dGPU with the `nvidia` driver loaded programs using it will crash even though the driver itself won't.
Unloading the module only succeeds when no program is using the dGPU and is therefore safe step to avoid such crashes.

#### Via Module Parameters

The dGPU power-state can also be automatically set when the HPS module is loaded or unloaded via the following module parameters:

- `dgpu_power_init`:
  - Description: The power-state to set when loading this module.
  - Values: `0` (off), `1` (on), `-1` (as is).
  - Default: `0` (off).

- `dgpu_power_exit`:
  - Description: The power-state to set when unloading this module.
  - Values: `0` (off), `1` (on), `-1` (as is).
  - Default: `1` (on).

- `dgpu_power_susp`:
  - Description: The power-state to set when suspending the device.
    The previous power-state will be restored when resuming.
  - Values: `0` (off), `1` (on), `-1` (as is).
  - Default: `-1` (as-is).

_Warning:_
By default, the dGPU is turned off when the HPS module loads, changing this behavior may have unwanted side-effects.
Some desktop-environments (including Gnome) claim the dGPU when it is turned on during their initialization phase.
This will result in you being unable to unload the graphics driver and ultimately crashes or hang-ups when you disable the dGPU dynamically.
Keeping the dGPU disabled during this initialization phase avoids this problem, so if you want the dGPU to be permanently powered on, you may want to write a script that runs after you log in into your desktop environment.