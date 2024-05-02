This page contains common problems and solutions when working with BeepoBits.

## Unable to load addon
When activating the plugins you might get a message like this:

![image](https://github.com/FixItFreb/BeepoBits/assets/155377893/5851fa04-fe0a-4392-bdf6-dc3508d0dbc5)

This can be resolved by simply building the project once. You can do so by pressing the hammer icon in the launch tray.

![image](https://github.com/FixItFreb/BeepoBits/assets/155377893/690ddacb-b506-48e2-9611-10c95ce346d6)


## There is no hammer icon!
On fresh projects, Godot sometimes doesn't recognize that you want to work with C#. First, make sure that you're running the .NET version of Godot. Afterwards, try creating an empty C# script in your project.

![image](https://github.com/FixItFreb/BeepoBits/assets/155377893/c5636454-0122-40b3-b404-22408a9d44e8)
![image](https://github.com/FixItFreb/BeepoBits/assets/155377893/0e69d94c-0723-4d20-b1c2-d540b0e2d6d4)

This should prompt Godot to recognize your project as using C# and allow you to build it manually.