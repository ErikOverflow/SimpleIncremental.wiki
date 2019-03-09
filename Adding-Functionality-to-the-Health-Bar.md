### [Committed code for this milestone](https://github.com/ErikOverflow/SimpleIncremental/commit/54b30240139d1f63819b44a789721d53c0bc433e)
The creation of the healthbar was done in the prior commit. It is made of 2 left-center anchored sprites and attaching them to the character.

A basic square sprite was created using Unity's built-in create sprite menu:

![Basic Square asset](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/MIlestone%202/SquareSprite.PNG)

The sprite's anchor has been moved to the center left of the sprite (x position: 0, y position: 0.5). This means the sprite will now render with that point as its origin point. If I increase the width of the sprite it will now only expand in the positive-x direction only.
![Anchored Sprite](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/MIlestone%202/LeftAnchoredSprite.PNG)