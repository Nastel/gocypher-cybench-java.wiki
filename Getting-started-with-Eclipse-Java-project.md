Welcome to the gocypher-cybench-java wiki!


# Quick start with Eclipse JAVA Project

## Prerequisite's
Must download and install:
* JDK (**version 1.8 or above**).
* Eclipse (for JAVA, JEE developers) **version 2020-09 or above**.
* CyBench Eclipse plugin via https://github.com/K2NIO/gocypher-cybench-eclipse/releases (must restart Eclipse after plugin installation).

## Create a Java project and benchmark your code

* Open Eclipse and switch it to new empty workspace
* Create an new Java Project and name it "_Benchmarks Demo_" (double check that it uses JAVA 1.8 or above).
* Right click mouse on the project name in the "Project Explorer" and select "_Add CyBench Nature_" in the context menu.

### Create a Java class which contains any implementation and generate benchmark stubs for it

* Right click mouse button on the project and select "_New_" -> "_Class_"
* Enter package name: `com.benchmarks.demo`
* Enter class name: `StringUtils `
* Create a public method which concatenates two strings

```java	
public static String concatStrings (String s1, String s2){
	return s1.concat(s2);
}
```
* Right mouse click on "_StringUtils.java_" file in the "Project Explorer" and select "_CyBench Generate_" in the context menu.
* Select method "_concatStrings_" in the dialog and click "_OK_"
* Benchmark stub class (`StringUtilsBenchmarks`) for implementation class `StringUtils` will be generated in the benchmarks source folder _"src-benchmarks"_ and the same package as code class.
	* all CyBench generated benchmark stub classes has prefix "_Benchmarks_";
	* all CyBench generated benchmark stub methods has prefix "_Benchmark_";
	* benchmark stub class and methods also contains possible annotations for benchmark settings and metadata.	
* Open class `StringUtilsBenchmarks` located in "_src-benchmarks_" folder.
* Update method `concatStringsBenchmark` implementation by adding rows which calls our source code

```java
    String s = StringUtils.concatStrings("Demo", "Benchmark") ;
    bh.consume(s);
```

### Launch the benchmark and measure String concatenation performance

* Right click mouse button on the benchmark implementation class file "_StringUtilsBenchmarks.java_" in the "_Project Explorer_" 
* Select "_Run As_" -> "_Run on Cybench_" in the context menu
* The benchmark will start, see _Console view_
* Once benchmark execution will finish then report will be generated and displayed in "_CyBench Report Viewer_" window at the bottom of the window.
* Score usually represents number of operations per second so in our case number for strings concatenations per second.
* All workspace reports can be explored using "_CyBench Explorer_" view which can be opened via _Eclipse menu -> Window -> Show View -> Other -> CyBench tools -> CyBench Explorer_ 
* CyBench report is stored in JSON format in folder _"reports"_ which is located under root folder of project.

### Here is what the whole thing will look like

Implementation class (file _"StringUtils.java"_ located in the folder _"src"_):

```java

package com.benchmarks.demo;

public class StringUtils {
	
	public static String concatStrings (String s1, String s2){
		return s1.concat(s2) ;
	}
}

```
Benchmark class (file _"StringUtils.java"_ located in the folder _"src-benchmarks"_):

```java

package com.benchmarks.demo;

import java.util.concurrent.TimeUnit;
import org.openjdk.jmh.annotations.Benchmark;
import org.openjdk.jmh.annotations.BenchmarkMode;
import org.openjdk.jmh.annotations.Fork;
import org.openjdk.jmh.annotations.Level;
import org.openjdk.jmh.annotations.Measurement;
import org.openjdk.jmh.annotations.Mode;
import org.openjdk.jmh.annotations.OutputTimeUnit;
import org.openjdk.jmh.annotations.Scope;
import org.openjdk.jmh.annotations.Setup;
import org.openjdk.jmh.annotations.State;
import org.openjdk.jmh.annotations.TearDown;
import org.openjdk.jmh.annotations.Threads;
import org.openjdk.jmh.annotations.Warmup;
import org.openjdk.jmh.infra.Blackhole;

@State(Scope.Benchmark)
public class StringUtilsBenchmarks {
	

    @Setup(Level.Trial)
    public void setUp() {
        
    }

    @Setup(Level.Iteration)
    public void setUpIteration() {
        
    }

    @Benchmark
    @BenchmarkMode(Mode.Throughput)
    @OutputTimeUnit(TimeUnit.SECONDS)
    @Fork(1)
    @Threads(1)
    @Measurement(iterations = 2, time = 5, timeUnit = TimeUnit.SECONDS)
    @Warmup(iterations = 1, time = 5, timeUnit = TimeUnit.SECONDS)
    public void concatStringsBenchmark(Blackhole bh) {
        String s = StringUtils.concatStrings("Demo", "Benchmark") ;
        bh.consume(s);
    }

    @TearDown(Level.Trial)
    public void cleanUp() {
        
    }

    @TearDown(Level.Iteration)
    public void cleanUpIteration() {
        
    }

}

```
