It is suggested to create a separate script to keep the logic for the game input. You can add this script as a property to the player of other objects you want to check input for.

## Legacy input manager

In the Update check the script object to see what type of input has occurred.

You can also check the Input directly in the update method of any game object.

    bool keypressed = Input.GetKey(KeyCode.W);
    
## Input System

Install the new Input System via the package manager. Add an Input Actions asset and configure Input Actions. The asset creates a class that can be queries for input. 

Create an empty Game Object and attached a script to it that will query the input system asset object for input. 