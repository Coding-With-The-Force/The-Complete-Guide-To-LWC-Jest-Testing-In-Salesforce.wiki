### Creating the Jest Test File

Before we actually write our tests, we need to make a jest test file inside of our lightning web component folder! Let's go through the steps of creating a jest test for an LWC below:  

1) If you haven't done so yet, make sure to create your LWC, we need to make it first so that we can put our jest test file in the same folder as our LWC!  

2) Once your LWC is created, create a folder named "__tests__" inside your LWC folder.  

3) After your folder "__tests__" is created inside your LWC's folder, create a new js file and name it "theNameOfYourLWC.test.js"

4) Batta Boom, Batta Bing, you ready to make a jest test now fam.

_**Note:**_ In Illuminated Cloud 2 you can just right click on your LWC's folder, go to New -> "Lightning Web Component Javascript Test File" and it will do steps 2-3 for you automatically.  

***

### The Basics of Writing a Jest Test  

Depending upon the complexity of your Lightning Web Component, your jest test could be simple, or it could be complicated, but either way these basic concepts are important. Let's take a look at a very very veryyy basic jest test example and break it down piece by piece.

Simple jest test example:  
```
describe('Addition function', ()=>{
	test('2+3=5', ()=>{
		const num = 2+3;
		expect(num).toBe(5);
	});
});
```
The above example is extremely simple, in fact, it's so simple it's not even testing an LWC! But you should see three key words in there. Those keywords are "describe", "test", and "expect". Let's go over each below:

**describe** - This keyword defines a test suite (or groups multiple tests together). Use this if you would like to group multiple similar types of tests together in a single block.  

**test** - This keyword can also be replaced with the keyword "it", either one will work here, but I personally prefer the keyword "test" as I think it's more clear what you are writing, because what you are writing is indeed a test! The "test" keyword indicates the start of a single jest test method.  

**expect** - This keyword is used when you want to test the value of something! For instance, we "expect" our variable named "num" "to be" the value 5 and what that expect keyword is doing above is checking to verify if that is true. It's very similar to the Assert class that you use when writing tests in Apex! If you would like to see a list of all of the "matchers" that can be appended to the end of the "expect" keyword (like "toBe" in the example above), you can check out a list of all of them [here](https://jestjs.io/docs/using-matchers).  

***

### The beforeEach and afterEach Functions   

In Apex when you want to have something setup for you prior to a test method running you would use a method annotated with @testSetup. The beforeEach and the afterEach functions in jest work in the same way. beforeEach runs code before each of your jest tests run and the afterEach funtion runs after each jest test runs. Pretty niftyyyyy. Let's check that magic out in action.  

beforeEach Example:  
```
beforeEach(()=>{
    console.log('I run before your test runs!');
});
```

afterEach Example:  
```
afterEach(()=>{
    console.log('I run after your test runs!');
});
```  
The above examples are obviously very simple examples just to give you an idea of how these methods are setup and how they work, in reality you will likely be setting up or tearing down html elements that you need for testing in your jest tests in these methods, should you decide to use them. Just as a reminder though, these methods run before or after EVERY SINGLE JEST TEST. So make sure you need the code in them running before each test and that the code won't be detrimental to any of the individual jest tests in your test js file.  

***

### Creating DOM/HTML Elements for your Jest Test  

More than likely the vast majority of your LWC's have a UI component to them and the only way to properly test them would be to test that values actually were populated and displayed in the html file of your LWC. You might be thinking, "Yea, you right, but how the heck can I test that? No one is viewing the lwc during the jest test...". No worries fam, there's an answer to that in the form of "import {createElement} from 'lwc'". We're gonna use that import to build our LWC's html so we can test it properly! Yay!!  

Let's take a look at a simple example of this in action:  

```
import {createElement} from 'lwc';
import componentYouAreTesting from 'c/componentYouAreTesting';

describe('componentYouAreTesting Test Suite", ()=>{
    test('example creation of dom element', ()=>{
        const testingComponent = createElement('c-component-you-are-testing', {
            is:componentYouAreTesting;
        });
        document.body.appendChild(testingComponent);
    });
});

```  

The above code has successfully appended the lightning web component named "componentYouAreTesting" to the DOM and now you will be able to test whether or not data gets appended to that element successfully! Let's figure out how to setup a bit more complicated scenarios below, and how we can actually verify DOM elements get filled out as expected.  

***

###