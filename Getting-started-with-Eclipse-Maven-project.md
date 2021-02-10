# Quick start with Eclipse Maven Project

## Prerequisite's
Must download and install:
* JDK (**version 1.8 or above**).
* Eclipse (for JAVA, JEE developers) **version 2020-09 or above**.
* CyBench Eclipse plugin via https://github.com/K2NIO/gocypher-cybench-eclipse/releases (must restart Eclipse after plugin installation).

## Create Maven project and benchmark your code

Open Eclipse and switch it to new empty workspace.

### Create a new Maven project (without archetype selection)

* Select menu _File -> New -> Other_
* Expand _Maven_ -> select _Maven project_
* Select checkbox _"Create a simple project (skip archetype selection)"_ in the dialog window and click button _"Next"_.
* Enter project attributes:
	* Group id: `com.benchmark.core`
	* Artifact id: `demo-benchmark`
	* Name: `Maven Benchmark Demo`
	* Other fields leave default
	* Click button _"Finish"_ .
* The Eclipse will generate all required Maven JAVA project artifacts (folders, packages, files).
* Using project explorer navigate to newly created project and open file `pom.xml`
* Using tabs (at the bottom of the main window) navigate to section _"pom.xml"_. This will open raw XML content.
* Configure project to use JAVA 1.8 (or above) by adding these lines just above project close tag  (`</project>`):
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.8.0</version>
            <configuration>
                <compilerVersion>1.8</compilerVersion>
                <source>1.8</source>
                <target>1.8</target>
            </configuration>
        </plugin>
    </plugins>
</build>
```
and save the file.
* Right click mouse button on the project _"demo-benchmark"_, in the context menu select _"Maven -> Update Project"_.
* Verify that project _"demo-benchmark"_ is checked in the dialog window and click button _"OK"_.
* This will apply JAVA compiler settings which we added to the _"pom.xml"_ file.

### Add CyBench Nature

* Right click mouse on the project "_demo-benchmark_" in the "Project Explorer" and select "Add CyBench Nature" in the context menu.
* This action will update:
	* project dependencies (see _"pom.xml"_ file, inside tags `<dependencies>`")
	* annotation processors
	* creates sub folder for pre compiled code in _"target"_ directory.

### Create Java class which contains any implementation

* Right click mouse on the project "_demo-benchmark_" in the "Project Explorer" and select _"New" -> "Class"_
* Enter package name: `com.benchmarks.demo`
* Enter class name: `StringUtils`
* Create a public method which concatenates two strings

```java	
	public static String concatStrings (String s1, String s2){
		return s1.concat(s2);
	}
```

### Generate benchmark stub class for your implementation

* Right mouse click on "StringUtils.java" file in the "Project Explorer" and select "CyBench Generate" in the context menu.
* Select method "concatStrings" in the dialog and click "OK"
* Benchmark stub class (StringUtilsBenchmarks) for implementation class StringUtils will be generated in the default Maven source folder for tests  _"src/test/java"_ and the same package as code class:
	* all CyBench generated benchmark stub classes has prefix "Benchmarks";
	* all CyBench generated benchmark stub methods has prefix "Benchmark";
	* benchmark stub class and methods also contains possible annotations for benchmark settings and metadata.

### Write benchmark for your implementation

* Open class StringUtilsBenchmarks located in _"src/test/java"_ folder.
* Update method `concatStringsBenchmark` implementation by adding rows which calls source code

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

Implementation class (file _"StringUtils.java"_ located in the _"src/main/java"_):

```java

package com.benchmarks.demo;

public class StringUtils {
	public static String concatStrings (String s1, String s2){
		return s1.concat(s2) ;
	}
}
```

Benchmark class (file _"StringUtils.java"_ located in the _"src/main/test"_):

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

Maven Project object model (file _"pom.xml"_ locate in the project root folder):

```xml
<project xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd" xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.benchmark.core</groupId>
  <artifactId>demo-benchmark</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <name>Maven Benchmark Demo</name>
  <dependencies>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-core</artifactId>
      <version>1.26</version>
    </dependency>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-generator-annprocess</artifactId>
      <version>1.26</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.0</version>
        <configuration>
          <compilerVersion>1.8</compilerVersion>
          <source>1.8</source>
          <target>1.8</target>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>

```