### Ready-to-use Stages
| picture | stage | ports | class | description |
| --- | --- | --- | --- | --- |
| TODO   | Distributor | 1:n | teetime.stage.basic.distributor.Distributor | TODO |
| TODO   | Merger | n:1 | teetime.stage.basic.merger.Merger | TODO |
| | | | |
| TODO   | InitialElementProducer | 0:1<T> | teetime.stage.InitialElementProducer<T> | TODO |
| TODO   | CollectorSink | 1<T>:0 | teetime.stage.CollectorSink<T> | TODO |



### Abstract Stages for Development
| picture | stage | ports | class | description |
| --- | --- | --- | --- | --- |
| TODO   | transformation | 1<I>:1<O> | teetime.stage.basic.AbstractTransformation<I, O> | TODO |
| TODO   | filter | 1<E>:1<E> | teetime.stage.basic.AbstractFilter<E> | TODO |
|  |  |  |  |  |
| TODO   | consumer | 1<I>:? | teetime.framework.AbstractConsumerStage<I> | TODO |
| TODO   | producer | 0:1<O> | teetime.framework.AbstractProducerStage<O> | TODO |
| TODO   | abstract stage | ?:? | teetime.framework.AbstractStage | TODO |
| TODO   | composite stage | ?:? | teetime.framework.AbstractCompositeStage | TODO |