# Learning Jersey Gradle Java

This is a sample Jersey RESTful project configured in a Gradle-style structure. It is a learning/demo project in package `org.example`, showing how to use Jersey `ResourceConfig` and a basic REST resource.

## Project structure

- `build/` - generated build artifacts (classes, libs, outputs)
- `src/main/resources/` - project resources
- `src/test/` - test sources/resources (currently empty)

## Key classes (in `org.example`)

- `Main` extends `org.glassfish.jersey.server.ResourceConfig` (Jersey app configuration)
- `HelloResource` exposes `hello()` endpoint

## Required tools

- Java 11+ (or whichever Java version matched your Jersey dependencies)
- Gradle installed (if wrapper is not present in this repository)

## Build

From the project root:

```bash
cd "/home/rahul.ghadage@sarvatra.in/myfiles/WorkSpaces/Jersy-Gradle-Project/new folder/Learning-Jersy-Gradle-Java/GradleIdeProject"
gradle build
```

If you prefer a wrapper and repository does not include it, generate it with:

```bash
gradle wrapper
./gradlew build
```

## Run

If this project produces a runnable JAR (check `build/libs` after `gradle build`):

```bash
java -jar build/libs/<project-name>-<version>.jar
```

If it’s a WAR deployment in your app server (Tomcat/Jetty):

- deploy `build/libs/<project-name>.war` to your servlet container

## API endpoint (as inferred from compiled classes)

- `GET /hello` (or similar, based on `org.example.HelloResource` method `hello()`)

> Note: Source code is not present in `src/main/java` in this repo snapshot. The above endpoint is derived from compiled classes in `build/classes/java/main/org/example`.

## Troubleshooting

- If `gradle` command fails, ensure `JAVA_HOME` is set and points to Java installation.
- If `build.gradle` is missing, create one with Jersey dependencies, e.g.:

```groovy
group = 'org.example'
version = '1.0-SNAPSHOT'

plugins {
    id 'java'
    id 'application'
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.glassfish.jersey.core:jersey-server:3.0.8'
    implementation 'org.glassfish.jersey.containers:jersey-container-grizzly2-http:3.0.8'
    implementation 'org.glassfish.jersey.media:jersey-media-json-jackson:3.0.8'
    testImplementation 'junit:junit:4.13.2'
}

application {
    mainClass = 'org.example.Main'
}
```

## Notes

- This README is targeted for the current workspace state as of March 2026.
- Add your own README updates when source files are added or changed.
