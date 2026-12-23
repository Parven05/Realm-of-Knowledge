# Architecture

[Back to README](../README.md)

Realm of Knowledge combines a first-person controller, Unity physics interactions, scene triggers and a question-based quiz system.

## Scenes

| Scene | Responsibility |
| --- | --- |
| [Main Menu](../Assets/Scenes/Main%20Menu.unity) | Menu, credits and selection of Classic or Fun mode |
| [Game](../Assets/Scenes/Game.unity) | Classic exploration and quiz-based puzzle progression |
| [Fun](../Assets/Scenes/Fun.unity) | Alternate play mode |

The [MainMenu](../Assets/_Scripts/MainMenu.cs) component fades music and loads the selected scene asynchronously. The build configuration includes all three scenes.

## Gameplay components

| Component | Responsibility |
| --- | --- |
| [PickupScript](../Assets/_Scripts/Player/PickupScript.cs) | Raycast selection and movement of held rigidbodies |
| [CubeActivation](../Assets/_Scripts/_Improved%20Scripts/CubeActivation.cs) | Change a cube's tag and appearance through a trigger |
| [DoorActivation](../Assets/_Scripts/_Improved%20Scripts/DoorActivation.cs) | Activate a door through collision with a tagged cube |
| [QuizActivation](../Assets/_Scripts/_Improved%20Scripts/QuizActivation.cs) | Enable quiz interaction using a matching cube |
| [QuizManager](../Assets/_Scripts/Quiz%20System/QuizManager.cs) | Question selection, answer processing and result UI |
| [ScoreManager](../Assets/_Scripts/ScoreManager.cs) | Score state, limit and display |
| [GameManager](../Assets/_Scripts/_Improved%20Scripts/GameManager.cs) | Cursor, player and camera state |
| [AudioManager](../Assets/_Scripts/_Improved%20Scripts/AudioManager.cs) | Respond to game audio events |

## Runtime flow

Scene objects communicate through collision and trigger callbacks, Inspector references and shared event actions. The player interacts with cubes to activate switches or quiz terminals. The quiz system pauses gameplay while showing questions and manages completion through the score and completion handler.

The repository includes older scripts as well as a later set under [Improved Scripts](../Assets/_Scripts/_Improved%20Scripts/). Before changing the code for a particular door or puzzle, inspect the active component on its scene object.

Continue with [gameplay and quizzes](gameplay-and-quizzes.md).