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

- Log file created is `findagig-batch/logs/findagig-batch.log` (start the applicatin to see it)
- Sign in [Humio](https://cloud.humio.com/sandbox/settings/repo-settings) using `findagig` github account
- Install [Filebeat](https://www.elastic.co/downloads/beats/filebeat). Pay attention to install the Free Open Source version (OSS). It won't work with the Elastic not free version.
- Check the file [filebeat-batch.yml](../blob/master/findagig-batch/filebeat-batch.yml)
  - There are two environment variable that must be provided:
    - FILEBEAT_TOKEN: 
      - Get the token at [humio api tokens](https://cloud.humio.com/sandbox/settings/ingest-tokens)
      - Before start Filebeat, create the environment variable (`export FILEBEAT_TOKEN=[token value]`)
    - FILEBEAT_LOGFILE
      - It's the **complete** path of the log application file. Something like: `/Users/me/development/findagig/findagig-batch/logs/findagig-batch.log`
      - Before start Filebeat, create the environment variable (`export FILEBEAT_LOGFILE=[file path]`)
- Start Filebeat
  - `filebeat  -c [your complete path]/findagig/findagig-batch/filebeat-batch.yml -e`
- Start the app 
- In case you are using a **Debian distribution**, it is likely that you will have to change the owner of `filebeat-batch.yml` to **root**. However, such modification will cause the start command (see above) NOT to work, as you will need to issue `sudo filebeat`, and `sudo` clears ALL ENVIRONMENT variables for security reasons. By using `sudo -E` all environment variables will be preserverd, so that the following command should be considered to start filebeat instead:
  - `sudo -E filebeat  -c [your complete path]/findagig/findagig-batch/filebeat-batch.yml -e`

## Testing Filebeat

- Testing file configuration format  
`filebeat test config -c [PATH]/filebeat-batch.yml`

- Testing if output is working   
`filebeat test output -c [PATH]/filebeat-batch.yml`