# Getting Started
TODO

## Writing a stage/filter
When writing an own stage, you should know a few abstract classes that could save you some work.

If you want to write a stage that always needs to consume elements from its input ports to make progress, inherit from `ConsumerStage`.
In this way, you get a stage with a pre-initialized consumer semantics.
Moreover, you can access a default input port named `inputPort`.
Example consumer stages are `Counter`, `Cache`, and `Delay`.

If you want to write a stage that does not need to have any input ports, inherit from `ProducerStage`.
In this way, you get a stage with a pre-initialized producer semantics.
Moreover, you can access a default output port named `outputPort`.
Example producer stages are `Clock` and `TCPReader`.

If you want to write a stage that should have neither a pre-initialized semantics nor any default input and output ports, inherit from `AbstractStage`.
An example stage is the `Merger`.

TODO

## Writing an analysis
TODO