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