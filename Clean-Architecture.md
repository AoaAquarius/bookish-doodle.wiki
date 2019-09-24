# Part II Starting with the Bricks: Programming Paradigms

Three paradigms:

## Structured Programming
No "go-to" statement.
Mathematics is the discipline of proving provable statements true. Science, in contrast, is the discipline of proving provable statement false.
Software is like a science. Test is to help proving the incorrectness which we call it a bug. We only can make sure our software correct enough for our purposes.
## Object-Oriented Programming
OO imposes discipline on indirect transfer of control.
## Functional Programming
Variables are immutable.
Event Sourcing: store transactions (append only) other than states. Calculate states whenever needed.


# Part III Design Principles

## The Single Responsibility Principle
A module should be responsible to one, and only one, actor. Separate the code that different actors depend on.
## The Open-Closed Principle
A software artifact should be open for extension but closed for modification.
If component A should be protected from changes in component B, then component B should depend on component A.
Transitive dependencies are a violation of the general principle that software entities should not depend on things they don't directly use.
## The Liskov Substitution Principle
## The Interface Segregation Principle
## The Dependency Inversion Principle
Don't refer to volatile concrete classes.
Don't derive from volatile concrete classes.
Don't override concrete functions.
Never mention the name of anything concrete and volatile.


# Part IV Component Principles

## Component
Components are the units of deployment.
 

## Component Cohesion
REP: The Reuse/Release Equivalence Principle
CCP: The Common Closure Principle
CRP: The Common Reuse Principle. The CRP says that classes that are not tightly bound to each other should not be in the same component.
 

## Component Coupling
Two primary mechanisms for breaking the cycle:
1. Apply the Dependency Inversion Principle. Using interface.
2. Create a new component that both components depend on. Move the classes that they both depend on into that new component.


# Part V Architecture

## What is Architecture?
The primary purpose of architecture is to support the life cycle of the system. Good architecture makes the system easy to understand, easy to develop, easy to maintain, and easy to deploy. The ultimate goal is to minimize the lifetime cost of the system and to maximize programmer productivity.

A good architect maximizes the number of decisions not made.

The strategy behind that facilitation is to leave as many options open as possible, for as long as possible.

## Independence

A good architecture must support:
* The use cases and operation of the system
* The maintenance of the system
* The development of the system
* The deployment of the system

### Leaving Options Open

A good architecture makes the system easy to change, in all the ways that it must change, by leaving options open.

### Decoupling Layers

For example, a system can be divides into decoupled horizontal layers - the UI, application-specific business rules (the validation of input), application-independent business rules (the calculation of interest rates), and the database.


### Decoupling Use Cases

While layers are horizontal way to divide the system, use cases might be vertical ways to divide the system. For example, adding a new order and deleting a order will change at a different rate and for different reasons.


### Decoupling Mode

Sometimes we have to separate our components all the way to the service level. SOA or Micro-services. There are many ways to decouple layers and use cases. They can be decoupled at the source code level, at the binary code (deployment) level, and at the execution unit (service) level.


## Boundaries: Drawing Lines

Which kinds of decisions are premature? Decisions that have nothing to do with the business requirements - the use cases - of the system. These include decisions about frameworks, databases, web servers, utility libraries, dependency injection, and the like. A good system architecture is one in which decisions like these are rendered ancillary and deferrable. A good system architecture does not depend on those decisions. A good system architecture allows those decisions to be made at the latest possible moment, without significant impact.

## Policy And Level

A strict definition of "level" is "the distance from the inputs and outputs." The farther a policy is from both the inputs and the outputs of the system, the higher its level. The policies that manage input and output are the lowest-level policies in the system. 

Higher-level policies - those that are farthest from the inputs and outputs - tend to change less frequently, and for more important reasons, than lower-level policies. Lower-level policies - those that are closest to the inputs and outputs - tend to change frequently, and with more urgency, but for less important reasons.

## Business Rules

Critical Business Rules are critical to the business itself, and would exist even if there were no system to automate them.

An Entity is an object within our computer system that embodies a small set of critical business rules operating on Critical Business Data.

A use case is a description of the way that an automated system is used. It specifies the input to be provided by the user, the output to be returned to the user, and the processing steps involved in producing that output. A use case describes application-specific business rules as opposed to the Critical Business Rules within the Entities.

## The Clean Architecture

Please refer to P203.

Example: P208.

## Presenters And Humble Objects

The Humble Object pattern is a design pattern that was originally identified as a way to help unit testers to separate behaviors that are hard to test from behaviors that are easy to test.

The View is the humble object that is hard to test. The Presenter is the testable object.

It has long been known that testability is an attribute of good architectures. The Humble Object pattern is a good example, because the separation of the behaviors into testable and non-testable parts often defines an architectural boundary. The Presenter/View boundary is one of these boundaries, but there are many others.

ORMs would be better named "data mappers", because they load data into data structures from relational database tables. Where should such ORM system reside? In the database layer of course. Indeed, ORMs form another kind of Humble Object boundary between the gateway interfaces and the database.

## Test Boundary

Tests are very detailed and concrete.

Don't depend on volatile things. GUIs are volatile.

The purpose of the testing API is to decouple the tests from the application. This decoupling encompasses more than just detaching the tests from the UI: the goal is to decouple the structure of the tests from the structure of the application.



# Part VI Details

The database is a detail.

The web is a detail.

Frameworks are details.