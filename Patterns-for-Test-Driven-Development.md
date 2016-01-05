## Test-Driven Development Patterns

#### Start out

Use a visible instance variable. Encapsulate it as the new functionality built on top of it make it possible. Or provide an accessor to make it part of the public API.

Downcast a reference to concrete class to state that it should be of a certain type. Remove cast once new functionality built on top of it make it possible.

#### From concrete to general

Implement all the concretes, then reconcile the differences and move general code to common place.

Downcast a reference to concretes and express functionality for every concrete separately. Generalise functionality to polymorphism.

#### From simple to complex

Implement new functionality in its simples form, then add more and more complexity in small increments e.g. addition of Dollar to Dollar, then addition of Dollar to Dollar with currency conversion from USD to USD, finally addition with currency conversion between different currencies.