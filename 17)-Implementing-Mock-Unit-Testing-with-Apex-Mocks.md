# Implementing Mock Unit Testing with Apex Mocks

### What is Apex Mocks?

[Apex Mocks](https://github.com/apex-enterprise-patterns/fflib-apex-mocks) is unit test mocking framework for Apex that was inspired by the very popular [Java Mockito framework](https://site.mockito.org/). The Apex Mocks framework is also built using [Salesforce's Stub API](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_stub_api.htm) which is a good thing, there are mocking frameworks in existence that do not leverage the Stub API... you shouldn't use them as they are considerably less performant. In fact, as a remnant of the past, Apex Mocks still has an option to not use the Stub API, don't use it.

To make this super simple, Apex Mocks is an excellent framework that allows you to not only create mock (fake) versions of your classes for tests, but also allows you to do a number of other things like create mock (fake) records, verify the amount of times a method was called, verify method call order and lots more. There is not another mocking framework for the Apex language that is anywhere near as robust.  

***

### Do you have to use the Apex Common Library to use Apex Mocks?

While you don't have to use the Apex Common Library to use Apex Mocks, they are built to work extremely well together. Without the use of the Apex Common Library you will need to ensure that all of your classes utilize [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection). While this isn't a massive feat, it's something you have to be cognizant of. If you decide to use the Apex Common library and leverage the <a href="https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/04)-The-fflib_Application-Class" target="_blank">the fflib_Application class factory</a> you can leverage the [setMock methods](https://github.com/apex-enterprise-patterns/fflib-apex-common/blob/master/sfdx-source/apex-common/main/classes/fflib_Application.cls#L114) to avoid needing to setup all your classes using dependency injection. It's pretty convenient and the whole situation a bit easier. We'll take a look at both methods below: 

_**Using Apex Mocks without Apex Common Example**_

```

```


_**Using Apex Mocks with Apex Common Example**_

```

```

***

### Apex Mocks Class and Method Cheat Sheet

There are a ton of classes, and a ton of methods in those classes, in the Apex Mocks library. I'm going to highlight the most frequently used methods in each class and how and when to leverage them. There are more methods in these classes, but if you end up needing them you'll have to do the research for yourself (unless I end up updating this someday... or someone else adds them out of the kindness of their heart).

**_fflib_Answer Class_** - 

---
**_fflib_AnyOrder Class_** - No need to use this, around for backwards compatibility purposes I believe.

---
**_fflib_ApexMocks Class_** - 

---
**_fflib_ApexMocksUtils Class_** - 

---

**_fflib_ArgumentCaptor Class_** - 

---

**_fflib_IDGenerator Class_** - 

---

**_fflib_InOrder Class_** - 

---

**_fflib_InvocationOnMock Class_** - 

---

**_fflib_Match Class_** - 

---

**_fflib_MatcherDefinitions Class_** -

---

**_fflib_MethodCountRecorder Class_** - 

---

**_fflib_MethodReturnValue Class_** - 

---

**_fflib_MethodReturnValueRecorder Class_** - 

---

**_fflib_System Class_** - 


---

**_fflib_VerificationMode Class_** - 

---


 

***

### Example Apex Mocks Classes

[Task_Service_Impl_Test](https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/blob/main/src/classes/Apex_Common_Abstract_Task_Factory_Pattern_Example/Task_Service_Impl_Test.cls)

***

### Next Section

That's it! You're done! You can go back to the [home page here.](https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki)