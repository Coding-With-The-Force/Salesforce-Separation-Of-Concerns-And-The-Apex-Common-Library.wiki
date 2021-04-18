# The Builder Pattern

### What is the Builder Pattern?

[The Builder Pattern](https://refactoring.guru/design-patterns/builder) is a [Creational Design Pattern](https://refactoring.guru/design-patterns/creational-patterns) that allows you to construct a complex object one step at a time. Think about the construction of a car or your house or maybe something less complicated, like the construction of a desktop computer. When you're creating a new desktop computer you have to make a ton of selections to build the computer. You have to get the right cpu, motherboard, etc. Instead of passing all that selection information into a class that constructed the computer, it'd be a lot nicer to build it step by step. Let's check out some examples:
//need to finish this example

Non-Builder Pattern Computer Building Class Example:
```
public class ComputerBuilderController(){
    public void createMidTierComputer(GraphicsCard selectedGraphicsCard, CPU selectedCPU, MotherBoard selectedMotherboard, Fan selectedFan, NetworkCard 
    selectedNetworkCard){
        new ComputerCreator(selectedGraphicsCard, selectedCPU, selectedMotherboard, selectedFan, selectedNetworkCard).getComputer();
    }

}

public class ComputerCreator{
    //This could go on for forever and you might have 30 different constructors with different variations
    public ComputerCreator(GraphicsCard selectedGraphicsCard, CPU selectedCPU, MotherBoard selectedMotherboard, Fan selectedFan, NetworkCard 
    selectedNetworkCard){
        setComputer();
    }

    private void setComputer(){
        //some code to setup the computer
    }

    public Computer getComputer(){
        return computer;
    }
}

```

***

### Why is it Useful?

Take the computer example above, without the builder pattern you get one of two things. You either get an enormous constructor you send all your computer parts to (that you will likely pass a ton of nulls to) or you have a ton of constructors to represent different computer variations... either choice is not a great choice. Complex objects typically have potentially hundreds of optional choices you can make, you need something more robust to select those options.

The builder pattern allows you to select those options piece by piece if you want them. Take for instance the computer example again. Desktop computers do not need things like network cards or speakers or a webcam to function. That being said, many people building a computer may want them for one reason or another to make their specific computer useful for them. Instead making constructor variations for every combination of those items, why not just use the builder pattern to add them as needed? It makes the code a whole lot easier to deal with and easier to extend in the future.

***

### Where does it fit into Separation of Concerns?

***

### Where is it used in the Apex Common Library

This design pattern is leveraged heavily by the [fflib_QueryFactory](https://github.com/apex-enterprise-patterns/fflib-apex-common/blob/master/sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls) class in the Apex Common Library. It allows us to build complex SOQL queries by building them step by step.

***

### Example Code

The [fflib_QueryFactory class](https://github.com/apex-enterprise-patterns/fflib-apex-common/blob/master/sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls) is an example of a class designed using the builder pattern.

The [https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/blob/main/src/classes/Apex_Common_Abstract_Task_Factory_Pattern_Example/Case_Selector.cls#L43](Case_Selector) class I've created has several examples of how it looks when you call and utilize a class leveraging the builder pattern.

***

### Next Section

<a href="https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/13)-The-Selector-Layer " target="_blank">Part 13: The Selector Layer</a>