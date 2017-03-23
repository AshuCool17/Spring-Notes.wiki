# Aspect Oriented Programming
* Drawback of procedural programming and OOP is separation of concerns.
* Need for cross cutting concerns.

## Separate Code
* Solution is to create a Different Logger class.  
* Code is still required to call the newly created Logger Class.  
* Too many relationships to the crosscutting objects.  
* Cannot be changed all at once.  

Create an Logging Aspect, Transaction Aspect, Security Aspect
* We need not to reference Logging Aspect, instead we have the configuration file where we can decide which aspect to be applied to which objects.
* Aspects can be wrapped around methods
  