# The Service Layer

### What is the Service Layer?

The Service Layer, "Defines an application's boundaries with a layer of services that establishes a set of available operations and coordinates the application's response in each operation". - Martin Fowler

This essentially just means that the service layer should house your business logic. It should be a centralized place that holds code that represents business logic for each object (database table) or the service layer logic for a custom built app in your org (more common when building managed packages).

_Difference between the Service Layer and Domain Layer -_ People seem to often confuse this layer with the Domain layer. The Domain layer is only for object specific default operations (triggers, validations, updates that should always execute on a database transaction, etc). The Service layer is for business logic for major modules/applications in your org. Sometimes that module is represented by an object, sometimes it is represented by a grouping of objects. Domain layer logic is specific to each individual object whereas services often are not.

***


### Service Layer Naming Conventions

**_Class Names -_**  Your service classes should be named after the area of the application your services represent. Typically services classes are created for important objects or applications within your org.

_Service Class Name Examples (Note that I prefer underscores in class names, this is just personal preference):_

```
Account_Service 
DocumentGenerationApp_Service
```
_**Method Names -**_ The public method names should be the names of the business operations they represent. The method names should reflect what the end users of your system would refer to the business operation as. Service layer methods should also ideally always be static.

**_Method Parameter Types and Naming -_** The method parameters in public methods for the service layer should typically only accept collections (Map, Set, List) as the majority of service layer methods should be bulkified (there are some scenarios however that warrant non-collection types). The parameters should be named something that reflects the data they represent.

_Service Class Method Names and Parameter Examples:_

```
public static void calculateOpportunityProfits(List<Account> accountsToCalculate)
public static void generateWordDocument(Map<String, SObject> sObjectByName)
```

***

### Service Layer Security

**_Service Layer Security Enforcement -_** Service layers hold business logic so by default they should at minimum use `inherited sharing` when declaring the classes, however I would suggest always using `with sharing` and allowing developers to elevate the code to run `without sharing` when necessary by using a private inner class. 

_Example Security for a Service Layer Class:_

```
public with sharing class Account_Service{
    public static void calculateOpportunityProfits(List<Account> accountsToCalculate){
        //code here
        new Account_Service_WithoutSharing().calculateOpportunityProfits_WithoutSharing(accountsToCalculate);
    }

    private without sharing class Account_Service_WithoutSharing{
        public void calculateOpportunityProfits_WithoutSharing(List<Account> accountsToCalculate){
            //code here
        }
    }
}
```



***

_**Implementing the Service Layer Using Apex Commons**_

