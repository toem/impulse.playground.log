# impulse Log Playground

Welcome to impulse. This is a playground to learn how to work with log data—start by opening a sample file, explore the starter views, and discover what impulse can do. Sample data spans 12 different logging formats (JSON, XML, YAML, plain text, logfmt, syslog, GELF, Log4j, SystemC, and more) with pre-configured views showing filtering, extraction, state detection, and analysis techniques.

![Playground overview](images/sandbox.png)

## About impulse

**impulse** is a powerful visualization and analysis workbench designed to help engineers understand, analyze, and debug complex semiconductor and multi-core software systems. It provides seamless integration into IDE frameworks and enables interoperability with a growing set of extensions, such as language IDEs and reporting tools.

**impulse** is based on a modular framework designed to unify the handling of signal and measurement data from diverse sources. It provides a robust infrastructure for reading, writing, analyzing, and visualizing signals, supporting both simple and highly structured data. impulse's extensible architecture allows developers to add support for new data formats by implementing custom readers and writers, making it a versatile tool for engineers, scientists, and developers.

### Terminology ### 

- Records: Hierarchical containers with scopes and elements (signals, includes, analysis, interfaces).  
- Signals: Sequences of samples along a domain (typically time). Supported types include logic, float, integer, enum/event, text, array, struct, and binary.  
- Views: Reusable presentations that combine signals, folders, and diagrams (line, gantt, event, charts). Views support multiple axes and cursors. Processing is on demand—only visible parts are computed, and collapsed folders don't trigger processing.  
- Processing & automation: Readers/producers build records; processors and expressions derive or filter signals; value formats and labels control textual rendering.


## About Logging

Engineers add logging to embedded systems to observe behavior, debug problems, and understand what went wrong. They face a fundamental trade-off: logging adds visibility but consumes resources—CPU, memory, storage, power. On resource-constrained devices, engineers choose minimal logging patterns (sprintf to UART); on networked systems, they prefer structured formats for easier cloud analysis. The reality: most systems combine multiple approaches—each module chooses what works for its constraints and workflow. Engineers then struggle to correlate events across these heterogeneous sources, making unified log analysis the missing link for efficient debugging.

## What's Here

- **1 formats/**: 12 log files demonstrating various logging standards used in embedded systems, IoT devices, and distributed systems. Each file contains similar event data but formatted differently—showing the reality of dealing with multiple formats (CSV, GELF, JSON, Log4j variants, logfmt, plain text, syslog RFC3164/5424, SystemC, XML, YAML).
- **2 views/**: Ready-to-use views showing extraction of float information for line diagrams, status visualization, filtering, charts, distributions, and statistics of different kinds from embedded system logs.

## Formats at a Glance

Embedded systems use different log formats depending on constraints and tooling. Two main camps:

**Pattern-based (plain text, logfmt, syslog, ...)**  
✓ Minimal overhead—just sprintf() to a buffer  
✓ Human-readable without tools  
✓ Small footprint, perfect for resource-constrained devices  
✓ Easy to stream over UART/serial  
✗ Larger output size (JSON ~30-50% overhead, XML even more)  
✗ Needs more RAM for formatting buffers  
✗ Every module tends to invent its own format

**Structured (JSON, XML, YAML)**  
✓ Self-describing—field names travel with data  
✓ Nested data supported (contexts, objects, arrays)  
✓ Consistent format across modules  
✗ Larger output size, even worse than patterns  
✗ Requires parsing/serialization library on device  
✗ More CPU cycles for generation

**The reality**: Most embedded projects are a mess. Different modules use different formats—bootloader spits out plain text, RTOS uses syslog, middleware generates JSON, driver layer has custom printf patterns. You end up with 3-5 different formats in one system, and that's before third-party components add their own. Pattern logs still dominate firmware (cheap, fast to generate), but structured formats creep in when forwarding to cloud/aggregator.

## Quick Start

1) Open any sample file in impulse.
2) Click **Open Views** and pick a matching starter view (see below).
3) Need help? Try the impulse videos at  [https://toem.io/category/resources/impulse-videos/](https://toem.io/category/resources/impulse-videos/).

## Hints

0. **First Startup**: When first time opening impulse, it may take a few seconds to startup the impulse server, especially if you use a slower or loaded external server.

1. **License Dialog**: When opening a view for the first time, you may encounter a license dialog. During the BETA phase, this dialog informs you about the beta status and licensing information. Simply acknowledge the dialog to proceed with exploring the playground samples.

2. **View Selection**: When opening a record, impulse tries to find the best view based on the signals referred to. You can see this judgment in the view selection dialog (Good, Weak, Bad). In some cases, impulse does not find the correct view automatically but opens the view selection dialog for you to select.

## License

**Our guiding principle for this and all subsequent versions is:**

* Non-commercial use is free.
* Commercial use requires a commercial license (including a free plan).
* see [LICENSE.md](LICENSE.md)
* see [Plans](https://toem.io/index.php/pricing)

## Documentation & Videos
 
Enter [https://toem.io/resources/](https://toem.io/resources/) for more information about impulse. 


## Advanced Features Demonstrated

### Log Format Support
- **Multiple reader types**: Pattern (regex-based), CSV, JSON, XML, YAML for various log standards
- **Pre-configured readers**: Log4j (Pattern/XML/JSON/YAML), GELF, Syslog (RFC3164/5424), SystemC, logfmt
- **Hierarchical organization**: Group log signals by module, component, or subsystem
- **Automatic parsing**: Extract timestamps, severity levels, loggers, messages, and metadata

### Expression-Based Processing
- **Data extraction**: Parse numeric values, addresses, or states from log message text using regex and expressions
- **Filtering**: Filter log events by severity, content patterns, or custom conditions (e.g., "all fatal", "ACPI messages")
- **State detection**: Extract on/off states or status changes from text messages into Gantt timelines
- **Custom calculations**: Compute derived values (e.g., memory sizes, address ranges) from extracted data

### Visualization & Analysis
- **Line diagrams**: Plot extracted numeric values with interpolation, annotation, and scaling
- **Gantt charts**: Visualize state changes and status information over time
- **Distributions**: Pie/bar/radar charts showing severity level distributions or event counts
- **Statistics**: RMS, standard deviation, variance, peak-to-peak for numeric log data
- **Integration/derivation**: Apply mathematical operations on extracted time-series data

### Multi-Format Workflows
- **Mixed log sources**: Combine signals from different log formats (CSV + YAML + Pattern) in one view
- **Dual cursors/axes**: Compare metrics across different time ranges or log sources
- **Filtering hierarchies**: Organize filtered views by module or component for complex systems

## Prepared Views

All views include dual cursors (A, B) and dual axes (Primary, Secondary).

### 1 formats/ — Log Format Demonstrations

Two simple views showing impulse can parse any log format. No analysis, just raw signal display to demonstrate reader capabilities.

**logs1** → View for structured log formats  
- Signal display from multiple subsystems (accel, base, sensors, ecu) • Hierarchical module organization • Demonstrates pattern/CSV/JSON/XML/YAML readers

**logs2** → View for flat log formats  
- Flat signal list from all modules • Direct component-level signals (UI_CONTROLLER, SECURITY_MODULE, ECU_COMM_CAN, etc.) • Alternative organization style

### 2 views/ — Analysis & Visualization Examples

Four views demonstrating real-world log analysis workflows with filtering, extraction, and statistics.

---
<img src="images/system.png" width="600">

**[1_system.recMz](2%20views/1_system.recMz)** → View: **system**  
- Hierarchical folder organization (accel/base/sensors/ecu/hwinst) • Combined log sources in one view • Module-based signal grouping • Foundation for multi-module system analysis

---
<img src="images/hwinst.png" width="600">

**[2_hwinst.log](2%20views/2_hwinst.log)** → View: **hwinst**  
- Expression filtering (all fatal events, ACPI messages) • Numeric value extraction from text (regex pattern matching) • State detection for Gantt timelines (x2apic enabled/disabled for cores 5-8) • Wave plotting with integration • Severity level distributions (pie charts for Level field) • Multi-source combinations

---
<img src="images/modules.png" width="600">

**[3_modules.log](2%20views/3_modules.log)** → View: **modules**  
- Multi-thread log combination (ThreadA/ThreadB/main) • TAG distribution analysis • Bar/radar chart visualization • Wave extraction from message text • Float statistics (RMS, std, variance, peak-to-peak) • Line diagrams with interpolation and scaling

---
<img src="images/testi.png" width="600">

**[4_testi.log](2%20views/4_testi.log)** → View: **testi**  
- Pattern-based filtering (PCI logs, RAPL overflow, e820 memory map) • Hex address extraction and parsing • Memory range calculations (end address - start address) • Numeric annotation on line plots • Statistics on extracted values

