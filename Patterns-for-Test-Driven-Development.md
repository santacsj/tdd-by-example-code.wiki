## Test-Driven Development Patterns

#### Start out

Use a visible instance variable. Encapsulate it as the new functionality built on top of it make it possible. Or provide an accessor to make it part of the public API.

Downcast a type to state that the value should be of a certain subtype. Remove cast once new functionality built on top of it make it possible.

Use the *Log String* testing pattern. Print out value of internal state, or sequence of execution. Assert for the value(s) alone, or the sequence as well.

#### From concrete to general

Implement all the subtypes. Prepare holder for general code, reconcile the differences, then move general code to holder.

Downcast a value to it subtypes. Express functionality for every subtype separately, reconcile the differences, then express functionality with polymorphism.

Replace a reference of a subtype with its super type, then fix the compile errors.

Write the code with steps broken up to very small pieces. Move all piece to another class, which you would like to generalise.

#### From simple to complex

Implement new functionality in its simples form, then add more and more complexity in small increments e.g. addition of Dollar to Dollar, then addition of Dollar to Dollar with currency conversion from USD to USD, finally addition with currency conversion between different currencies.

#### Reduce duplication by reducing over coverage

One test can be simple if and only if another test is in place and running correctly. When you have a separate test checking something, you can remove that same check from all other tests.

## Red Bar Patterns

#### Experimentation

Make a change, run the tests, see if the idea works out.

#### Edge case Test

Discovered an edge case related to the current test. Instead of 'To back out', write a test for the edge case, then use a 'Green Bar Pattern' to get all tests to green.

## Green Bar Patterns

#### To work backward

Replace constants with variables, see *Fake it*. Replace direct call to code/method with dynamic call/polymorphism.

#### To work forward

To have a fake implementation, a green bar and to start another TDD cycle to introduce new functionality that is needed to remove the fake.

#### To back out

Revert the change that caused the red bar. Do not use another *Red Bar Pattern* while the bar is red.

#### No test

Do not write test for debug code. It is not part of the functionality and you are about to see if it works very soon.

Do not write tests when the bar is red. Use *To back out* or one of the *Green Bar Patterns* first.

Do not write tests for classes created during refactoring. These will be exercised by the test you are refactoring for. Do write tests however the first time such class needs to provide complex behaviour, see *To work forward*.