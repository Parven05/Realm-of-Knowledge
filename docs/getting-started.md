# Getting started

[Back to README](../README.md)

## Requirements

- Unity Hub and Unity Editor 2022.3.8f1, matching [ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).
- Git and network access for restoring Unity packages.
- Use the right Unity build support module when you export a standalone or web build.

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

To export a build, open **File > Build Settings** and select Windows, macOS, or Linux. Then, check the scene list. Keep **Main Menu**, **Game**, and **Fun** enabled in that order. Next, select **Build** and choose an output directory.

## First run

In the main menu, choose Classic or Fun. Use the WASD keys and the mouse to move around. Press **E** to pick up or release an object, interact with an activated quiz, or open a nearby cheatsheet. Use Space to jump, Left Shift to sprint, and Escape to open the pause menu.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Editor version mismatch | Use the recorded version to avoid unnecessary asset and package migrations. |
| Missing package or scripts | Allow the Package Manager to restore dependencies and inspect the Console. |
| Blank scene or missing UI | Open the configured scene, enter Play mode and check component references in the Inspector. |

Continue with the [architecture guide](architecture.md).