bitsy [3d hack](https://github.com/aloelazoe/bitsy-hacks/blob/master/dist/3d.js) allows you to use ⊿ wedges⊿ to add variety to your scene
1. add '#mesh(wedge)' to the drawing's name to specify that it should use wedge model when displayed in 3d
2. add '#r(_x_,_y_,_z_)' tag to rotate the wedge - the default wedge mesh is positioned on the floor and faces left with its slanted side

there could be be 12 and more variations of how wedges could be rotated, and it can be hard to work with them, because all would still appear as square tiles in the bitsy editor.
to make working with wedges easier, you can use [replace drawing hack](https://github.com/aloelazoe/bitsy-hacks/blob/master/dist/replace-drawing.js).
this way you cand give them descriptive drawings that would indicate how they are going to be rotated in 3d, and then specify what drawings you want to use to actually render them in-game.

here is a game data chunk with [12 descriptive wedge drawings](https://gist.github.com/aloelazoe/9d02711a649d241d1e78f8d5e4beb9d7) to use with [3d hack](https://github.com/aloelazoe/bitsy-hacks/blob/master/dist/3d.js) and [replace drawing hack](https://github.com/aloelazoe/bitsy-hacks/blob/master/dist/replace-drawing.js)
just paste it into you game data to use in your bitsy game (add, don't replace existing data). paste everything to have all 12 variations,
or just take a look and pick particular wedges you would like to use.
these wedges are all going to use 'TIL a' (as it is called in bitsy data) as their texture in 3d,
you can use text editor to search-replace '#draw(TIL,a)' to set another drawing you would like to use as a texture on wedges.
if you have a big project with lots of drawings, make sure that wedges ids
don't overlap with the ids of the drawings you already have.
wedge names all start with floor/wall/ceiling to indicate what type of wedge they are.
direction each wedge is facing with its slanted side is described as north/east/south/west for the floor and ceiling wedges and north-east/south-east/south-west/north-west for wall-wedges.
