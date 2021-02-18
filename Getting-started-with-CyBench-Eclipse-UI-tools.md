# Quick start with usage of CyBench Eclipse UI Tools

## Prerequisites
Must download and install:
* JDK (**version 1.8 or above**).
* Eclipse (for JAVA, JEE developers) **version 2020-09 or above**.
* CyBench Eclipse plugin via https://github.com/K2NIO/gocypher-cybench-eclipse/releases (must restart Eclipse after plugin installation).
* Create Maven or JAVA project using Eclipse and prepare it for usage with CyBench (i.e. generate and launch benchmark tests), 
	* [Eclipse Java project tutorial](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Eclipse-Java-project)
	* [Eclipse Maven project tutorial](https://github.com/K2NIO/gocypher-cybench-java/wiki/Getting-started-with-Eclipse-Maven-project)

## Run Benchmarks using "Run Configuration"

For the sake of simplicity we assume that Eclipse Maven project is created and benchmarks are generated. 
During the first benchmark run "Quick launch" is used which launches benchmarks with default settings or settings defined in annotations over the benchmark implementation class or method.

Another way to launch benchmarks is to define "Run Configuration":

* Select the menu item _"Run" -> "Run Configuration..."_.
* Dialog window opens.
* Select left side navigation item _"Cybench"_ and click toolbar button _"New launch configuration"_.
* Panel with benchmark launch configuration opens
* Define benchmark run settings under section "Benchmark settings": 
	* **Use CyBecnh Benchmark Settings** - if unchecked then defaults are used.
	* **Forks** - defines amount of forks (physical JVMs) created during benchmark execution (placed above class or method).
	* **Threads** - defines amount of threads created in the JVM during benchmark execution (placed above class or method).
	* **Warmup iterations** - number of times benchmark is launched during warmup phase.
	* **Warmup time** - duration in seconds of continuous calls to benchmark methods during warmup phase.
	* **Measurement iterations** - number of times benchmark is launched during measurement phase.
	* **Measurement time** - duration in seconds of continuous calls to benchmark methods during measurement phase.
* Define other configuration options in section "Configuration":
	* **Name** - name of configuration.
	* **Report Name** - report title, if no value is set then report name is constructed using "group id", "artifact id" and "version" if these are missing then "project name" is used.
	* **Run Project** - project which benchmarks shall be launched.
	* **Execute** - possibility to add particular classes (comma separated) which contains benchmark implementation and run only them, class name must be fully qualified i.e. shall consist of package name and class name. If field is empty then all benchmarks are launched which found under "Run Project".
	* **Report Upload Status** - flag which marks report as public or private.
	* **Reports Folder** - the folder where reports shall be stored in a file system.
	* **JVM Properties** - extra properties for JVM which shall be used during benchmark process for example `-Xmx512m -Xms512m`. **Note**: classpath settings are not accepted, the line is passed to JVM in the shape it is written.
	* **Send Report To CyBench** - if the flag is checked then report will be sent to CyBench external repository. Such reports are available for analysis in the website "https://app.cybench.io".
	* **Include Hardware Properties** - if the flag is checked then benchmark launch environment properties will be collected (CPU, Disks, JVM and etc.).

![Example CyBench run configuration window](images/cybench_eclipse_ui/cybench_ui_run_cfg_window.PNG)

## Explore benchmarks using "CyBench Explorer"

Open "CyBench Explorer" widget using menu "Window"->"Show View"->"Other"-> Expand "CyBench Tools" -> Select "CyBench Explorer".

Widget opens either at the right side or at the bottom of the screen, but you can drag it to any location.

### Explorer benchmark reports stored in the workspace

* "CyBench Explorer" scans all projects in the workspace and displays expand icon near each folder which contains "CyBench" report. If benchmark report name contains report metadata according to convention then each "CyBench Explorer" report record contains report name, score and execution timestamp.

* If benchmarks are launched using CyBench plugin then "CyBench Explorer" is reloaded automatically after benchmark process is finished.
* There is possibility to relaod either workspace or selected file system by clicking on "Refresh" button which is located at the toolbar of "Cybench Explorer".

![CyBench Explorer widget](images/cybench_eclipse_ui/cybench_explorer.png)

### Explore benchmark reports stored outside workspace

* Select "Open (open folder icon)" button in the toolbar of the "CyBench Explorer" widget.
* File system browse dialog window opens.
* Navigate to the folder where reports are stored and select it.
* "Cybench Explorer" panel loads reports found in the selected folder.
* To switch back to the workspace view click on a drop down button at the "CyBench Explorer" toolbar and select either "Open Workspace" or "Open File System" option.


## Analyze benchmark report using "Cybench Reports" widget

CyBench report is opened automatically after benchmark execution or can be opened manually by double clicking on the report entry in "CyBench Explorer" widget.

"CyBench Reports" widget opens at the bottom of the screen. Each report is opened in a separate "CyBench Reports" widget, if the same report is already opened then widget is activated (focused).

It consists of two main sections:

* **Available benchmarks** - displays a list of available benchmarks (entry contains benchmark name and score)
* **Details** - displays details of selected benchmark (by default the first benchmark is selected). Details section consists of :
	* **Summary** - displays common benchmark attributes.
	* **Benchmark Details** - display benchmark specific attributes.
	* **JVM Properties** - displays JVM settings and attributes under which benchmark was launched.
	* **HW Properties** - displays hardware and OS attributes under which benchmark was launched.

To navigate between each benchmark details double click on the selected entry in the "Available Benchmarks" section.

### Open report for analysis in CyBench Website

If report is stored in the CyBench repository then there is possibility to open it via CyBench Web application for more detailed analysis and comparison with other reports.

Attribute "Report URL" indicates if report is stored in CyBench repository (if attribute contains URL then it is available in CyBench Web application).

In the "CyBench Report" widget toolbar click button marked with "Google Chrome" icon, the Web browser opens and navigate to the selected report record.

Another way to open report is:
* Right click mouse button on the "Report URL" row.
* Select "Copy Selected Row"
* Open any Web Browser, paste URL into address field and hit Enter.


![CyBench Reports widget](images/cybench_eclipse_ui/cybench_ui_report_details_widget.PNG)















