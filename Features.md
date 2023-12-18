# How to use


GLUI is made to be very descriptive. You start with ui.Begin(UniqueId); write your UI and then ui.End();.
Every frame you call ui.renderFrame(...) at the end. You can have only one ui.Begin(...) each frame, but you can switch between them seamlessly.

Each element is made to be responsive and fit on the screen with the other elements. So if you make 3 text boxes they will just all size so they can all fit together in the given space.

```cpp

ui.Begin(69);

	ui.Text("hello", Colors_Green);
	ui.Text("world", Colors_White);
	ui.Text("XD", Colors_White);

ui.End();

```

### Result:

![glui2](https://github.com/meemknight/glui/assets/36445656/fe4423b9-e0c5-4300-99f9-67f537772c25)

There are many widgets and you can even have submenus so let's look at all of them!


## Buttons





