# GLUI Library Documentation

**Version:** 1.0.1  
**Author:** Luta Vlad   
**GitHub Repository:** [glui](https://github.com/meemknight/glui)


## Overview

GLUI is a C++ library providing functionality for adding menus with buttons and widgets using OpenGL. It aims to be very easy to use, and it creates a responsive layout so you can easily prototype a simple menu for your game or app.

## Why GLUI?

GLUI is a very lightweight header + source-only OpenGL 2D library and it is very very easy to integrate into your project. So if you have a 3D OpenGL project, but don't want to make the 2D menu stuff yourself, integrating glui is something very easy and it provides all the things that you need.

## Installing

GLUI is a header + source-only library! You only need to copy the header and the cpp file to use it. You also need the dependencies described below but don't worry you also have them in this repo so you can copy them from here! You can also use the CMake provided!


## Dependencies

- [GL2D](https://github.com/meemknight/gl2d) (my 2D library, don't worry also header only and no other dependencies inside other than this ones)
- [GLEW](https://github.com/nigels-com/glew) (or any loader of your choice)
- [GLM](https://github.com/g-truc/glm)
- [stb_image](https://github.com/nothings/stb/blob/master/stb_image.h)
- [stb_truetype](https://github.com/nothings/stb/blob/master/stb_truetype.h)


### Initialization

```cpp
#include "gl2d.h"
#include "glui.h"

int main() 
{
    //you also need to initialize the gl2d library
    gl2d::init();
    
    gl2d::Renderer2D renderer;
    glui::RendererUi UI;
    //...
   
    (gl2d::clearnup(); // Clean up before exiting if needed (the os will also do that for you))
    return 0;
}
```




## Error Handling


GLUI provides a default error function that writes to the console. You can set a custom error function using:

```cpp

void yourCustomErrorFunc(const char* msg)
{
	std::cerr << "gl2d error: " << msg << "\n";
}
//...
glui::setErrorFuncCallback(yourCustomErrorFunc);
```

GL2D also has error reporting so I will also show you how to set that up

```cpp

void yourCustomErrorFunc(const char* msg, void *userDefinedData)
{
	std::cerr << "gl2d error: " << msg << "\n";
}
//...
gl2d::setErrorFuncCallback(yourCustomErrorFunc);
gl2d::setUserDefinedData(youData); //optional
```

## Ids * Very Important *

Every widget uses a unique ID, its name, as ImGUI does. So if 2 widgets have the same name for example:

```cpp
ui.Text("test", Colors_Blue);
ui.Text("test", Colors_Blue);
```

You can fix it like this:

```cpp
ui.Text("test##1", Colors_Blue);
ui.Text("test##2", Colors_Blue);
```
Where everything after ## will not be shown in the text widget.

Or like this:


```cpp
ui.Text("test", Colors_Blue);
ui.PushId(1);
	ui.Text("test", Colors_Blue);
ui.PopId();
```

## Transforms

One detail, whenever I use a vec4 to refer to a transform, the first 2 coordinates are the x and y position on the screen (top left is (0, 0)) and the last 2 components are the width and the height of that element

## Names

Like in ImGui, the names of each widget has to be UNIQUE (per begin end group) If you have 2 widgets with the same name you can just append ## at the end and an unique id. That won't be shown. Don't worry, if you happen to have 2 widgets with the same name I error report that (:

```cpp

ui.Begin(69);

	ui.Button("hello", Colors_White);
	ui.Button("hello##2", Colors_White, texture);

ui.End();

```

You can also use ui.PushId(), ui.PopId();

## Example

GLUI is made to be very descriptive. You start with ui.Begin(UniqueId); write your UI and then ui.End();.
Every frame you call ui.renderFrame(...) at the end. You can have only one ui.Begin(...) each frame, but you can switch between them seamlessly.
The things that you can write inside are wrote in the next page

```cpp

#include "gl2d/gl2d.h"
#include "glui/glui.h"

gl2d::Renderer2D renderer;
glui::RendererUi ui;
gl2d::Font font;
gl2d::Texture texture;

bool initGame()
{
	renderer.create();
	font.createFromFile(RESOURCES_PATH "font/ANDYB.TTF");
	texture.loadFromFile(RESOURCES_PATH "ui.png", true);
	return true;
}


bool gameLogic(float deltaTime)
{
#pragma region init stuff
	int w = 0; int h = 0;
	w= platform::getWindowSizeX();
	h = platform::getWindowSizeY();
	
	renderer.updateWindowMetrics(w, h);
	renderer.clearScreen(gl2d::Color4f(0.2,0.2,0.3, 1));
#pragma endregion


#pragma region UI

ui.Begin(100);
		ui.Texture(1, logoTexture);

		if (ui.Button("Play", Colors_Green, texture))
		{
			//play
		}

		ui.BeginMenu("settings", Colors_Transparent, texture);
			ui.BeginMenu("Sound settings", Colors_Transparent, texture);
				ui.sliderFloat("Master volume", &masterVolume, 0, 1, texture, Colors_White, texture);
				ui.sliderFloat("Music volume", &musicVolume, 0, 1, texture, Colors_White, texture);
				ui.sliderFloat("Sounds volume", &soundsVolume, 0, 1, texture, Colors_White, texture);
			ui.EndMenu();

			ui.BeginMenu("video settings", Colors_Transparent, texture);
				ui.Toggle("vSync", Colors_Gray, &vSync, texture, tick);
				ui.Toggle("shadows", Colors_Gray, &shadows, texture, tick);
			ui.EndMenu();
		ui.EndMenu();

		
		if (ui.Button("Exit...", Colors_Gray, texture))
		{
			//exit
		}
	
	ui.End();

#pragma endregion


#pragma region set finishing stuff

	//note that you have to pass the inputs of your window here. This is how I have them but
	//you have to pass them for how you set them up. (types input is just a string pointing to
	//letters that have been typed this frame in order. If you don't have that just pass ""
	//but of course typing stuff won't work (:
	ui.renderFrame(renderer, font, platform::getRelMousePosition(),
		platform::isLMousePressed(), platform::isLMouseHeld(), platform::isLMouseReleased(),
		platform::isKeyReleased(platform::Button::Escape), platform::getTypedInput(), deltaTime);

	renderer.flush();

	return true;
#pragma endregion

}

```

# Result:

![](https://github.com/meemknight/photos/blob/master/glui2.gif)

