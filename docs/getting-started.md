# Getting started

[Back to README](../README.md)

## Requirements

- Unity Hub and Unity Editor 2022.3.8f1, matching [ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).
- Git and network access for restoring Unity packages.
- The appropriate Unity build support module if exporting a standalone or web build.

Package versions are recorded in [manifest.json](../Packages/manifest.json) and the package lock file.

## Build and run

```powershell
git clone https://github.com/Parven05/Realm-of-Knowledge.git
cd Realm-of-Knowledge
```

1. In Unity Hub, add the local project folder and open it using Unity 2022.3.8f1.
2. Wait for asset import and package restoration to finish.
3. In the Project window, open [Main Menu.unity](../Assets/Scenes/Main%20Menu.unity).
4. Press **Play** to run the project in the Editor.

To export a build, open **File > Build Settings**, select Windows, macOS or Linux, and check the scene list. Keep **Main Menu**, **Game** and **Fun** enabled in that order. Select **Build**, then choose an output directory.

## First run

Choose Classic or Fun in the main menu. Use WASD and the mouse to navigate. Press **E** to pick up or release an object, interact with an activated quiz or open a nearby cheatsheet. Space is the configured jump key, Left Shift is sprint and Escape opens the pause menu.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Editor version mismatch | Use the recorded version to avoid unnecessary asset and package migrations. |
| Missing package or scripts | Allow the Package Manager to restore dependencies and inspect the Console. |
| Blank scene or missing UI | Open the configured scene, enter Play mode and check component references in the Inspector. |

Continue with the [architecture guide](architecture.md).