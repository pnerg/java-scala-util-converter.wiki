# Introduction

This library provides the mechanisms to convert between types provided by [java-scala-util](https://github.com/pnerg/java-scala-util) to their Scala equivalence and vice-versa.  
One can either perform explicit conversions by using a specific converter method or do implicit conversions using the decorator pattern provided by Scalas implicit method declaration

## Requirements

Java 8 is required as the [java-scala-utils](https://github.com/pnerg/java-scala-util) builds heavily on [Lambda](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Lambda-QuickStart/index.html).

##Download
The binaries can be downloaded from [Maven Central](http://search.maven.org/).

###Maven
```xml
<dependency>
  <groupId>org.dmonix.functional</groupId>
  <artifactId>java-scala-utils-converter_2.11</artifactId>
  <version>1.0.1</version>
</dependency>

```
###sbt
```
"org.dmonix.functional" %% "java-scala-utils-converter" % "1.0.1"
```