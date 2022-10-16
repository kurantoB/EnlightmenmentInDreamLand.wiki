Here's a walkthrough of Enlightenment in Dream Land stage building~

There's no coding involved here, but it's best if you are familiar with Godot's [editor](https://docs.godotengine.org/en/stable/getting_started/introduction/first_look_at_the_editor.html), especially [TileMap](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html).

***

![](https://lh3.googleusercontent.com/q55BGbbHjEJ8eUO2qOHvLBd2-jtVfRzzX4Qj1Iw5YS-pBqhd0gJjSWZBjwRWVzwFXug=w1200-h630-p)

* In the scene hierarchy, the _Stage_ TileMap under _Scene_ is the platform elements.
* You can add other TileMaps to _Scene_ for backgrounds and foregrounds.
  * For consistency's sake, _StageProps_ is where the doors are kept, since they're not strictly a platform element. I put other items here that are in the same layer as the platform elements but don't physically interact with the player (instead appearing behind her).
* The tile set resources are in `res://Tile Sets`.

***

Tip: When editing a TileMap, Go to Project > Project Settings... and under the General tab, look for Rendering > Environment. Set the Default Clear Color to something lighter than black so the dark outlines in the tile sets are more visible.

![](https://lh3.googleusercontent.com/drive-viewer/AJc5JmQVsuJ7oASbLFnpmZP7h6nm-MdC7JgQsBpqfVolmR5UQ7nKq_hOzSMpVm1KvUoqXsUN6Jcs1ys)

***

You can drag Satori to your desired starting location. By default, she's placed near the scene's origin, which is where the lines intersect.