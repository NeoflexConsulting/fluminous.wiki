## What is Fluminous?

**Fluminous** is a Scala-based framework designed to build stateless workflow routes wrapped into functions.
The resulting functions are compositions of multiple chained function calls where each inner call stands for a specific step of a workflow.
So in a nutshell each step of the workflow is represented by some function that implements a general interface.

See the bird's eye view below:

_<insert bird's eye diagram>_

In **Fluminous** we operate with the following abstractions:
1. Services;
1. Types;
1. Transformation Matrices;
1. Paths;
1. Context;
1. Variables;
1. Conditions;
1. Functions;
1. JSON-based DSL;

Let's take a closer look at each abstraction from the list.

### Services
At the first step, you should define a set of functions that will be used in a workflow.
Service is nothing more than a class that implements a specific interface and describes some kind of transformation:

_<insert service diagram here>_

Service should take some **Type** as an input argument and also return some **Type** as an output. Since Service is a normal Scala class it is able to implement any possible logic: mappings, calculations, or side-effects.

### Types
Type is an abstraction that provides a description of entities that are flowing along the workflow.
You can take Types as descriptions of entities. Type is a basic thing that provides runtime type safety in Fluminous.

### Transformation Matrices
We use transformation matrices to check whether the **Path** defined in **Json DSL** can reach their ends and all transformations between given types are available.