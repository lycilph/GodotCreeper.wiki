This is the overall plan/goals for the game:

Misc:
* Use feature tags for development (jump straight to a dev level etc.)

**Infrastructure**:
* Create a new GodotCreeperTest project
* Clean up current GodotCreeper project
* Both should be in the same repository...

**Update 2D fluid test**:
* Use PackedVector2Array ???
* Use custom drawing to update simulation (see [link](https://docs.godotengine.org/en/stable/tutorials/2d/custom_drawing_in_2d.html))
  * Use batching when drawing (see [link](https://docs.godotengine.org/en/3.5/tutorials/performance/batching.html))
* Add flow direction arrows (use bitmaps for selecting the image, like the marching squares)
  * Up=1, right=2, down=4, left=8
* Add settled indicator
* Add option to enable/disable debug info (flow direction arrows and settled indicator)

**Load and render map**:
* Load a dev level from json
* Create map from level (using tilemap)
  * Split map into layers (Each layer is 1 unit heigh)
  * Use marching squares to make each layer (see [here](../Landscape))

**Create new maps**:
* Use noise generator to create a noise map
  * Add buttons to recreate map
  * Add options to change settings for noise generator
  * Add button to save map
* When saving map
  * Scale map to range [0,10]
  * Save to json