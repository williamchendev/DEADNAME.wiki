### Summary
DEADNAME utilizes an in-game lighting engine based on normal maps, light vectors, light fade, and color blending to handle its aesthetic.

### How it works
There are several game objects integral to the lighting engine workflow we have implemented in Gamemaker Studio 2

oLighting - Lighting Manager that uses surfaces and shaders to calculate forward rendered lighting and draws the final surface to the screen.  In order to be drawn with proper lighting calculation an object must be an oBasic or inheritor of oBasic as its parent.

oBasic - The Object that gets its draw event called during the Lighting Manager's light calculation and draw event.  This object has two Boolean variables to check what draw event is appropriate to call.  If 'lit_draw_event' is called this is the default draw event and should the object's unlit/unshaded image with no shadows.  If 'normal_draw_event' is called this is the normal draw event and should draw the object's corresponding normal map or normals overlay.  If neither are called it is "best practice" to assume a oLighting Lighting Manager does not exist in the room and draw the default draw event.  Any object GUI that you don't want to be drawn in the lighting event should be saved for the draw end event.

oPointLight - An object that holds data about where and how to generate light within the room/game space.  

For more info on what each shader does and the process the oLighting object does [read more at the article I posted here.](https://gamecenter.nyu.edu/projects/forward-rendered-lighting-in-game-maker/)

### Cheat Sheet for creating normals
So each color value in a normal map is a vector.  Since I'm using RGB, Red corresponds to the X axis, Green corresponds to the Y axis, you can effectively ignore the Blue (I guess Z axis?) because it is not used.  

The default color to use if you do not want to add any angled dimensions to an object's shadow should be RGB(127, 127, 255) or (0.5f, 0.5f, 1.0f).
With this we can create shadows, crevices, and edges for light to project off of to create interesting features.

![](https://upload.wikimedia.org/wikipedia/commons/3/3b/Normal_map_example_-_Map.png)