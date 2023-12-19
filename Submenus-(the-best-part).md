# Making a submenu is super easy!

To use begin and end menu. The function will create a button for you! You can even nest submenus!

You can easily reuse layouts by adding the method calls in a function and recalling it (maybe also use push pop id)

```cpp

ui.Begin(78);
		
		ui.BeginMenu("settings", Colors_Transparent, texture);
			ui.BeginMenu("volume settings", Colors_Transparent, texture);
				static bool sound = true;
				static bool music = true;
				ui.Toggle("sound", Colors_Gray, &sound, texture, tick);
				ui.Toggle("music", Colors_Gray, &music, texture, tick);
			ui.EndMenu();

			ui.BeginMenu("video settings", Colors_Transparent, texture);
				static bool vSync = true;
				static bool shadows = true;
				ui.Toggle("vSync", Colors_Gray, &vSync, texture, tick);
				ui.Toggle("shadows", Colors_Gray, &shadows, texture, tick);
			ui.EndMenu();
		ui.EndMenu();

		ui.BeginMenu("create new world", Colors_Green, texture);
			ui.Text("Enter world name", Colors_Gray);
			static char text[15];
			ui.InputText("input", text, sizeof(text));
			ui.Button("create", Colors_Transparent, texture);
		ui.EndMenu();
		ui.Button("Exit", Colors_Transparent, {});

	ui.End();


```

Result

![result](https://github.com/meemknight/glui/assets/36445656/0c7038f3-4e2c-4d38-b3ee-f01f32d7793c)
