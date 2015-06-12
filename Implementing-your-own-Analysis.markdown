# Implementing an Analysis
The implementation of an analysis is divided into its configuration and its execution.

## Configuring an Analysis
When writing an own analysis, i.e., a set of connected stages, you should inherit from `AnalysisConfiguration` to save you some work.
A configuration creates and connects the stages you want to execute.

Consider the following example configuration `RecordReaderConfiguration`. It represents a configuration for an analysis that reads monitoring records from a directory and collects them in a list.
The `buildConfiguration()` method builds a producer stage and adds it as thread.
The invoked `buildProducerPipeline()` creates three stages, namely an instance of `InitialElementProducer`, `Dir2RecordsFilter` and `CollectorSink`. 

We then uses the method `connectIntraThreads` to connect the stages' ports with each other.
This method only connects two stages running in the same thread.
If you need to connect two stages that are executed by two different threads, use one of the other "connect*" methods available.

(*Note*: We plan to abstract from specifing intra-thread and inter-thread connection in the release version 1.2 - status: June 2015)

```java
public class RecordReaderConfiguration extends AnalysisConfiguration {

	private final List<IMonitoringRecord> elementCollection = new LinkedList<IMonitoringRecord>();

	public RecordReaderConfiguration() {
		this.buildConfiguration();
	}

	private void buildConfiguration() {
		final Stage producerPipeline = this.buildProducerPipeline();
		addThreadableStage(producerPipeline);
	}

	private Stage buildProducerPipeline() {
		ClassNameRegistryRepository classNameRegistryRepository = new ClassNameRegistryRepository();
		File logDir = new File("src/test/data/bookstore-logs");
		// create stages
		InitialElementProducer<File> initialElementProducer = new InitialElementProducer<File>(logDir);
		Dir2RecordsFilter dir2RecordsFilter = new Dir2RecordsFilter(classNameRegistryRepository);
		CollectorSink<IMonitoringRecord> collector = new CollectorSink<IMonitoringRecord>(this.elementCollection);

		// connect stages
		connectIntraThreads(initialElementProducer.getOutputPort(), dir2RecordsFilter.getInputPort());
		connectIntraThreads(dir2RecordsFilter.getOutputPort(), collector.getInputPort());

		return initialElementProducer;
	}

	public List<IMonitoringRecord> getElementCollection() {
		return this.elementCollection;
	}

}
```



## Executing an Analysis
The following snippet shows the default code for creating and executing an own analysis:

```java
	Configuration configuration = ... // e.g., new RecordReaderConfiguration();

	final Analysis analysis = new Analysis(configuration);
        try {
	  analysis.executeBlocking();
        } catch(AnalysisException e) {
          // Collection<Pair<Thread, Throwable>> exceptions = e.getThrownExceptions()
        }
```

The `executeBlocking` method of an `Analysis` starts the analysis and waits for it to finish successfully. Otherwise the method throws an exception containing a non-empty list. This list in turn contains all thrown exceptions of each thread that lead to the prematured termination.