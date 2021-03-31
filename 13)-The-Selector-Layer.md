# The Selector Layer

### What is the Selector Layer

The Selector Layer is Salesforce is based off [Martin Fowler's Data Mapper Layer concept](https://martinfowler.com/eaaCatalog/dataMapper.html). It's, "a layer of Mappers that moves data between objects and a database while keeping them independent of each other and the Mapper itself".

In most tech stacks when you want to represent records in a database table you create classes in your code base to represent them to hold them in memory and prep them for transit to the actual database. These are what Martin references as "objects" in the above quote. Salesforce already creates these classes for you in the background to represent your Custom and Standard Objects. It's why you can just inherently write `Case cs = new Case();` in Apex and it creates a brand new Case record for you.  

Since Salesforce already does that work for you, the Data Mapper Layer, just turns into the Selector Layer and within the Selector Layer we are basically just concerned with housing and performing queries for our respective objects. You will ideally call upon the Selector Layer every single time you need to make a query in Apex.