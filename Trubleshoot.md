# Trooublehoot

## Eclipse Mars Plugin

### CyBench nature set

If _src/test/java_ folder is missing then "Add CyBench Nature" works partialy. 

Quick workaround: 

* manualy create folder structure _src/test/java_,
* refresh Eclipse project,
* restart Eclipse
* right click mouse button on the Eclipse project and select "Add CyBench Nature" again.

### Eclipse Maven project with modules

If Maven project contains modules and benchmark uses classes from  another module then benchmark execution could fail with class not found error. 


Quick workaround: 

* select module project in the project explorer and open properties
* select _"Java Build Path"_  in side navigation menu
* open _"Libraries"_ tab
* to the project classpath add either used module `jar` file or  used module `target/classes` folder (see picture below).

![Maven module project classpath](images/troubleshoot/troubleshoot_maven_module_classpath.PNG)