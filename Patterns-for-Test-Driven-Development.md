## Test-Driven Development Patterns

#### Start out

Use a visible instance variable. Encapsulate it as the new functionality built on top of it make it possible. Or provide an accessor to make it part of the public API.

#### From concrete to general

Implement all the concretes, then reconcile the differences and move general code to common place.

#### From simple to more complex

Implement new functionality in its simples form first, then add more and more complexity in small increments e.g. addition of Dollar to Dollar, then addition of Dollar to Dollar with currency conversion from USD to USD, finally addition with currency conversion between different currencies.