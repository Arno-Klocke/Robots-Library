# Robots-Library

Robot definitions (`.xml` + `.3dm` geometry) for the [Robots](https://github.com/visose/Robots) plugin for Grasshopper (Rhino 8).

Maintained by Arno Klocke, Bayonne (France) -
[LinkedIn](https://www.linkedin.com/in/arno-klocke-a56015210/) - klockearno@gmail.com

## Robots

| Folder | Robot | Notes |
|---|---|---|
| `YaskawaHC10/` | Yaskawa HC10 (YRC1000) | Declared with `manufacturer="Yaskawa"`: needs the [`yaskawa` branch of my fork](https://github.com/Arno-Klocke/Robots/tree/yaskawa). Per-axis `controllerSign`, `controllerOffset`, `pulseSign`, `pulseOffset` and `pulsesPerDegree` are read from the XML. |
| `YaskawaAR2010_R2L/` | Yaskawa AR2010 + R2L positioner (J7/J8) | Two variants: `YaskawaAR2010_R2L` and `_COL` (collision meshes). Declared with `manufacturer="Yaskawa"`: needs the [`yaskawa` branch of my fork](https://github.com/Arno-Klocke/Robots/tree/yaskawa). Joint degrees follow the Joint frame of the pendant. |
| `PAROL6/` | PAROL6 desktop robot | See the comments at the top of `PAROL6.xml` for axis conventions. |
| `KIT-DDF/` | Igus ReBeL 6DOF | |

## Usage

The plugin reads robots from one flat folder, with each `.xml` next to its `.3dm`.

1. Copy the `.xml` and `.3dm` of the robot you want (the two files with the same name) into your local library folder.
2. Point the plugin to that folder in its library settings (`localLibraryPath`).
3. Restart Rhino, then load the robot with the *Load Robot System* component.

## Notes

These definitions are provided as-is. Check the kinematics, limits and tool/base values against your own cell before running a real robot.
