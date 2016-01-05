## Test-Driven Development Patterns

#### Start out

Use a visible instance variable. Encapsulate it as the new functionality built on top of it make it possible. Or provide an accessor to make it part of the public API.

#### From concrete to general

Implement all the concretes, then reconcile the differences and move general code to common place.