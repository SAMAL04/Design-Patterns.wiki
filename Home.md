STRUCTURAL DESIGN PATTERN:
Facade Pattern:

As name suggests, it just front face of the building. It provides the simple interface to the user and hides all complexity behind the interface.

Example: 
1.Hotel Interface. It has getMenus().This getMenus() will call multiple restaurants menus. A single interface provides a simple menu with multiple subsystem. 

Observer Pattern:

This pattern allows tofind out the new changes and update accordingly to the request.

Example:
1. App notifications
2.Subscribe buttons just get us new information 

Singleton Pattern:
When the DB connection is required for the application, there is a single class will have the connection establishment. And the object of the class will be used everywhere.