## Onion architecture

- `addresses the challenges` faced with 3-tier and n-tier architectures
- `provide a solution` for common problems
- layers interact to each other by `using the Interfaces`.

## Prinsiples

- based on the `inversion of control principle` (interfaces)
- the architecture `depends on actual domain models` (not on the data layer)
- comprised of `multiple concentric layers` interfacing each other towards the core that represents the domain

## Problem and solution

**Problem**:
- in 3-tier and n-tier architectures, `none of the layers are independent`

**Solution**:
- move all `coupling towards the center` (domain layer)

![](https://www.codeguru.com/imagesvr_ce/2236/Onion1.png)

## Layers

### Domain Layer

- `represents the business` and behavior objects and interfaces
- domain entities `don't have any dependencies`

### Repository Layer

- creates an `abstraction` between the domain entities and business logic of an application
- consists of the `data access pattern`
- map the data `from data source to a business entity`
- `persist changes` in the business entity to the data source

### Services Layer

- holds interfaces with `common CRUD operations`
- `between the UI layer and repository layer`
- also `could hold business logic` for an entity

### UI Layer

- `UI and tests` (Web API or Unit Test project)
- has an implementation of the `dependency injection` principle

## Benefits and Drawbacks of Onion Architecture

**Benifits:**
- layers are connected through interfaces. Implantations are provided during run time
- is built on top of a domain model
- all external dependency, like database access and service calls, are represented in external layers
- no dependencies of the Internal layer with external layers
- couplings are towards the center
- flexible and sustainable and portable
- no need to create common and shared projects
- can be quickly tested because the application core does not depend on anything

**Drawbacks:**
 - not easy to understand for beginners, learning curve involved. Architects mostly mess up splitting responsibilities between layers
- heavily used interfaces