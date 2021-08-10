## What is Fluminous?

**Fluminous** is a Scala-based framework designed to build stateless workflow routes wrapped into functions. The term 'stateless' here means that no state connected to the workflow is subjected to be mandatory persisted. However, it is also possible to persist your intermediate data by implementing the persisting layer in **Services**.
The resulting functions are compositions of multiple chained function calls where each inner call stands for a specific step of a workflow.
So in a nutshell each step of the workflow is represented by some function that implements a general interface.

See the bird's eye view below:

![Bird's Eye View](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/birds%20eye%20view.png?raw=true)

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

### Basic usage flow
1. Create specific **Services** and **Types**;
1. Fill the **Context** with the data from the above step;
1. Create a **Json-based DSL** description of a target workflow;
1. Run the resulting workflow as a function;

### Services
At the first step, you should define a set of functions that will be used in a workflow.
Service is nothing more than a class that implements a specific interface and describes some kind of transformation:

![Fluminous service](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/service.png?raw=true)

Service should take some **Type** as an input argument and also return some **Type** as an output. Since Service is a normal Scala class it is able to implement any possible logic: mappings, calculations, or side-effects.

### Types
Type is an abstraction that provides a description of entities that are flowing along the workflow.
You can perceive **Types** as descriptions of entities. Type is a basic thing that provides runtime type safety in Fluminous.

### Transformation Matrices
We use transformation matrices to check whether the **Path** defined in **Json DSL** can reach their final stages and all transformations between given types are available.
Rows and columns represent registered **Types**. Intersection cells contain information about **Services** that implement needed transformations between given types.

![Transformation Matrix](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/transformation%20matrix.png?raw=true)

### Paths
The **Path** is a concrete way through the transformations described at Transformation Matrix. Paths themselves are describing using a Json-based DSL.

### Context
The **Context** is a kind of container that stores all intermediate **Variables**, **Types**, **Conditions**, and **Transformation Matrices**.
Each step of a workflow may produce a result that is subjected to be saved in a context as a **Variable**. You are able to reference **Variables** using them as inputs for any stage of the **Path**.

![Context](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/context.png?raw=true)

### Variables
A **Variable** is a result of any workflow stage that is generally stored at the **Context**. Any **Variable** can be used as an input for any downstream stages of a **Path**.

### Conditions
A **Condition** is a piece of logic that acts as a router evaluating which branch of the path should be executed depending on its result.

### Functions
A **Function **is an abstract wrapper above **Service** that receives Request as an input and returns Scala Future as an output. It is supposed that functions are chaining together into ArchFunction in accordance with a given **Path** to serve a resulting workflow.

![Function Chaining](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/function%20chaining.png?raw=true)

### Json-based DSL
Is a description of a **Path** created according to Json specification.

## Runtimes
**Fluminous** produces a set of **Services** and a chained workflow functions itself as an output artifact. Frankly speaking, this artifact is a set of Scala classes. The resulting workflow function can be integrated into almost any environment that allows to invoke functions in an asynchronous manner:
1. The _Async Function_ call for Apache Flink;
1. The _mapAsync_ call for Akka Streams;
1. and so on.

## Message Delivery Guarantees
Mostly depends on a given runtime and data sources and sinks. For instance, in the case of using Apache Kafka as a source and Akka Streams as a target runtime, you can achieve an at-least-once message delivery semantics.

## Simple Use Case
Assume you have an Apache Kafka source that is consuming by an Akka Streams graph. After each event is read from Kafka you passing it into a _mapAsync_ stage calling some **Fluminous** workflow function.
The workflow consists of several stages that end up with a probably time-consuming async call to an external system via Kafka. Assume that we don't need a full workflow entity to be sent as a request, making only a partial external request that contains a small subset of the initial entity:

Assume, we do not want to wait for the long-running call. In that case, we can split the workflow into several ones by persisting the 'big' entity at **Service B**, enriching it with some correlation id.
The first **Fluminous** workflow ends up here with an external call being initiated. **Service C** should return a kind of 'Success' response immediately acting in the fire-and-forget manner:

![Before](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/long%20runing%20call%20before.png?raw=true)

A second Fluminous workflow should be deployed in a separate Akka Streams graph consuming responses from a topic connected to our long-running request from the step above. After an event is consumed from the response topic the next Akka Streams step should retrieve a main context from the presistent storage using correlation id and proceed the input to the second Fluminous workflow:

![After](https://github.com/NeoflexConsulting/fluminous/blob/main/adoc/image/long%20running%20call%20after.png?raw=true)
