### Chapter 1

> What behaviour will we need to produce the revised report? Put another way, what set of tests, when passed, will demonstrate the presence of code we are confident will compute the report correctly? (p. 4)

As in [TDD: Where Did It All Go Wrong?](http://www.infoq.com/presentations/tdd-original) explained, it really isn't about testing everything. You need to collect your business rules and test for them. It also shows that to start out, you collect all your rules and work out the in between steps towards them next.

> Run all tests and fail. (p. 7)

The emphasis is on the "all" part. You need to run all tests to see your tests fail and once in green, all your tests to see that everything is still green as you refactor to the clean solution.

> The problem is the dependency between the code and the tests -- you can't change one without changing the other. Our goal is to be able to write another test that "makes sense" to us, without having to change the code, something that is not possible with the current implementation. (Dependency and Duplication, p. 8)

AFAIU this is to refactor the code to/towards a level where expressing new ideas with it requires no change at all.

### Chapter 2

> If the clean, simple solution is obvious but it will take you a minute, then make a note of it and get back to the main problem, which is getting the bar green in seconds. (p. 11)

It explains how the TDD cycle needs to be pretty fast. It also implies that in order to achieve this, you really need to break your TODOs down to small steps, choose the order of implementation so that the one supports the implementation of the other and remove duplication ruthlessly to always have a single point to change.

> Divide and conquer, baby. First we'll solve the "that works" part of the problem. Then we'll solve the "clean code" part. (p. 11)

This is a recurring idea/strategy in the book, to always break things down to smaller, manageable pieces.

> - Fake It - Return a constant and gradually replace constants with variables until you have the real code
- Use Obvious Implementation - Type in the real implementation. (p. 13)

To _fake it_, break up constants to its components, replace components with variables. See the test case what components make up your constants.

Kent's flow of work is to use Obvious implementation, but when he gets a red bar he switches to Fake it as a defensive strategy (to slow down). He uses Triangulation (see Chapter 3) when he cannot see how to eliminate duplication between test and code.

> The translation of a feeling (for example, disgust at side effects) into a test (for example, multiply the same Dollar twice) is a common theme in TDD. (p. 14)

To redesign the interface of the class, just rewrote the existing test with new interface in mind, which started a new TDD cycle, got it green again and removed duplication.

### Chapter 3

> Another implication is that Value Objects should implements `equals()`, because one $5 is pretty much as good as another. (p. 15)

Realised that the code being implemented can be expressed with a design pattern. The pattern implied an operation. It was first added to the list, then implemented. It is chosen to be implemented because it is the next in-between step to implement another todo: make amount private. Equals caused `hashCode()` -- because of the Java `Object.equals()` contract -- to be added to the list as well.

> By analogy, when we triangulate, we only generalise code when we have two examples or more. We briefly ignore the duplication between test and model code. When the second example demands a more general solution, then and only then do we generalise. (p. 16)

Triangulation kind of means to use edge cases to trace the boundaries of the problem with the asserts. If you see how to eliminate the duplication between the test and code, just use Fake it.

### Chapter 4

> Now that we have defined equality, we can use it to make our tests more "speaking." (p. 19)

Use result of a refactor or newly implemented functionality to rewrite tests to improve test readability, design and clarity. See _Dependency and Duplication, p. 8_.

> If the test for equality fails [..], then the test for multiplication could also fail [..]. This is a risk that we actively manage in TDD. (p. 20)

"Actively" means tests are written for all behaviour which takes care of the risk. If it doesn't, we'll know what tests been left out (shown by the failing tests) and we simply write them then.

### Chapter 5

> How are we going to approach the first test [..] on that list? It seems to be a big leap. I'm not sure I can write a test that I can implement in one little step. (p. 23)

Realised that there is still missing functionality before we can write the final test. Made a plan: once we have the functionality of CHF in place, then we'll be able to add USD to CHF. See _What behaviour will we need [..] p. 4_ for the same idea. Added an in-between step to the list to test drive CHF first.

> What short step will get us to a green bar? Copying the `Dollar` code and replacing `Dollar` with `Franc`. (p. 23)

It's ok to duplicate even complete classes to get to green bar quick. The final step is there to remove duplication.

### Chapter 6

> One possibility is to make one of our classes extend the other. I tried it, and it hardly saved any code at all. (p. 27)

Before deciding which direction to take with the tests, it's ok to play around with the code to work out designs.

During refactoring tests are run after almost every step. First to establish a baseline when no change has been made, after that to maintain confidence the code still works.

> First we notice that the tests for equality don't cover comparing `Franc`s to `Franc`s. (p. 29)

When copying code over to get to green quickly, copy the tests covering that piece of code over as well. When working with legacy code ...

> Write the tests you wish you had. If you don't, you will eventually break something while refactoring. Then you'll get bad feelings about refactoring and stop doing it so much. (p. 29)

Self explanatory. Good to remember tho.

> What happens when we compare `Franc`s to `Dollar`s? (p. 31)

This question comes from the fact that we just made `equals` common to `Franc` and `Dollar`. We need to know what happens in that case, also we need to have our expectation what should happen to be able to test for it.

### Chapter 8

> The two subclasses of `Money` aren't doing enough work to justify their existence, so we would like to eliminate them. (p. 36)

The aim is to remove duplication before new functionality is added. This observation is about the current state of the code, we're still in refactoring mode from chapter 5.

### Chapter 9

> What is there on our to-do list that might help us to eliminate those pesky useless subclasses? [..] How do we test for currencies at the moment? (p. 39)

We are still in refactoring mode, trying to remove duplication meant by the `Money` subclasses. However to do that we need a new functionality in place. So we're doing that and we get back to 'Dollar/Franc duplication' after it's done.

Noticed that the small steps Kent writes about is not really TDD, but rather how refactoring is described in Martin Fowler's book. To take small steps to always use the compiler as a safety net and to be always able to revert a step.

A technique is described by Kent to do a change to one subclass in small steps and do the same to another in one big step when we know that's the right solution.

> The dogmatic answer is that we'll wait, not interrupting what we're doing. [..] I will entertain a brief interruption [..] and I will never interrupt an interruption (p. 41)

To not interrupt what we're doing has one simple benefit, the small steps are not mixed up with small steps of another functionality, so we're not leaving something half done.

### Chapter 10

> Rather then apply minutes of suspect reasoning, we can just ask the computer by making the change and running the tests. (p. 46)

Use what you have built - the tests - to run thought experiments instead of running them in your mind.

> Code without tests? Can you do that? We could certainly have written a test for `toString()` before we coded it. (p. 47)

No need for test when code is 'debug' code and we are about to see the result plus the bar is red. No new test when in red!

> The conservative course is to back out that change that caused the red bar so we're back to green. Then we can change the test for `equals()`, fix the implementation, and retry the original change. (p. 47)

This is what you do when have a red bar and need another test.

### Chapter 11

> Eliminated tests that made sense with the old code structure but were redundant with the new code structure (p. 53)

Deleted tests which tested code/class that we're about the delete. Checked if the test still valid. If it were probably rewrote it with the new code facilities. Also removed duplicate checks in the light of the current implementation.

### Chapter 12

> It's a new day, and our to-do list has become a bit cluttered, so we'll copy the pending items to a fresh list. (p. 55)

It probably is also advised that when a feature is finished the to-do items we added along the way - i.e. error handling, edge cases - be implemented before tasks are removed from the list.

> I'm not sure how to write the story of the whole addition, so we'll start with a simpler example: $5 + $5 = $10. (p. 55)

Reduced a problem to a simpler one. Instead of testing for addition _and_ multiple currencies do addition first and when that's in place, make it support multiple currencies. The first step carves out the infrastructure while the subsequent steps add the detail.

> Where the design isn't obvious, I will still fake the implementation and refactor. (p. 55)

While use 'obvious implementation' when the code infrastructure is there to support your test and implementation, switch to 'fake it' or even to 'triangulation' when you need to design.

Simply rewrote the test we previously wrote for the simpler case now with the additional classes (or metaphors) to include currencies. A technique to flesh out new infrastructure is presented here to write the test in reverse order, starting form the assert. This makes it easier to figure out what collaborators you'll need to get to your result.

### Chapter 13

> This time, however, it's not obvious to me how to work backward. So, even though it feels a little speculative, we'll work forward. (p. 61)

We do not have the functionality to replace the fake implementation with a real one, so the only option is to 'work forward': while in green with the fake, we go forward with implementation another test for the functionality we need to remove the fake. Once that's in place, we return to remove the fake.

> I carefully chose parameters that would break the existing test. (p. 63)

We have a fake implementation in place returning `Money.dollar(10)`, so to be able to check progress (== have a failing test) this new test will assert for something else then 10.

To test for a subclass/implementation returned from a method, Kent first calls the method from a test and casts the result of that exact case when that subclass/implementation is excepted down to the concrete class. This is used as a first step force the creation of that class.

To generalise logic - just as with Dollar/Franc - both implementations of the interface that can be returned from a method call is faked in to a method. Once all required implementation fakes are there, it can be refactored to use polymorphism.

### Chapter 14

> Does `Array.equals()` check to see if the elements are equal? (p. 69)

While refactoring - in green - quickly wrote a test to check if an assumption is correct. See 'Learning Test'.

> I'm not going to write tests for these, because we are writing this code in the context of a refactoring. If we get to the payoff of the refactoring and all of the tests run, then we expect the code to have been exercised. If I were programming with someone who didn't see exactly where we were going with this, or if the logic became the least bit complex, I would begin writing separate tests. (p. 69)

Self explanatory and to be remembered :).

> Wait a minute! We got a red bar. [..] Because this was a surprise, let's write a test to communicate what we discovered (p. 70)

While in red, wrote a test to make note of an edge case and made the implementation to get all failing tests to green. This is a violation of the rule to not write test while in red. It can be done, apparently :).

What was done in this chapter was basically the reduce with conversion feature was implemented for the final/original feature. What needs to be noticed is that it was done in small steps: first just addition, then addition with identity conversion, then with conversion to a different currency. This also makes it possible to really be able to go to green quickly, with oneliners and to know the exact location where to do it.

### Chapter 15

> We have two paths forward. We can make it work quickly by writing a more specific test and then generalising, or we can trust our compiler not to let us make mistakes. (p. 73)

The chapter shows both techniques. First the test is made specific by using `Money` directly instead of `Expression`, then code was changed to make the second argument possible to be referenced as an `Expression`. The first argument of the addition was simply changed to `Expression` and fixed the compiler errors.