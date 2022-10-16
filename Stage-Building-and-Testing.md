Here's a walkthrough of Enlightenment in Dream Land stage building~

There's no coding involved here, but it's best if you are familiar with Godot's [editor](https://docs.godotengine.org/en/stable/getting_started/introduction/first_look_at_the_editor.html), especially [TileMap](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html).

***

## Getting Started

![](https://lh3.googleusercontent.com/q55BGbbHjEJ8eUO2qOHvLBd2-jtVfRzzX4Qj1Iw5YS-pBqhd0gJjSWZBjwRWVzwFXug=w1200-h630-p)

* In the scene hierarchy, the _Stage_ TileMap under _Scene_ is the platform elements.
* You can add other TileMaps to _Scene_ for backgrounds and foregrounds.
  * For consistency's sake, _StageProps_ is where the doors are kept, since they're not strictly a platform element. I put other items here that are in the same layer as the platform elements but don't physically interact with the player (instead appearing behind her).
* The tile set resources are in `res://Tile Sets`.
* You can drag Satori to your desired starting location. By default, she's placed near the scene's origin, which is where the lines intersect.

***

Tip: When editing a TileMap, Go to Project > Project Settings... and under the General tab, look for Rendering > Environment. Set the Default Clear Color to something lighter than black so the dark outlines in the tile sets are more visible.

![](https://lh3.googleusercontent.com/drive-viewer/AJc5JmQVsuJ7oASbLFnpmZP7h6nm-MdC7JgQsBpqfVolmR5UQ7nKq_hOzSMpVm1KvUoqXsUN6Jcs1ys)

***

## Scene Properties: TileMaps

The _Scene_ needs to read in all its TileMaps. It keeps track of them through Tilemaps To Scale, Tilemaps To Parallax Scroll, and Parallax Scroll Factors.

![](https://lh3.googleusercontent.com/drive-viewer/AJc5JmTsODPaTUUiN8C_kvQDzGh91FFlRBBqAT8yGJqttARPLS_JrrU9IXgIsBDyJuNOR9pqCb5MGJE)

 - Tilemaps To Scale: Set this to the names of the TileMaps (besides _Stage_) that you want scaled to the same proportions as everything else (usually it's all of them).
 - Tilemaps To Parallax Scroll: Set this to the names of the TileMaps that should have parallax scrolling.
 - Parallax Scroll Factors: Set the decimal value of parallax scrolls, each corresponding to the respective TileMap in the above property. The closer it is to 1, the closer its movement will be with the platform elements. The closer it is to 0, the slower it moves.

***

## Scene Properties: General

Further down the list, you'll see all sorts of game properties. You can edit them as the game is running to see its effects change in real time. They're also specific to the current scene only, so you won't have to worry about accidentally changing the game parameters in everyone else's scenes.

![](https://lh3.googleusercontent.com/drive-viewer/AJc5JmTwl_rHehy13Sly34rqCpzqfvgeOkhYpSWEJSsYP3bGmUywgoBsxZpoVwEFo15Q7ctisQNaeik)

Here's the rundown:

* Player Move Speed: tiles per second
* Dash Speed: same as above
* Player Jump Speed: same as above
* Player Jump Duration: how long you can sustain a jump by holding the key
* Player Float Speed: initial speed of your float action
* Player Float Cooldown: minimum interval in seconds between float actions
* Player Dash Window: double tap window duration in seconds
* Player Slide Duration: seconds
* Player Recoil Duration: seconds
* Player Invincible Duration: in seconds (this refers to the invincibility you gain upon taking damage)
* Move Acceleration: tiles per second per second (noticeable when starting to move / stopping / changing directions)
* Gravity: tiles per second per second
* Gravity Lite: weaker gravity when flying
* Max Fall Speed: tiles per second (terminal velocity)
* Max Fall Speed Lite: slower terminal velocity when flying

One more knob you can control is the Camera smoothing. You can change the speed here, in the inspector for _Player_'s _Camera2D_:
![](https://lh3.googleusercontent.com/drive-viewer/AJc5JmQW3WYv3XAqRDbQFBjjT_ZeXhrUWiK35coboF-k6evxRJoKduq_P03e1XOxPyGs0Zkf94nMuC0)

***

For creating and importing a custom tile set into your scene, see the [KRINGE Wiki](https://github.com/kurantoB/KinematicallyReinterpretedImplementationNeedingGodotEngine/wiki#making-a-custom-level).