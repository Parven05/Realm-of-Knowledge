# Gameplay and quizzes

[Back to README](../README.md)

## Cube puzzles

[PickupScript](../Assets/_Scripts/Player/PickupScript.cs) casts a ray from the center of the player's camera when E is pressed. If a target rigidbody is selected, gravity is disabled and FixedUpdate moves it toward a hold point. Press E again to release the object and restore gravity.

[CubeActivation](../Assets/_Scripts/_Improved%20Scripts/CubeActivation.cs) can change a cube's tag and color when the player enters a trigger. [DoorActivation](../Assets/_Scripts/_Improved%20Scripts/DoorActivation.cs) checks for a matching cube tag, then changes its button state and activates the door animation.

## Quiz flow

1. A cube with the tag expected by [QuizActivation](../Assets/_Scripts/_Improved%20Scripts/QuizActivation.cs) collides with its switch.
2. The switch activates the screen and enables quiz interaction.
3. The player presses E within the quiz trigger. [QuizManager](../Assets/_Scripts/Quiz%20System/QuizManager.cs) pauses gameplay, unlocks the cursor and presents questions.
4. The question pool is shuffled and five questions are chosen. Answer buttons update based on each question's data.
5. Correct answers award configured score points. Results show the number of correct answers and the total score.
6. When the score reaches the room limit, [QuizCompletionHandler](../Assets/_Scripts/Quiz%20System/QuizCompletionHandler.cs) changes the completion indicator to green and raises a completion event.

The [ScoreManager](../Assets/_Scripts/ScoreManager.cs) caps the score at ten points. The quiz offers retry and exit actions. These actions reset the quiz state and update gameplay pause and UI state.

## Question data

Questions are serialized with the quiz component and contain the following fields.

| Field | Meaning |
| --- | --- |
| question | Prompt shown to the player |
| answers | List of available answers |
| correctAnswerIndex | Zero-based index of the correct answer |
| scorePoints | Points awarded for a correct answer |

To edit a question, select the relevant QuizManager component in the Inspector and modify the question array. Keep the number of answers aligned with the configured buttons and provide at least five questions in each pool.

## Cheatsheets

When you press E near [CheatsheetTrigger](../Assets/_Scripts/_Improved%20Scripts/CheatsheetTrigger.cs), it toggles a reference canvas. This pauses the scene while the cheatsheet is displayed.

See [limitations](limitations.md) for quiz and state-management concerns.