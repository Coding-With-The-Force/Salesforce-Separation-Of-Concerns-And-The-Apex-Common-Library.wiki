# The Unit of Work Pattern

### What is the Unit of Work Pattern (UOW) 

A Unit of Work, "Maintains a list of objects affected by a business transaction and coordinates the writing out of changes and the resolution of concurrency problems".

The goal of the unit of work pattern is to simplify DML in your code and only commit changes to the database/objects when it's truly time to commit. Considering the many limits around DML in Salesforce, it's important to employ this pattern in your org in some way. It's also important to note that this, "maintains a list of objects affected by a business transaction", which indicates that the UOW pattern should be prevalent in your service layer (The service layer houses business logic). 

The UOW pattern also ensures we don't have data inconsistencies in our Salesforce instance. It does this by only committing work when all the DML operations complete successfully. It rolls back our transactions when any DML fails in our unit of work.


***
# Apex Commons Unit of Work method Cheat Sheet

1) **registerNew() -** Registers a single record or list of records as new records that need to be created
2) **registerRelationship(SObject, SObjectField, SObject) -** Registers a relationship between one record and another
3) **registerDirty() -** Registers a single record or list of records to update
4) **registerDeleted() -** Registers a single record or list of records to be deleted
5) **registerEmail(EmailMessage) -** Registers an email message to be sent
6) **registerWork(IDoWork) -** Registers a callback method to be called after your work has been committed to the database.
7) **commitWork() -** Commits your unit of work (records registered) to the database. This should always be called last.   

There are many other useful methods in the [fflib_SObjectUnitOfWork](https://github.com/apex-enterprise-patterns/fflib-apex-common/blob/master/sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls) class, but the above methods are the major ones you'll leverage most frequently.

***
# How to Register a Callback method for an Apex Commons UOW

The following code example shows you how to setup a callback method for your units of work, should you need them.

```
public inherited sharing class HelpDeskAppPostCommitLogic implements fflib_SObjectUnitOfWork.IDoWork{
    List<Task> taskList;
    
    public HelpDeskAppPostCommitLogic(List<Task> taskList){
        this.taskList = taskList; 
    }
    
    public void doWork(){
        //write callback code here
    }
}
```

The code below shows you how to actually make sure your unit of work calls your callback method.

```
fflib_ISObjectUnitOfWork uow = Helpdesk_Application.helpDeskUOW.newInstance();
//code to create some tasks
uow.registerNew(newTasks);
uow.registerWork(new HelpDeskAppPostCommitLogic(newTasks));
uow.commitWork();    
```
***

# Apex Commons Unit of Work Limitations

1) Records within the same object that have lookups to each other are currently not supported. For example, if the Account object has a Lookup to itself, that relationship cannot be registered.

2) You cannot do an all or none false database transaction.
```
Database.insert(acctList, false);
```  
3) To send emails with the Apex Commons UOW you must utilize the special registerEmail method.