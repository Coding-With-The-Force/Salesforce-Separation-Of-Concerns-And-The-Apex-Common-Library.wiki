# The Template Method Pattern

### What is the Template Method Pattern?

The [Template Method Pattern](https://youtu.be/7ocpwK9uesw) is one of the more popular [Behavioral Design Pattern](https://sourcemaking.com/design_patterns/behavioral_patterns). The Template Design Pattern basically is creating a skeleton class that a sub class can  extend that has some core functionality pre-built, but expects you to fill out (although not explicitly) other methods, that you can override in your sub class, to actually get much benefit out of it. Most trigger frameworks in existence leverage the Template Method Pattern. In fact there are a lot of frameworks in existence out there that leverage this pattern and I'm not even sure the creators know they leveraged it.

***

### Why is it Useful?

This pattern is extremely useful because it allows you to define the core, generic parts of a class implementation (so it doesn't need to be re-built over and over), while also allowing different developers the ability to implement their unique logic for their specific implementation. Take for instance a simple trigger handler class.
//Continue this later

***

### Where does it fit into Separation of Concerns?

***

### Where is it used in the Apex Common Library

This design pattern is leveraged heavily by the [fflib_SObjectDomain](https://github.com/apex-enterprise-patterns/fflib-apex-common/blob/master/sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls) class in the Apex Common Library. 

***

### Example Code (Abstract Task Creation App)

***

### Next Section

<a href="https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/10)-The-Domain-Layer" target="_blank">Part 10: The Domain Layer</a>