# Failed experiment: a Java static-initializer class to configure logging early (2025-03-23)

Recorded 2026-11-27 so the attempt is not repeated. Gene, 2026-11-27: "record into docs as failed
experiment and delete; (so we don't repeat)".

## The problem
JVM programs that use this library (first seen in twitter-history's `load-tweets-to-db`) printed
verbose startup logging from Logback and HikariCP before `logging.main/init!` could quiet it.

## What was tried
`src/java/com/genek/logging/LoggingInitializer.java`: a Java class whose `static {}` block requires
`logging.main` and calls `init!`, with a public `init()` method to force the class to load. A
compiled `LoggingInitializer.class` was kept next to the source. Both files were never committed.

## Why it failed
1. **It loaded too late.** The class can only run once some code touches it, and by then Logback had
   already initialized. The observed timeline (from the ideas note): Logback initialized at
   07:49:00,038, HikariCP logged at 07:49:00,140, and "Loading LoggingInitializer..." printed after
   both. Any class loaded by application code has the same limit.
2. **It was never wired in.** `deps.edn` has `:paths ["src"]`, so `src/java` is not a class root for
   package `com.genek.logging`, and no build step compiles Java. No program could load it from this
   library.
3. A compiled `.class` sitting in a source tree is a build artifact, not source; it goes stale against
   the `.java` without any warning.

## What to do instead
- The noise that remained was SLF4J 2.x's "no provider" warning; it was fixed for real in commit
  `69459ec` ("Add slf4j-nop 2.0.16 to silence SLF4J 2.x 'no provider' warnings").
- For anything still noisy at JVM start, use something that runs before application code: a
  `logback.xml` on the classpath, or `-J-D...` system properties set by the Makefile. Both are listed,
  with examples, in `2025-03-23-early-logging-ideas.md` (the original ideas note, moved here verbatim).
  A `-javaagent` also runs early, but costs a separate JAR build; prefer the two above.
- Do not try another "initializer class": anything loaded by application code is too late, by
  construction.

## The deleted source, verbatim

```java
package com.genek.logging;

import clojure.java.api.Clojure;
import clojure.lang.IFn;

public class LoggingInitializer {
    static {
        try {
            // Load the logging.main namespace
            IFn require = Clojure.var("clojure.core", "require");
            require.invoke(Clojure.read("logging.main"));
            
            // Get the init! function
            IFn initFn = Clojure.var("logging.main", "init!");
            
            // Call the function (no arguments needed)
            initFn.invoke();
            
            System.out.println("******* LoggingInitializer: Early logging configuration applied");
        } catch (Exception e) {
            System.err.println("LoggingInitializer: Failed to configure logging early: " + e.getMessage());
            e.printStackTrace();
        }
    }
    
    // Public method to force class initialization
    public static void init() {
        // The static block will run when this class is loaded
    }
}
```
