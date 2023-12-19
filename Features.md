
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

## Textures

This just displays a texture. The aspect ratio will be maintained and the texture will fill all the space.

```cpp

	ui.Begin(71);

		ui.Texture(1, texture);
		ui.Texture(2, terrariaTexture);

	ui.End();
```

Result: 

![image](https://github.com/meemknight/glui/assets/36445656/243322b4-c189-4c97-a197-afb0f77d13c4)

## Toggle

```cpp

	ui.Begin(72);

		static bool toggle1 = 0;
		static bool toggle2 = 0;

		ui.Toggle("test1 ", Colors_White, &toggle1);
		ui.Toggle("test2 ", Colors_White, &toggle2, texture, tick);

	ui.End();

```

![result](https://github.com/meemknight/glui/assets/36445656/f8245650-4045-4468-96d6-ec0c8ccbcd3d)


## Custom Widget

The custom is a blank widget that allows you do do anything you want. It will return you the transform, and if it is hovered or clicked and you can draw whatever you want there.

```cpp

ui.Begin(73);
		
		ui.Text("Custom widget", Colors_White);

		glm::vec4 customTransform = {};
		bool clicked = 0;
		bool hovered = 0;
		if (ui.CustomWidget(23, &customTransform, &hovered, &clicked))
		{
			if (clicked)
			{
				renderer.renderRectangle(customTransform, Colors_Blue);
			}
			else if (hovered)
			{
				renderer.renderRectangle(customTransform, Colors_Green);
			}
			else
			{
				renderer.renderRectangle(customTransform, Colors_Red);
			}
		}

	ui.End();

```

Result

![result](https://github.com/meemknight/glui/assets/36445656/d324e852-2807-43db-b602-cd1b90ae2e83)

## Input Text

The input text allows you to type stuff.

```cpp

	ui.Begin(74);
		
		ui.Text("Type your name", Colors_White);

		static char buff[20] = {};
		ui.InputText("Name1", buff, sizeof(buff));

		static char buff2[20] = {};
		ui.InputText("Name2", buff2, sizeof(buff2), Colors_Red, texture);

	ui.End();


```

Result

![result](https://github.com/meemknight/glui/assets/36445656/319731a4-2d23-47c0-8767-d0a9f26d9676)


## Sliders

```cpp

	ui.Begin(75);

		static float f = 0;
		ui.sliderFloat("Test 1", &f, 0, 1);

		static int i = 0;
		ui.sliderInt("Test 2", &i, 0, 10, texture, Colors_Red, texture, Colors_Green);

	ui.End();

```

Result

![ezgif com-optimize (8)](https://github.com/meemknight/glui/assets/36445656/cc764b39-7cda-430f-a656-17fce23340f9)


## Color picker

```cpp

	ui.Begin(76);

		static glm::vec3 color = {};
		ui.colorPicker("player color", &color[0]);

		static glm::vec3 color2 = {};
		ui.colorPicker("player color2", &color2[0], texture, texture);

	ui.End();

```

Result

![ezgif com-optimize (9)](https://github.com/meemknight/glui/assets/36445656/4db0511c-9cc1-4761-99b9-2f3b78f2c171)

## Colums

```cpp

	ui.Begin(77);
		
		static glm::vec4 color = {0,0,0,1};
		ui.colorPicker("player color", &color[0]);

		static glm::vec4 color2 = {0,0,0,1};
		ui.colorPicker("player color2", &color2[0], texture, texture);

		ui.newColum(1); //unique colum id

		static bool toggle1 = 0;
		static bool toggle2 = 0;

		ui.Toggle("##1", color, &toggle1, texture, tick);
		ui.Toggle("##2", color2, &toggle2, texture, tick);

		ui.newColum(2); //unique colum id

		static bool toggle3 = 0;
		static bool toggle4 = 0;
		ui.Toggle("##3", color, &toggle3, texture, tick);
		ui.Toggle("##4", color2, &toggle4, texture, tick);

	ui.End();


```

Result

![ezgif com-optimize (10)](https://github.com/meemknight/glui/assets/36445656/9d49fc4d-70b6-4032-a531-06eb81da633e)

