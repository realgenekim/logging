# Ideas for Early Logging Configuration

The current issue is that our logging configuration happens too late in the application startup process, after Logback and other libraries have already initialized and output verbose logging. Here are three approaches to fix this:

## 1. Java Agent (Most Effective Solution)

A Java agent is loaded very early in the JVM lifecycle, before any application classes.

### Implementation Steps

1. Create a simple Java agent:

```java
// /Users/genekim/src.local/logging/src/java/com/genek/logging/LoggingAgent.java
package com.genek.logging;

import java.lang.instrument.Instrumentation;

public class LoggingAgent {
    public static void premain(String args, Instrumentation inst) {
        // Set system properties to configure logback
        System.setProperty("logback.statusListenerClass", "ch.qos.logback.core.status.NopStatusListener");
        System.setProperty("org.slf4j.simpleLogger.defaultLogLevel", "WARN");
        System.setProperty("org.eclipse.jetty.LEVEL", "WARN");
        System.setProperty("com.zaxxer.hikari.LEVEL", "WARN");
        System.out.println("*** LoggingAgent: Configured early logging settings ***");
    }
}
```

2. Create a MANIFEST.MF file:

```
Manifest-Version: 1.0
Premain-Class: com.genek.logging.LoggingAgent
Can-Redefine-Classes: true
Can-Retransform-Classes: true
```

3. Build the agent JAR:

```bash
cd /Users/genekim/src.local/logging
mkdir -p META-INF
# Create the manifest
echo "Manifest-Version: 1.0" > META-INF/MANIFEST.MF
echo "Premain-Class: com.genek.logging.LoggingAgent" >> META-INF/MANIFEST.MF
echo "Can-Redefine-Classes: true" >> META-INF/MANIFEST.MF
echo "Can-Retransform-Classes: true" >> META-INF/MANIFEST.MF

# Compile the agent
mkdir -p target/classes
javac -d target/classes src/java/com/genek/logging/LoggingAgent.java

# Create the JAR
jar cmf META-INF/MANIFEST.MF target/logging-agent.jar -C target/classes .
```

4. Use the agent in the Makefile:

```makefile
load-tweets-to-db:
	clj -J-javaagent:/Users/genekim/src.local/logging/target/logging-agent.jar -X sheets.load-tweets/load-tweets-to-db!
```

## 2. Early Logback Configuration File (Simpler Solution)

Create a minimal logback.xml file in your project's resources directory that will be found automatically during initialization:

```xml
<!-- /Users/genekim/src.local/twitter-stuff/twitter-history/resources/logback.xml -->
<configuration>
  <statusListener class="ch.qos.logback.core.status.NopStatusListener" />
  
  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{HH:mm:ss.SSS} %-5level %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>
  
  <!-- Set all verbose loggers to WARN -->
  <logger name="ch.qos.logback" level="WARN" />
  <logger name="org.eclipse.jetty" level="WARN" />
  <logger name="com.zaxxer.hikari" level="WARN" />
  <logger name="org.apache.http" level="WARN" />
  
  <root level="INFO">
    <appender-ref ref="CONSOLE" />
  </root>
</configuration>
```

This file would be loaded automatically by Logback when it initializes, before any of the verbose logging happens.

## 3. JVM System Properties (Simplest Solution)

Modify your Makefile:

```makefile
load-tweets-to-db:
	clj -J-Dlogback.statusListenerClass=ch.qos.logback.core.status.NopStatusListener \
	    -J-Dorg.slf4j.simpleLogger.defaultLogLevel=WARN \
	    -J-Dorg.eclipse.jetty.LEVEL=WARN \
	    -J-Dcom.zaxxer.hikari.LEVEL=WARN \
	    -J-Dch.qos.logback.classic.Level=WARN \
	    -X sheets.load-tweets/load-tweets-to-db!
```

## Recommendation

Of these three options, the JVM System Properties approach (#3) is the simplest solution with the least amount of code changes. It's a direct way to suppress the verbose logging at JVM startup time.

However, if you want a more comprehensive solution that can be reused across multiple projects, the Java Agent approach (#1) provides the most control and flexibility.

## Current Status

Our current approach with the Java initializer class (`LoggingInitializer`) works, but it's being loaded too late in the process. The logs show:

1. Logback initializes first, around 07:49:00,038
2. Then HikariCP logs start at 07:49:00,140 
3. Our LoggingInitializer only loads after these, as shown by "Loading LoggingInitializer..." at the end of the logs

This explains why our attempts to configure logging with `LoggingInitializer` don't affect the initial verbose logs.