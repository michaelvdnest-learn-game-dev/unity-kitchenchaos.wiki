These are notes on the player game object.

It is good practice to separate the game object from its visual. In order to do this, create an Empty Game Object and use it as a parent for the visual.

Attach the logic component, i.e. script to the empty game object. The script will control the player game object.

The player script has properties of the following:

- a Game Input object as a property so that you can get movement vectors and other input.
- a Counter layer mask so that you can interact with counters in this mask
- a Kitchen Object hold point so that the player can carry kitchen objects



