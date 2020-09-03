### Supported Features and Devices

_Note:_ The Surface Book 3 currently requires the module to be built and installed from the `feature/sb3-v2` branch. See [[Testing/Installing|Testing-and-Installing]] for details on the installation process.

| Device                 | Supported Features                                                           | Known Issues/Missing Features                                |
|------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------|
| Surface Book 2         | lid status, battery status, clipboard detach events, performance-modes, dGPU | -                                                            |
| Surface Book 3         | lid status, battery status, performance-modes, dGPU                          | clipboard detach events (#39)                                |
| Surface Laptop         | battery status, keyboard                                                     | caps-lock indicator (#8), performance-modes (#18)            |
| Surface Laptop 2       | battery status, keyboard                                                     | caps-lock indicator (#8), performance-modes (#18)            |
| Surface Laptop 3 (13") | battery status, keyboard, performance-modes                                  | -                                                            |
| Surface Laptop 3 (15") | battery status, keyboard  performance-modes                                  | -                                                            |
| Surface Pro 2017       | battery status, performance-modes                                            | keyboard backlight enabled during suspend (#4)               |
| Surface Pro 6          | battery status, performance-modes                                            | keyboard backlight enabled during suspend (#4)               |
| Surface Pro 7          | battery status, performance-modes                                            | -                                                            |

### Additional information for Features

- [[Clipboard Detachment:|Clipboard-Detachment-for-Surface-Book-2-and-3]] Speeds up clipboard detachment on the Surface Book 2 and 3.
- [[Discrete GPU:|Discrete-GPU]] Control dGPU power and disable it at boot (default). Have a look at this page if you want to use the dGPU with this driver installed.
- [[Performance Modes:|Performance-Modes]] Control performance mode to influence cooling behavior and performance characteristics of the device.