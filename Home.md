Welcome to the GodotCreeper wiki!

Creating the landscape:

* Create a square of simplex noise
* Use marching squares to generate map
  * https://urbanspr1nter.github.io/marchingsquares/
  * https://en.wikipedia.org/wiki/Marching_squares
* Use tilemap to render the generated map

Creating and rendering the creeper:

Maybe use "Hightmap fluid simulation" (https://ubm-twvideo01.s3.amazonaws.com/o1/vault/gdc08/slides/S6509i1.pdf)

Fluid simulation step
* Loop over y
* Loop over x
* Loop over neighbors
* if NeighborN is empty of fluids and ground is heigher than current cell (ground + fluid) then
  * skip this neighbor
* Else
  * Increment valid neighbors
  * Add neighbor fluid to f
* Subtract current cel * valid neighbors from f
* Update velocity for current cell
* Save new value for fluid in current cell

* Loop over y
* Loop over x
* Update all cells
