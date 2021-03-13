# The Service Layer

**_What is the Service Layer?_**

The Service Layer, "Defines an application's boundaries with a layer of services that establishes a set of available operations and coordinates the application's response in each operation". - Martin Fowler

This essentially just means that the service layer should house your business logic. It should be a centralized place that holds code that represents business logic for each object (database table) or the service layer logic for a custom built app in your org (more common when building managed packages).

**_Service Layer Naming Conventions_**

Good Service Class Name Examples (Note that I prefer underscores in class names, this is just personal preference):

`Account_Service`

`DocumentGenerationApp_Service`



***

_**Implementing the Service Layer Using Apex Commons**_

