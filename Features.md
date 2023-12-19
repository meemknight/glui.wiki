
## Names

Like in ImGui, the names of each widget have to be UNIQUE (per begin end group) If you have 2 widgets with the same name you can just append ## at the end and a unique id. That won't be shown. Don't worry, if you happen to have 2 widgets with the same name I error report that (:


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

Result:

![glui2](https://github.com/meemknight/glui/assets/36445656/fe4423b9-e0c5-4300-99f9-67f537772c25)

There are many widgets and you can even have submenus so let's look at all of them!


## Buttons

```cpp

	ui.Begin(70);

		//if you don't provide a texture a good-enough-looking default button will be displayed (:
		
		if(ui.Button("hello", Colors_Red)){ /*...*/ }
		
		if(ui.Button("hello##2", Colors_White, texture)){ /*...*/ }
		
		//unique id, 
		//just the texture
		if (ui.ButtonWithTexture(1, texture, Colors_Green)) { /*...*/ }

	ui.End();
```

Result:

![image](https://github.com/meemknight/glui/assets/36445656/bba37767-3970-48d7-99e1-936d9f341ba4)




