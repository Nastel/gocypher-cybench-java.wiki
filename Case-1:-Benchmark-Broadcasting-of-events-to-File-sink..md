# Case 1: Benchmark Broadcasting of events to File sink.

## API 

Benchmarked framework TNT4J (which is available in https://github.com/Nastel/TNT4J). TNT4J is about tracking and tracing applications, activities, transactions, behavior and performance via an easy to use API that behaves much like a logging framework.

## Benchmark Case

TNT4J is constantly updated by adding new functions and improving new ones. There is capability which allows to broadcast events (messages) to various destinations using multiple sinks. For benchmark we will take function which broadcasts and stores events (messages) to multiple files in the file system. In the TNT4J version 2.13 event delivery to multiple destinations (or storing to file system) was serial, since TNT4J 2.15 this functionality was updated to support parallel delivery.
So, using CyBench tools we will benchmark both TNT4J versions in order to see if code updates are really better and does not make harm to the performance or JVM.


## Benchmark implementation

Benchmark implementation is based on JMH framework. Benchmark launch, results aggregation,  storing and comparison is based on CyBench tools. For both version of TNT4J benchmark code is the same, we create one object of class responsible for storing events (messages) and configure stream events to several files (in our case 5) in the file system and call storing methods in the benchmark method in order to measure writing throughput. So we open the stream to 5 files once during setup phase, then during benchmark execution phase continuously call log and write methods and during tear down phase we close open resources. 

Benchmark settings:
* 1 JVM (JAVA 1.8) for benchmark execution
* 1 Thread
* JVM Heap settings 4GB Xmx and Xms
* There are made 2 iterations which 5 seconds continuously calls write to file method
* TNT4J 2.13 Event implementation stores message in a serial way (single threaded)
* TNT4J 2.15 Event implementation stores message in a parallel way (multi threaded threaded)

See code snippet below (benchmark implementation):

```java
import com.gocypher.cybench.core.annotation.BenchmarkMetaData;
import com.jkoolcloud.tnt4j.core.OpLevel;
import com.jkoolcloud.tnt4j.sink.EventSink;
import com.gocypher.cybench.core.annotation.BenchmarkTag;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Fork(1)
@Threads(1)
@Measurement(iterations = 2, time = 5, timeUnit = TimeUnit.SECONDS)
@Warmup(iterations = 1, time = 1, timeUnit = TimeUnit.SECONDS)
public class BroadcastingEventSinkFactoryBenchmarks {

	private Map<String, Object> cfg ;
	private String message = "Write text, Write text, Write text, Write text, Write text, Write text, Write text, Write text" ;
	private EventSink bces  ;
	
	@Setup (Level.Trial)
	public void setUp (){
		try {
			cfg = new HashMap<>() ;
			int sCount = 5;
			for (int i = 0; i < sCount; i++) {							
				//Sink to file system				
				cfg.put("EventSinkFactory." + i, "com.jkoolcloud.tnt4j.sink.impl.FileEventSinkFactory");
				cfg.put("EventSinkFactory." + i + ".FileName", "c:/development/tnt4j-benchmarks-2_13-ws/TNT4J/logs/activity_sink" + (i + 1) + ".log");

			}
			BroadcastingEventSinkFactory bf = new BroadcastingEventSinkFactory();
			bf.setConfiguration(cfg);
			bces = bf.getEventSink("Broadcasting test sink") ;
			bces.open();
		}catch (Exception e){
			e.printStackTrace();
			System.err.println("Error on write "+e.getMessage());
		}
		
	}
	@Benchmark
	@BenchmarkTag(tag = "ccab7585-1836-4c99-a81a-9e074d2f824d")
	public void broadcastEvents(Blackhole bh) {
		try {
			bces.log(OpLevel.WARNING, "Log WARN text");
			bces.write(message);
		}catch (Exception e){
			e.printStackTrace();
			System.err.println("Error on write "+e.getMessage());
		}
	}
	@TearDown (Level.Trial)
	public void tearDown (){
		try{
			bces.close();
		}catch (Exception e){
			System.err.println("Error on write "+e.getMessage());
		}
	}
}

```
## Benchmark results

Now let’s compare benchmark results for both TNT4J versions, see table below:

| TNT4J Version | Throughput score | Units | Garbage Collector calls count | Garbage Collector time | Threads started count |
| ------------- | -------------: | ----- | -----:| -----: | -----: |
| **2.13** | 12,025.25 | ops/s | 2 | 2 ms | 13 |
| **2.15** | 1,183.30  | ops/s | 1184 | 459 ms | 138,053 |

So according to benchmark results it is visible that events storing improvement has 10 times smaller performance than the previous implementation. Small throughput was caused by too many threads opened during code execution i.e. for each message a new thread is opened and at least with the file system this does not work as expected. 

More detailed analysis (more thread, GC and other attributes) of these benchmarks are available in CyBench Web application https://app.cybench.io/cybench/benchmark/view/ccab7585-1836-4c99-a81a-9e074d2f824d?tagType=benchmarkTag

## Conclusion

In this case we saw how benchmark of performance critical API parts helped to detect significant performance reduction for the code which supposed to be better and work faster.