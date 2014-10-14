# Implementing an Analysis
The implementation of an analysis is divided into its configuration and its execution.

## Configuring an Analysis
When writing an own analysis, i.e., a set of connected stages, you should inherit from `AnalysisConfiguration` to save you some work.
A configuration creates and connects the stages you want to execute.

Consider the following example configuration `RecordReaderConfiguration`. It represents a configuration for an analysis that reads monitoring records from a directory and collects them in a list.

The `buildConfiguration()` method builds a producer stage and adds it to the corresponding `AnalysisConfiguration`'s stage list (here: by using the `finiteProducerStages` list). A description of the available stage lists can be found in the code as JavaDoc.

**It is important to choose the right stage list. Otherwise the analysis does not terminate as expected.**

(*Note*: We are currently investigating how to abstract from this technical issue -  status: October 2014)

In the example, we create three stages, namely an instance of `InitialElementProducer`, `Dir2RecordsFilter` and `CollectorSink`. 

We then use the `PipeFactoryRegistry` singleton instance from `AnalysisConfiguration` to connect the stages' ports with each other. 
It chooses the best matching pipe implementation available for the requirements we pass to its `create` method.

(*Note*: We plan to abstract from specifing the requirements in the release version 1.1 -  status: October 2014)

Here, we require that both pipes should be used only within the same thread (`INTRA`), may have an arbitrary sort behavior (`ARBITRARY`), need not to be dynamically growable in size, and should have an initial size of 1.

```java
public class RecordReaderConfiguration extends AnalysisConfiguration {

	private final List<IMonitoringRecord> elementCollection = new LinkedList<IMonitoringRecord>();

	public RecordReaderConfiguration() {
		this.buildConfiguration();
	}

	private void buildConfiguration() {
		HeadStage producerPipeline = this.buildProducerPipeline();
		this.getFiniteProducerStages().add(producerPipeline);
	}

	private HeadStage buildProducerPipeline() {
		ClassNameRegistryRepository classNameRegistryRepository = new ClassNameRegistryRepository();
		File logDir = new File("src/test/data/bookstore-logs");
		// create stages
		InitialElementProducer<File> initialElementProducer = new InitialElementProducer<File>(logDir);
		Dir2RecordsFilter dir2RecordsFilter = new Dir2RecordsFilter(classNameRegistryRepository);
		CollectorSink<IMonitoringRecord> collector = new CollectorSink<IMonitoringRecord>(this.elementCollection);

		// connect stages
		PIPE_FACTORY_REGISTRY.getPipeFactory(ThreadCommunication.INTRA, PipeOrdering.ARBITRARY, false)
				.create(initialElementProducer.getOutputPort(), dir2RecordsFilter.getInputPort());

		PIPE_FACTORY_REGISTRY.getPipeFactory(ThreadCommunication.INTRA, PipeOrdering.ARBITRARY, false)
				.create(dir2RecordsFilter.getOutputPort(), collector.getInputPort());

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
	analysis.init();
	Collection<Pair<Thread, Throwable>> exceptions = analysis.start();
	// exceptions.size() != 0 if an exception occurs
```
The `start` method of an `Analysis` returns an empty list if the analysis has finished successfully. Otherwise it returns a non-empty list containing the thrown exception of each thread that has terminated unexpectedly.