# Approach
To apply _**Observability**_ concepts and instrument the application in order to log really useful information from which could be possible to verify its internal behavior.

## Applied techniques  
- Log as Events
  - Log the units of work done that matters to be exposed as a verifiable behavior  
- Log as part of the development process of a feature
- Log structured
- Log as much context as possible
- Ship the log entries to a centralized log platform where investigations, metrics, tracking, etc, could be created.

## Technology Stack

### Application Level
- Slf4J
  - Logback
    - The affectively log implementation used abstracted by Slf4j interfaces. Pretty much like log4j
  - LogstashEncoder
    - The Logback encoder that transforms any log entry into well-formed JSON
  - Check [logback.xml](../blob/master/findagig-batch/src/main/resources/logback.xml) file
```java
        logger.info("Events page read",
                keyValue("event", "EVENT_READ"),
                keyValue("page", fromPage),
                keyValue("duration", System.currentTimeMillis() - time)
        );
```

### Infrastructure Level
- Filebeat
- Humio
  - _Actually, any Elastic Search solution based should be also compatible_

## In Practice: Humio

1. Log file created is `findagig-batch/logs/findagig-batch.log` (start the applicatin to see it)
1. Create a free account at [Humio](https://www.humio.com/getting-started)
1. Install [Filebeat](https://www.elastic.co/downloads/beats/filebeat). Pay attention to install the Free Open Source version (OSS). It won't work with the Elastic not free version.
2. Check the file [filebeat-batch.yml](../blob/master/findagig-batch/filebeat-batch.yml)
2.   There are two environment variable that must be provided:(FILEBEAT_TOKEN, FILEBEAT_LOGFILE)
