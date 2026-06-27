# Log Files Overview

This folder contains 12 log files demonstrating various logging standards used in embedded systems, IoT devices, and distributed systems. Each file contains similar event data but formatted differently for compatibility with different logging frameworks and tools.

## Log Files Summary

| File Name | Format | Structure | Time Format | Key Fields | Primary Use |
|-----------|--------|-----------|-------------|------------|------------|
| 1_csv.log | CSV | Flat, delimited | ISO 8601 UTC | timestamp, severity, source, event_id, message, metadata | Spreadsheet import, data analysis, ETL |
| 2_gelf.log | GELF v1.1 | Nested JSON | Unix timestamp | host, short_message, level, event_id, source, component | Graylog/Grafana Loki, centralized logging |
| 3_json.log | JSON | Nested objects | ISO 8601 UTC | timestamp, severity, source, event_id, message, metadata, host | APIs, microservices, generic aggregation |
| 4_log4j2_json.log | Log4j2 JSON | Nested objects | Unix ms | timeMillis, thread, level, loggerName, message, context | Java/JVM apps, Spring Boot, Quarkus |
| 5_log4j_xml.log | XML (Log4j) | Nested elements | Unix ms | timestamp, level, logger, message, properties/data | Legacy Java logging, XML processing |
| 6_logfmt.log | logfmt | Key=value pairs | ISO 8601 UTC | ts, sev, src, id, component, msg | High-performance parsing, minimalist |
| 7_plain.log | Plain text | Human-readable | ISO 8601 UTC | [LEVEL] SOURCE: message (id=EVENT) | Console output, human inspection |
| 8_syslog3164.log | RFC3164 | Syslog priority header | Local time | hostname, source, level, message | Traditional syslog servers, legacy infra |
| 9_syslog5424.log | RFC5424 | Syslog structured | ISO 8601 UTC | hostname, source, event_id, message | Modern syslog, IETF standard, Kubernetes |
| 10_systemc.log | SystemC | Bracket format | Microseconds | timestamp, [source], level, message | Hardware simulation, RTL verification |
| 11_xml.log | XML (custom) | Nested elements | ISO 8601 UTC | timestamp, severity, source, event_id, message, metadata | Document transformation, XSLT processing |
| 12_yaml.log | YAML | Hierarchical | ISO 8601 UTC | timestamp, severity, source, event_id, message, metadata | Configuration, human review, Kubernetes |


## Column Explanations 

- **File Name**: Log file filename
- **Format**: Logging format/standard
- **Structure**: How data is organized (flat vs nested, delimited, key=value, etc.)
- **Time Format**: Timestamp representation used
- **Key Fields**: Most important/commonly used fields in that format
- **Primary Use**: Best suited for which applications/systems
