# Writing your own Pipe

If the pipe implementations we provide (see [available pipe implementations](pipe-implementations)) do not suit your requirements, you can implement one by your own.

You only need to implement a pipe and a corresponding pipe factory.

## Implementing a Pipe
A pipe must conform to the interface `IPipe` that defines methods for handling two distinct entities: elements and signals.
> An **element** is the entity that is consumed and processed from one stage and sent to another stage.

> A **signal** is triggered from the first stage in the analysis and passed through all other ones.
> For example, when starting an analysis, a *start signal* is triggered so that each stage can initialize itself before beginning to consume input and to produce output elements.
To save you some work, we provide an `AbstractPipe` that already implements a few methods.

Below, we sketch the implementation of `SingleElementPipe` that can store one single element at a time.
It extends `AbstractPipe` and provides the implementation to add and remove one element.
Moreover, it offers an implementation to react on signals.

```java
public class SingleElementPipe<T> extends AbstractPipe<T> {

	private T element;

	@Override
	public void connectPorts(final OutputPort<T> sourcePort, final InputPort<T> targetPort) {
		sourcePort.setPipe(this);
		targetPort.setPipe(this);
		sourcePort.setCachedTargetStage(targetPort.getOwningStage());
	}

	@Override
	public boolean add(final T element) {
		this.element = element;
		return true;
	}

	@Override
	public T removeLast() {
		T temp = this.element;
		this.element = null;
		return temp;
	}

	@Override
	public boolean isEmpty() {
		return this.element == null;
	}

	@Override
	public T readLast() {
		return this.element;
	}

	@Override
	public int size() {
		return (this.element == null) ? 0 : 1;
	}

	@Override
	public void setSignal(final Signal signal) {
		if (this.getTargetPort() != null) {
			this.getTargetPort().getOwningStage().onSignal(signal, this.getTargetPort());
		}
	}

}
```

## Implementing a Pipe Factory
A pipe factory needs to conform to the interface `IPipeFactory`.
It represents a description of 
- how to create a particular pipe implementation and of 
- when to use it, i.e, in which situations.
Below, we show an example pipe factory for the `SpScPipe`.

```java
public class SpScPipeFactory implements IPipeFactory {

	@Override
	public IPipe create(final int capacity) {
		return new SpScPipe(capacity);
	}

	@Override
	public ThreadCommunication getThreadCommunication() {
		return ThreadCommunication.INTER;
	}

	@Override
	public PipeOrdering getOrdering() {
		return PipeOrdering.QUEUE_BASED;
	}

	@Override
	public boolean isGrowable() {
		return false;
	}
}
```

If you have written a new pipe factory, you **need to register** it to the framework.
Create a new file called `pipe-factories.conf`, add it to the classpath, and insert a new line with the pipe factory's fully qualified name.
An example `pipe-factories.conf` is shown below.
```
teetime.variant.methodcallWithPorts.framework.core.pipe.SingleElementPipeFactory
teetime.variant.methodcallWithPorts.framework.core.pipe.OrderedGrowableArrayPipeFactory
teetime.variant.methodcallWithPorts.framework.core.pipe.UnorderedGrowablePipeFactory
teetime.variant.methodcallWithPorts.framework.core.pipe.SpScPipeFactory
```

Thus, a pipe factory encapsulates the direct invocation of the pipes' constructors.
In this way, the framework user only needs to define the requirements on the pipe he or she wants to create.