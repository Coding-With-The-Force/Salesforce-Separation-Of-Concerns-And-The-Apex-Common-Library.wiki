# The Unit of Work Pattern

### What is the Unit of Work Pattern (UOW) 

A Unit of Work, "Maintains a list of objects affected by a business transaction and coordinates the writing out of changes and the resolution of concurrency problems".

The goal of the unit of work pattern is to simplify DML in your code and only commit changes to the database/objects when it's truly time to commit. Considering the many limits around DML in Salesforce, it's important to employ this pattern in your org in some way. It's also important to note that this, "maintains a list of objects affected by a business transaction", which indicates that the UOW pattern should be prevalent in your service layer (The service layer houses business logic). 

The UOW pattern also ensures we don't have data inconsistencies in our Salesforce instance. It does this by only committing work when all the DML operations complete successfully. It rolls back our transactions when any DML fails in our unit of work.


***
