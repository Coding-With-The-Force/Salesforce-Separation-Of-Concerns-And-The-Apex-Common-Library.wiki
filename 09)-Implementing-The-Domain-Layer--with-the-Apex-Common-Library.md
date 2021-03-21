# Implementing The Domain Layer with the Apex Common Library

### The template for every Domain Class you create

```
//All domain classes should utilize inherited sharing so that the caller determines whether it should operate in system context or not. The should
//also extend the fflib_SObjectDomain class
public inherited sharing class Cases extends fflib_SObjectDomain{
    
    //The constructor should always accept a list of the SObject type we're creating the domain class for
    //It should then pass this list to the fflib_SObjectDomain class's constructor which is what super(cases) does.
    //This sets the records value in the fflib_SObjectDomain class which is very important 
    public Cases(List<Case> cases){
        super(cases);
    }

    //The name of this inner class must always be Constructor to work appropriately. This acts as a way to use the concept of reflection when initializing
    //this class, despite the fact apex still does not support it. 
    public class Constructor implements fflib_SObjectDomain.IConstructable {
        public fflib_SObjectDomain construct(List<SObject> sObjectList) {
            return new Cases(sObjectList);
        }
    }
}
```

***

# The fflib_SObject Domain Class methods Cheat Sheet

1)  **onApplyDefaults() -** This method is called in the handleBeforeInsert method and exists so that you can apply default logic that is applicable to all new records that are created in the system.  
2)  **onValidate() -** This method is called in the handleAfterInsert method and exists so that you can apply validation logic to your inserted records before commiting them to the database.  
3)  **onValidate(Map<Id, SObject> existingRecords) -** This method is called in the handleAfterUpdate method and exists so that you can apply validation logic to your updated records before commiting them to the database.  
4)  **onBeforeInsert() -** This method is called in the handleBeforeInsert method and exists so that you can override it to place logic that should occur during a before insert action in a trigger.  
5)  **onBeforeUpdate(Map<Id, SObject>) -** This method is called in the handleBeforeUpdate method and exists so that you can override it to place logic that should occur during a before update action in a trigger.  
6)  **onBeforeDelete() -** This method is called in the handleBeforeDelete method and exists so that you can override it to place logic that should occur during a before delete action in a trigger.  
7)  ****

