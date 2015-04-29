Running your own analysis can lead to errors or unwanted behavior.
In those cases, which need to throw an exception, TeeTime provides a reliable mechanism to handle such exceptions.
Following article explains how to make use of this mechanisms and how to extend it with own handlers.

## Exception throwing

If you need to throw an exception from your own stage, you can simply throw a RuntimeException or one of its subclasses. This exception will be forwarded to a listener, which decides on further procedures.

## The Exception Listener

Once thrown, the exception will be examined by a listener. This listener can examine the exception and decide whether or not the analysis should continue.

To explain how this works, we take a look at the already provided LoggingExceptionListener:

```Java
class LoggingExceptionListener extends AbstractExceptionListener {

	@Override
	public FurtherExecution onStageException(final Exception e, final Stage throwingStage) {
		logger.warn("Exception occurred in " + throwingStage.getId(), e);
		return FurtherExecution.CONTINUE;
	}

}
```