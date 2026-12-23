# Limitations

[Back to README](../README.md)

## Code structure and practices

- The project contains both older and revised puzzle scripts. Some components repeat door animations, material changes and audio behavior, which makes maintaining puzzle logic across scenes more difficult.
- The quiz, pause menu and cheatsheet systems change Time.timeScale, cursor state and player controls independently. Multiple active UI interactions can conflict when each restores shared state.
- [QuizManager](../Assets/_Scripts/Quiz%20System/QuizManager.cs) combines question selection, scoring, player state, audio and both quiz canvases in one component. Separating quiz rules from UI and scene interaction would make the system easier to test.
- Many components rely on fixed scene references, singleton managers and static events. Correct operation depends on scene setup and initialization order.

## Quiz and puzzle correctness

- Question selection always requests five entries and assumes the configured answer count matches the UI buttons. Incorrectly configured question data can cause index errors.
- The quiz completion indicator uses a ten-point score threshold, while [QuizDoorOpener](../Assets/_Scripts/Quiz%20System/QuizDoorOpener.cs) checks whether the quiz has finished. If that component is used, door unlocking can follow different criteria from successful completion.
- [PickupScript](../Assets/_Scripts/Player/PickupScript.cs) assumes a selected collider has a rigidbody. Objects incorrectly placed on the pickup layer can produce a null reference.

See [gameplay and quizzes](gameplay-and-quizzes.md) for the relevant scripts and data.