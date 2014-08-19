# Implementing an Analysis
The implementation of an analysis is divided into its configuration and its execution.

## Configuring an Analysis
When writing an own analysis, i.e., a set of connected stages, you should inherit from `Configuration` to save you some work.
A configuration creates and connects the stages you want to execute.

Consider the following example configuration `RecordReaderConfiguration`. It represents a configuration for an analysis that reads monitoring records from a directory and collects them in a list.

The `buildConfiguration()` method builds a producer stage and adds it to the corresponding `Configuration`'s stage list (here: by using the `finiteProducerStages` list). A description of the available stage lists can be found in the code as JavaDoc.

**It is important to choose the right stage list. Otherwise the analysis does not terminate as expected.**

In the example, two stages are created and connected, namely an instance of `Dir2RecordsFilter` and `CollectorSink`. There are a few pipe implementation that you can use to connect stages. However, there is always exactly one optimal implementation for each concrete case. Here, we use the `SingleElementPipe` implementation. For more information about the different pipe implementations, refer to [Pipe Implementations](pipe-implementations).

```java
public class RecordReaderConfiguration extends Configuration {

	private final List<IMonitoringRecord> elementCollection = new LinkedList<IMonitoringRecord>();

	public void buildConfiguration() {
		StageWithPort producerPipeline = this.buildProducerPipeline();
		this.getFiniteProducerStages().add(producerPipeline);
	}

	private StageWithPort buildProducerPipeline() {
		ClassNameRegistryRepository classNameRegistryRepository = new ClassNameRegistryRepository();
		// create stages
		Dir2RecordsFilter dir2RecordsFilter = new Dir2RecordsFilter(classNameRegistryRepository);
		CollectorSink<IMonitoringRecord> collector = new CollectorSink<IMonitoringRecord>(this.elementCollection);
		// connect stages
		SingleElementPipe.connect(dir2RecordsFilter.getOutputPort(), collector.getInputPort());
		// fill first stage
		dir2RecordsFilter.getInputPort().setPipe(new SpScPipe<File>(1));
		dir2RecordsFilter.getInputPort().getPipe().add(new File("src/test/data/bookstore-logs"));

		return dir2RecordsFilter;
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
	configuration.buildConfiguration();

	final Analysis analysis = new Analysis(configuration);
	analysis.init();
	analysis.start();
```