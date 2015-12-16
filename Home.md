### Chapter 1

- What behaviour will we need to produce the revised report? Put another way, what set of tests, when passed, will demonstrate the presence of code we are confident will compute the report correctly? (p. 4)

- Run _all_ tests and fail. (p. 7)

- The problem is the dependency between the code and the tests -- you can't change one without changing the other. Our goal is to be able to write another test that "makes sense" to us, without having to change the code, something that is not possible with the current implementation. (Dependency and Duplication, p. 8)

