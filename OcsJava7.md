# Summary
This pages indicates how to setup your environment to build and run the OCS on Java 7. The description is based on OSX with Mavericks, it may be different in your system

## Installation
JDK 1.7 can be installed with a DMG obtained from Oracle at
[JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)

After installation you need to change your JAVA_HOME environment var to point to the new installation, typically:
`export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_40.jdk/Contents/Home/`

However, you'll need to change it back often in case you need to go back to Java 1.6. Instead, you may prefer to use jEnv:
http://www.jenv.be/

jEnv lets you quickly switch between java versions and define defaults for certain directories

### Check
Make sure Java 7 is your default before launching sbt

    java -version
    java version "1.7.0_67"
    Java(TM) SE Runtime Environment (build 1.7.0_67-b01)
    Java HotSpot(TM) 64-Bit Server VM (build 24.65-b04, mixed mode)

## Sbt
You can launch sbt and execute builds as usual

## OS X Hostname Issues

After updating to 1.7 on a Mac you may experience random network issues like failure to start the spdb with JMX flags turned on or exceptions working with the channel access bundle.  Carlos tracked this down to a problem with the hostname and doing

    scutil --set HostName localhost

resolved the issues.

## Releases
For a releases you need to have the jres for the platforms you want to build, e.g. Windows, Linux[32|64], OSX. You can put them at any place and refer to it in a file called jres.sbt with a content like

    ocsJreDir in ThisBuild := file("/Users/<myusername>/jres7")