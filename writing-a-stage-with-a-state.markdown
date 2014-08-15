# Writing a Stage with a State
Although a stage should be stateless if possible, it sometimes needs to have a state.

## What is a State?
Consider the example stage `Counter` below that counts the elements running from its input port to its output port.
In such a situation, the stage needs to hold data across several executions.
Here, the `Counter` holds a counter variable.

## How to Define a State?
A state is represented by one or more class attributes and corresponding getter and setter methods within the stage.

**Note** Each state attribute must be implemented in a thread-safe way.

TODO add code of the `Counter` stage