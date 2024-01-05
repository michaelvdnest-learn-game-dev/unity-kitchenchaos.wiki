
# Base Counter
Counters have a Base Prefab that contains the following only:

- A Box Collider
- A Counter Top Point.

Each counter will have a different script.

# Clear Counter

- **Counter Top Point** (inherited) - where the kitchen object will be placed

- **Counter Visual** - The visual of the counter
   
- **Selected** - A copy of the Counter Visual
  
  **Selected Counter Visual Script**  - Reacts to the player raised selected counter event to show or hide the select visuals
  
  References the counter and the visual game objects to show or hide the visuals.
  
- **Clear Counter Script**

  References the counter top point to that kitchen object knows where to be places. 

  References the kitchen object scriptable object to know which item to show on the counter

# Container Counter

- **Counter Top Point** (inherited) - where the kitchen object will be placed

- **Counter Visual** - The visual of the counter
  
  **Animator** When interacting with it. 

- **Selected** - A copy of the Counter Visual
  
  **Selected Counter Visual Script**  - Reacts to the player raised selected counter event to show or hide the select visuals
  
  References the counter and the visual game objects to show or hide the visuals.
  
- **Container Counter Script**
  
  - Kitchen Object Scriptable Object - object to show when the counter is interacted with.

  - Interact method - show the attached Kitchen Object Scriptable Object 