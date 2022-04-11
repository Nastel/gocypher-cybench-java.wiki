# Welcome to the CyBench wiki!

### Required Skills
* Java Developers, DevOps, CI/CD
* Familiarity with Java Micro-benchmarking Harness [JMH](https://github.com/openjdk/jmh).

Video Tutorials [video library](https://vimeo.com/channels/1773538):
* [Getting Started - Overview](https://vimeo.com/518634063)
* [Getting Started - Creating your Account](https://vimeo.com/681476714)
* [Getting Started - Maven Plugin](https://vimeo.com/684696816)
* [Getting Started - Gradle Plugin](https://vimeo.com/684687134)
* [Getting Started - Eclipse Plugin](https://vimeo.com/684702023)
* [Getting Started - IntelliJ Plugin](https://vimeo.com/684718048)
* [Getting Started - Comparing Benchmarks using the CyBench UI](https://vimeo.com/684691842)
* [Getting Started - Performance Regression Testing for your CI/CD](https://vimeo.com/683010289)
* [Getting Started - Automated Performance Regression Testing](https://vimeo.com/697429788)

## Introduction
CyBench is a code benchmark platform to help developers, performance engineers with continuous performance regression testing. 
Quickly create, run and analyze code & API performance benchmarks based on [JMH](https://github.com/openjdk/jmh).

CyBench platform consists of the following components.

* [CyBench Explorer](https://app.cybench.io/) -- Dashboard for displaying, sharing and analyzing CyBench benchmarks.
* [CyBench Launcher](https://github.com/K2NIO/gocypher-cybench-java) -- Code micro-benchmarking harness designed to run JMH benchmarks.
* [CyBench Java Benchmarks](https://github.com/K2NIO/cybench-java-benchmarks) -- JMH default performance benchmarks for Java environment.
* [CyBench Eclipse Plugin](https://github.com/K2NIO/gocypher-cybench-eclipse) -- integration into Eclipse environment to help build, run benchmarks.
* [CyBench IntelliJ Plugin](https://github.com/K2NIO/gocypher-cybench-intellij) -- integration into IntelliJ environment to help build, run benchmarks.
* [CyBench Maven Plugin](https://github.com/K2NIO/gocypher-cybench-maven) -- integration into Maven. Run benchmarks from Maven build scripts.
* [CyBench Gradle Plugin](https://github.com/K2NIO/gocypher-cybench-gradle) -- integration into Gradle. Run benchmarks from Gradle build scripts.
* [CyBench JUnit Plugin](https://github.com/K2NIO/gocypher-cybench-junit) -- integration with JUnit, auto-generate and run benchmarks for unit tests.
* [CyBench TestNG Plugin](https://github.com/K2NIO/gocypher-cybench-junit) -- integration with TestNG, auto-generate and run benchmarks for unit tests.

All default benchmarks can be downloaded [here](https://github.com/K2NIO/cybench-java-benchmarks/releases), under `Assets`. 
Each benchmarks is packaged into a separate zip file and includes `CyBench Launcher`.

Upon execution, `CyBench Launcher` runs all configured JMH benchmarks and sends benchmark reports to [CyBench Explorer](https://app.cybench.io/cybench/),
where benchmarks are stored and analyzed. Use it to view, analyze, compare and share your benchmarks. All benchmark reports (.cyb files) and communications are encrypted (reports (.cyb files) are sent via HTTPS). 

By default all benchmark submissions are stored in a public workspace, visible to everyone. Private benchmarks (only visible to owner and team members) require setup of your own workspace (see tutorial [here](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-Started-with-Private-Workspaces) on how to create your own workspace and publish private benchmarks)

`CyBench Launcher` can also execute your user defined [JMH](https://github.com/openjdk/jmh) benchmarks. See [docs](https://github.com/K2NIO/gocypher-cybench-java/blob/master/README.md) for details.

## CyBench Tutorials

### Performance Benchmark development using CyBench tools

* [Benchmark development for Eclipse Java project](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Eclipse-Java-project)
* [Benchmark development for Eclipse Maven project](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Eclipse-Maven-project)
* [Benchmark development for IntelliJ Java project](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Intellij-Java-project)
* [Benchmark development for IntelliJ Maven project](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Intellij-Maven-project)
* [Benchmark development for IntelliJ Gradle project](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Intellij-Gradle-project)
* [Annotating code benchmarks with metadata](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-CyBench-annotations)
* [Getting started with CyBench Eclipse UI tools](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-CyBench-Eclipse-UI-tools)
* [Performance Regression Testing for JUnit/TestNG](https://github.com/K2NIO/gocypher-cybench-junit)
* [Comparing benchmark scores with CyBench Comparator](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-CyBench-Comparator)

### Performance Benchmarks & Regression Testing Tutorials

* [Code benchmarks for JUnit](https://github.com/K2NIO/gocypher-cybench-java/wiki/Run-your-project-unit-tests-as-benchmarks)
* [Code benchmarks in Eclipse and Maven](https://github.com/K2NIO/gocypher-cybench-java/wiki/Code-benchmarks-with-Eclipse-and-Maven)

## Performance Benchmark Case Studies

* [Case 1: Detection of faulty code behavior using benchmarks](https://github.com/K2NIO/gocypher-cybench-java/wiki/Case-1:-Benchmark-Broadcasting-of-events-to-a-file-event-sink)                                                       
* [Case 2: Verifying that code improvements works as expected using benchmarks](https://github.com/K2NIO/gocypher-cybench-java/wiki/Case-2:-Benchmark-formatting-of-Trackable-to-JSON)
* [Case 3: Systematic approach to benchmarking your code](https://github.com/K2NIO/gocypher-cybench-java/wiki/Case-3:-Systematic-approach-to-benchmarking-your-code)

## Troubleshooting

A quick guide to help resolve known issues until fixes are released.
[Click here](https://github.com/K2NIO/gocypher-cybench-java/wiki/Troubleshooting).