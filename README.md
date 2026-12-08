# Chicks

A tiny idle clicker game for Android, made in Unity. Tap the screen to earn points, buy more chicks, and watch them earn points for you while they wander around the grass.

<p align="center">
  <img src="Assets/Kampan/Screenshot_2017-04-16-21-50-52-493.jpeg" width="24%" alt="A few chicks on the grass" />
  <img src="Assets/Kampan/Screenshot_2017-04-16-21-50-59-050.jpeg" width="24%" alt="Tapping for +1 points" />
  <img src="Assets/Kampan/Screenshot_2017-04-16-21-03-03-705.jpeg" width="24%" alt="A crowd of chicks" />
</p>

## How it plays

- **Tap anywhere** for +1 point.
- **Tap the egg** to hatch a new chick. The first chick costs 10 points, and every chick after that costs 1.5× more than the last.
- **Every chick earns 3 points per second**, so the score grows faster the more chicks you have.
- Chicks wander on their own: they walk, change direction at random, and turn back when they bump into each other or the edge.

## Project

| | |
| --- | --- |
| Engine | Unity 5.6.0f3 |
| Platform | Android (package `sk.ag.chicks`) |
| Language | C# |

| Script | What it does |
| --- | --- |
| `ChicksCounter.cs` | Score: +1 per tap, plus 3 per chick every second |
| `ChicksSpawner.cs` | The egg button: price, 1.5× growth, spawning a chick at a random spot |
| `ChickMove.cs` | Wandering movement and turning around on collision |
| `DestroyPlusOne.cs` | Removes the floating "+1" after a second |
| `QuitScript.cs` | Back button quits |

Graphics were drawn in Inkscape (`Assets/InkscapeChicks/`). The single scene is `Assets/Scenes/MainScene.unity`.

## Opening the project

1. Install **Unity 5.6** (5.6.0f3) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive).
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scenes/MainScene.unity` and press Play. Clicks work like taps in the editor.

To build for Android, use **File → Build Settings → Android** and sign with your own keystore.

The score is not saved between sessions.
