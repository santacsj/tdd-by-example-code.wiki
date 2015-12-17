### Chapter 1

> What behaviour will we need to produce the revised report? Put another way, what set of tests, when passed, will demonstrate the presence of code we are confident will compute the report correctly? (p. 4)

As in [TDD: Where Did It All Go Wrong?](http://www.infoq.com/presentations/tdd-original) explained, it really isn't about testing everything. You need to collect your business rules and test for them. It also shows that to start out, you collect all your rules and work out the in between steps towards them next.

> Run all tests and fail. (p. 7)

The emphasis is on the "all" part. You need to run all tests to see your tests fail and once in green, all your tests to see that everything is still green as you refactor to the clean solution.

> The problem is the dependency between the code and the tests -- you can't change one without changing the other. Our goal is to be able to write another test that "makes sense" to us, without having to change the code, something that is not possible with the current implementation. (Dependency and Duplication, p. 8)

AFAIU this is to refactor the code to/towards a level where expressing new ideas with it requires no change at all.