# Welcome to the generic-display Wiki

## Maven Artifact

```xml
<groupId>de.dc</groupId>
<artifactId>generic-display</artifactId>
<version>0.1.0-SNAPSHOT</version>
```

## How to install

Download source from github

`git clone https://github.com/DivineThreepwood/generic-display.git`

and build the source via maven

```
mvn clean install
```

## How to start the server

Start the server by executing
```
./target/appassembler/bin/display-server
```

## How to remote control the server
```java
// Init remote instance
        DisplayRemote remote = new DisplayRemote();
        remote.init();
        remote.activate();

// Display text example
        remote.showText("Hello World");
        Thread.sleep(DELAY);
```
For a more detail java example have a look at the [DisplayRemoteExample](https://github.com/DivineThreepwood/generic-display/tree/master/src/main/java/de/dc/display/DisplayRemoteExample.java) class.


The example code can executed with the following command
```
./target/appassembler/bin/display-test
```


