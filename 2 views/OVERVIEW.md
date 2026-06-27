# Log4j Log Files Overview

This folder contains log files demonstrating various Log4j output formats and serialization options. Each file contains similar event data but formatted differently for compatibility with different logging frameworks, parsers, and analysis tools.

## Log Files Summary

| File Name | Format | Structure | Time Format | Key Fields | Primary Use |
|-----------|--------|-----------|-------------|------------|------------|
| 1_system.recMz | impulse recMz | Binary compressed | Nanoseconds | Signals, events, samples | Impulse waveform visualization |
| 2_hwinst.log | Log4j Pattern | Text, delimited | yyyy-MM-dd HH:mm:ss,SSS | level, timestamp, logger, method, message | Log4j PatternLayout, text parsing |
| 3_modules.log | CSV | Flat, comma-delimited | Unix timestamp (ms) | timestamp, level, thread, message, logger | Spreadsheet import, CSV parsers |
| 4_testi.log | YAML | Hierarchical documents | Unix timestamp (s+ns) | level, loggerName, thread, message, instant | Configuration-style logs, human-readable |

## Column Explanations

- **File Name**: Log file filename
- **Format**: Logging format/standard
- **Structure**: How data is organized (text, binary, delimited, hierarchical, etc.)
- **Time Format**: Timestamp representation used
- **Key Fields**: Most important/commonly used fields in that format
- **Primary Use**: Best suited for which applications/systems
