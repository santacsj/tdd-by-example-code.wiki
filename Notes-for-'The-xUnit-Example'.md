### Chapter 18

> If we have a test case that sets a flag inside the test methods, then we can print the flag after we're done and make sure it's correct. Once we have verified it manually, we can automate the process. (p. 91)

The *Log String* testing pattern can be a *Start out* pattern as well.

> Lots of refactoring has this feel -- separating two parts so you can work on them separately. If they go back together when you are finished, fine; if not, you can leave them separate. [..] but first we have to differentiate the parts of our one example (p. 93)

The idea of mitosis - duplication of a cell - is mentioned here. A code with all its detail is written first, then duplicated and changed in parts to do something else. The code that is left intact is to be generalised. Or code that is written with all its details can be easier to generalise, by taking out parts of it to a superclass.

> [..] take code that works in one instance and generalise it to work in many by replacing constants with variables. Here the constant was hardwired code, not a data value, but the principle is the same. TDD makes this work well by giving you running concrete examples from which to generalise [..] (p. 93)

Another form of the above idea is to write a concrete code first, then replace parts of it with more general abstractions (see *Template Method*).

> Finally, the `run()` method uses attributes from the superclass only, so it probably belongs in the superclass. (I'm always looking to put the operations near the data.) (p. 94)

Good to remember.

> It is not necessary to work in such tiny steps as these. Once you've mastered TDD, you will be able to work in much bigger leaps of functionality between test cases. However, to master TDD you need to be able to work in such tiny steps when they are called for. (p. 95)

This includes being able to write small to-dos with increasing complexity, being able to select the next one based on this complexity or being able to add new ones when the gap between two is too wide to be covered in one step.

### Chapter 19

> We can immediately use our new facility to shorten our tests. (p. 99)

Use newly written functionality to rewrite all tests. Same idea with *The Money Example*.

> This is a common pattern -- one test can be simple if and only if another test is in place and running correctly (p. 99)

The mitosis simili applies to test code as well. When you have a separate test checking something, you can remove that same check from all other tests.

### Chapter 20

> All of those flags are starting to bug me, and they are missing an important aspect of the methods [..] I'm going to change the testing strategy [..] (p. 101)

... and *refactored* the existing tests to the new strategy. Here an in-between to-do's been introduced to cover the missing aspect before the next functionality added.

> This breaks `testSetUp` [..] We change the expected value: [..] Now this test is doing the work of both tests, so we can delete [..] Doing a refactoring based on a couple of early uses, then having to undo it soon after is fairly common. (p. 102)

Refactored is emphasised (in previous note) because it really is about doing safe, small refactoring steps and removing duplication.

### Chapter 21

> In general, the order of implementing the tests is important. When I pick the next test to implement, I find a test that will teach me something and which I have confidence I can make work. If I get that test working but get stuck on the next one, then I consider backing up two steps. (p. 105)

Choose the tests in the order that they help the implementation of the next one. Here, implement functionality first to report test run statistics, which makes testing for test failure handling possible.

> We could turn the constant string "0" for the number of failed tests into a variable in the same way as we realised `runCount`, but the tests don't demand it. So instead we write another test (p. 107)

Nice way how to figure out we have a missing test.

### Chapter 22

> We'll write a smaller grained test to ensure that if we note a failed test, we print out the right results [..] If we can get the summary to print correctly when these messages are sent in this order, then our programming problem is reduced to how to get these messages sent. (p. 109)

Having a failing test commented out, work forward to implement the collaborator. Call the methods of the collaborator directly to test if it produces the expected behaviour. Then call the collaborator from the code called by the failing test to test if the methods are actually called when needed. Check the collaborator's state to see that happened. *Note: another approach would have been to use mocks*, *Note 2: It can be thought of as adding another to-do item and implementing it right away.*

### Chapter 23

> Duplication is always a bad thing, unless you look at it as motivation to find the missing design element. (p. 113)

Good to remember.

> Working hard to make tests run in isolation doesn't do us much good if we only ever run one at a time. (p. 113)

See ch. 21 p. 105, reference to test selection/order, that I need to learn something with every test which I can use to implement the next thing, back out otherwise.

> Implementing the `add()` method [..] (p. 114)

Fastest mode: made test compile and obvious implementation in one single step.

> Wrote part of the implementation, but without making the test work. (p. 117)

Fastest mode: Changed one test, changed all implementation under red bar, then fixed the failing tests by rewriting them using the new functionality.