These are notes on the player game object.

It is good practice to separate the game object from its visual. In order to do this, create an Empty Game Object and use it as a parent for the visual.

Attach the logic component, i.e. script to the empty game object. The script will control the player game object.

## Legacy input manager

In the Update method add the logic to move the player based on which key is pressed.

    bool keypressed = Input.GetKey(KeyCode.W);
    

