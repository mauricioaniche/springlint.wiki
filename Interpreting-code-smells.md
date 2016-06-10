# Code Smells

Springlint also detects different code smells in Spring MVC systems.  
Currently, we support 6 smells:

- **Promiscuous Controller**: When a Controller offers too many actions.

- **Smart Controller**: When a Controller offers too much flow control.

- **Meddling Service**: A Service that directly queries the database.

- **Smart repositories**: Complex logic in the Repositories.

- **Laborious Repository Method**: A method in a Repository that performs multiple actions 
with the database.

- **Fat Repository**: A Repository that manages too many entities.

Our studies show that classes affected by these smells are more prone to change and to defects. So, you need to avoid them.