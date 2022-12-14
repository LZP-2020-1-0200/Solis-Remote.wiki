# Description
Handles user input for connecting/disconnecting from SOLIS
Contains a GUI class

# Events

- `onconnect` - called when the user connects successfully

# Public functions

- `getStatus()` - returns: `None`  
Acquires the state of the connection to SOLIS with [`mover.py`](./mover.py) and informs the user if there are problems.  
Used to check the status before user issued commands.