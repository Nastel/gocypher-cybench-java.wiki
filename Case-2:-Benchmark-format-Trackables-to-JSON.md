# Case 2: Benchmark format Trackables to JSON

## API 

Benchmarked framework TNT4J (which is available in https://github.com/Nastel/TNT4J). TNT4J is about tracking and tracing applications, activities, transactions, behavior and performance via an easy to use API that behaves much like a logging framework.

## Benchmark Case

TNT4J is constantly updated by adding new functions and improving new ones. In this case we will benchmark TNT4J Trackables data model format to JSON between TNT4J version 2.4 and TNTJ4 version 2.15. The case itself is very simple, TNT4J has different types of messages (Activity, Event and Snapshot) which before delivery to any destination are formatted into JSON and then sent. The problem in TNT4J version 2.4 there was memory usage and performance issues detected in production environment, so functionality was improved in order to resolve found issues. In our case we will benchmark both versions in order to be sure that improvements works and that problems were resolved.

## Benchmark implementation

Benchmark implementation is based on JMH framework. Benchmark launch, results aggregation,  storing and comparison is based on CyBench tools. For both version of TNT4J benchmark code is the same. During the benchmark setup phase each of Trackable  (Activity, Event, Snapshot) data model object is instantiated which as much properties as it is possible that the object size is bigger (so we will add more than 100 properties to each object).  During benchmark execution phase these 3 objects are continuously converted to JSON by call appropriate formatting functions implemented by TNT4J framework and such conversion throughput is measured.

Benchmark settings:
* 1 JVM (JAVA 1.8) for benchmark execution
* 1 Thread
* There are made 2 iterations which 5 seconds continuously calls write to file method
* TNT4J 2.4 Trackable format to JSON with memory and performance issues
* TNT4J 2.15 Trackable format to JSON with updated implementation that fixed issues

See code snippet below (benchmark implementation):

```java
import com.gocypher.cybench.core.annotation.BenchmarkMetaData;
import com.gocypher.cybench.core.annotation.BenchmarkTag;
import com.jkoolcloud.tnt4j.config.ConfigFactory;
import com.jkoolcloud.tnt4j.config.DefaultConfigFactory;
import com.jkoolcloud.tnt4j.core.OpLevel;
import com.jkoolcloud.tnt4j.core.Property;
import com.jkoolcloud.tnt4j.core.Snapshot;
import com.jkoolcloud.tnt4j.tracker.DefaultTrackerFactory;
import com.jkoolcloud.tnt4j.tracker.Tracker;
import com.jkoolcloud.tnt4j.tracker.TrackingActivity;
import com.jkoolcloud.tnt4j.tracker.TrackingEvent;
import com.jkoolcloud.tnt4j.format.JSONFormatter;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Fork(1)
@Threads(1)
@Measurement(iterations = 2, time = 5, timeUnit = TimeUnit.SECONDS)
@Warmup(iterations = 1, time = 1, timeUnit = TimeUnit.SECONDS)
public class JSONFormatterBenchmarks {

	private Snapshot snapshot ;
	private TrackingEvent event ;
	private TrackingActivity activity ;
	private  JSONFormatter formatter;
	
	
    @Setup(Level.Trial)
    public void setUp() {
    	ConfigFactory configFactory = DefaultConfigFactory.getInstance();
    	Tracker tracker = new DefaultTrackerFactory()
    	         .getInstance(configFactory.getConfig(getClass().getName()).build());
    	this.snapshot = this.createSnapshot(tracker) ;
    	this.event = this.createEvent(tracker) ;
    	this.activity = this.createActivity(tracker) ;
    	this.formatter = new JSONFormatter();
    }

    @Benchmark
    @BenchmarkTag(tag = "00a2a65f-ce96-4862-9689-1500ebed1302")
    public void formatBenchmark(Blackhole bh) {
   	 String snaphotString = this.formatter.format(this.snapshot);
   	 String eventString= this.formatter.format(this.event);
   	 String activityString = this.formatter.format(this.activity);
   	 
   	 bh.consume(snaphotString);
   	 bh.consume(eventString);
   	 bh.consume(activityString);
    }

    @TearDown(Level.Trial)
    public void cleanUp() {
    	
    }
    private Snapshot createSnapshot (Tracker tracker){
    	Snapshot snapshot = tracker.newSnapshot("Demo Snapshot for benchmarks");
    	snapshot.setCorrelator(UUID.randomUUID().toString());
    	snapshot.setTrackingId(UUID.randomUUID().toString());
    	snapshot.setTTL(150000);
    	for (int i = 0; i < 100; i++){
    		snapshot.add("sn_key"+i, "sn_value-"+i);
    	}
    	return snapshot;
    }
    private TrackingEvent createEvent (Tracker tracker){
    	TrackingEvent event  = tracker.newEvent(OpLevel.INFO, "Test Event", "123456789", "Event Message");
    	event.setCharset("UTF-8");
    	event.setCorrelator(UUID.randomUUID().toString());
    	event.setEncoding("CP1257");    
    	event.setMessage("message body for benchmarking".getBytes());
    	event.setMimeType("text/plain");
    	event.setMessageAge(15000);
    	event.setSignature("custom signature");
    	event.setTag("tnt4j");
    	event.setTrackingId(UUID.randomUUID().toString());
    	event.setTTL(150000);
    	
    	for (int i = 0; i < 100; i++){
    		event.getOperation().addProperty(new Property("event_key"+i, "event_value"+i));
    	}
    
    	return event ;
    }
    private TrackingActivity createActivity (Tracker tracker){
    	TrackingActivity activity = tracker.newActivity(OpLevel.INFO, "Test Activity");
    	activity.setCorrelator(UUID.randomUUID().toString());
    	activity.setException("Some error message.");    	
    	activity.setName("Demo activity for benchmark");
    	activity.setPID(100);
    	activity.setReasonCode(1);
    	activity.setSignature("custom signature");
    	activity.setTID(10000000L);
    	activity.setTrackingId(UUID.randomUUID().toString());
    	activity.setTTL(1500000);
    	activity.setUser("benchmarker");
    	
    	for (int i = 0; i < 100; i++){
    		activity.addProperty(new Property("activity_key"+i, "activity_value"+i));
    	}
    	return activity ;
    }
}
```

## Benchmark results

Now let’s compare benchmark results for both TNT4J versions, see table below:

| TNT4J Version | Throughput score | Units | Garbage Collector calls count | Garbage Collector time | Garbage Collector allocation rate |
| ------------- | -------------: | -----: | -----: | -----:| -----: |
| **2.4** | 1,571.66 | ops/s | 164 | 106 ms | 2,926.69 MB/s |
| **2.15** | 3,237.58 | ops/s | 160 | 117 ms | 1,859.15 MB/s |

So according to benchmark results it is visible that after “JSON formatter” implementation improvements its throughput increased twice and also GC allocation rate also slowed down. 

For more detailed analysis benchmarks are available in CyBench Web application https://app.cybench.io/cybench/benchmark/view/00a2a65f-ce96-4862-9689-1500ebed1302?tagType=benchmarkTag
               
## Conclusion

In this case we saw how benchmark helped to measure the code performance and ensure that improvements really work and that the code which is supposed to be better is really better.