# Java DevOps Demo Project

This repository contains two Java applications demonstrating different build approaches:

## Projects

### 1. Plain Java Hello World (`plain-java-hello/`)
- Simple Java application without build tools
- Compile: `javac HelloWorld.java`
- Run: `java HelloWorld`
- Package: `jar cfm hello-plain.jar Manifest.txt HelloWorld.class`

### 2. Maven Project (`demo-maven/`)
- Maven-based Java application
- Build: `mvn clean package`
- Run normal JAR: `java -cp target/demo-maven-1.0-SNAPSHOT.jar com.example.App`
- Run fat JAR: `java -jar target/demo-maven-1.0-SNAPSHOT-shaded.jar`

## Jenkins Integration

This project includes a `Jenkinsfile` for CI/CD pipeline with the following stages:
1. **Checkout** - Get code from repository
2. **Build Plain Java** - Compile and run plain Java app
3. **Build Maven Project** - Compile Maven project
4. **Test** - Run Maven tests
5. **Package** - Create JAR files
6. **Archive Artifacts** - Store build outputs

## Prerequisites

- Java 8 or higher
- Maven 3.6 or higher
- Jenkins with Maven and JDK configured

## Getting Started

1. Clone this repository
2. For plain Java: `cd plain-java-hello && javac HelloWorld.java && java HelloWorld`
3. For Maven: `cd demo-maven && mvn clean package && java -jar target/demo-maven-1.0-SNAPSHOT-shaded.jar`