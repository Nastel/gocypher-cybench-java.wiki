Welcome to the CyBench wiki!

CyBench is a code benchmark platform and consists of the following components:

* [CyBench Explorer](https://app.cybench.io/) -- Dashboard for displaying, sharing and analyzing CyBench benchmarks.
* [CyBench Launcher](https://github.com/K2NIO/gocypher-cybench-java) -- code micro-benchmarking harness designed to run JMH benchmarks.
* [CyBench Code Benchmarks](https://github.com/K2NIO/gocypher-cybench-java-core) -- default performance benchmarks for Java environment.
* [CyBench Eclipse Plug-in](https://github.com/K2NIO/gocypher-cybench-eclipse) -- integration into Eclipse environment to help build, run benchmarks.
* [CyBench IntelliJ Plug-in](https://github.com/K2NIO/gocypher-cybench-intellij) -- integration into IntelliJ environment to help build, run benchmarks.
* [CyBench Maven Plug-in](https://github.com/K2NIO/gocypher-cybench-maven) -- integration into Maven. Run benchmarks from Maven build scripts.
* [CyBench Gradle Plug-in](https://github.com/K2NIO/gocypher-cybench-gradle) -- integration into Gradle. Run benchmarks from Gradle build scripts.

All default benchmarks can be downloaded [here](https://github.com/K2NIO/gocypher-cybench-java/releases), under `Assets`. 
Each benchmarks is packaged into a separate zip file and includes CyBench Launcher.

Upon execution, `CyBench Launcher` runs all configured JMH benchmarks and sends benchmark reports to [CyBench Explorer](https://app.cybench.io/cybench/),
where benchmarks are stored and analyzed. Use it to view, analyze, compare and share your benchmarks. All communications are encrypted via HTTPS.

`CyBench Launcher` can also execute your user defined JMH benchmarks. See [docs](https://github.com/K2NIO/gocypher-cybench-java/blob/master/README.md) for more info. See more info on [JMH](http://tutorials.jenkov.com/java-performance/jmh.html).

