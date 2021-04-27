Cybench can create benchmark from methods annotated with @org.junit.Test.

To setup Maven, you need to:

1. Add Cybench Maven dependencies
```
<..>
        <dependency>
            <groupId>com.gocypher.cybench.client</groupId>
            <artifactId>gocypher-cybench-annotations</artifactId>
            <version>1.1-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>com.gocypher.cybench.client</groupId>
            <artifactId>gocypher-cybench-core</artifactId>
            <version>1.1-SNAPSHOT</version>
        </dependency>
<..>
```

2. Setup compiler to run AnnotationProcessors selected
```
<..>
        <pluginManagement>
            <plugins>
                <plugin>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.8.0</version>
                    <configuration>

                        <annotationProcessors>
                            <annotationProcessor>org.openjdk.jmh.generators.BenchmarkProcessor</annotationProcessor>
                            <annotationProcessor>com.gocypher.cybench.core.annotation.TestToBenchmarkProcessor</annotationProcessor>
                        </annotationProcessors>
                    </configuration>

                </plugin>
<..>
```

3. Setup Maven to append test sources to compile:

```
<..>
        <plugins>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>build-helper-maven-plugin</artifactId>
                <version>3.2.0</version>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>add-source</goal>
                        </goals>
                        <configuration>
                            <sources>
                                <source>src/test/java</source>
                            </sources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
<..>
```

4. Add java property `-D generateBenchmarkFromTest=true`