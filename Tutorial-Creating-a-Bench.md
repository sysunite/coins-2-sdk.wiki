# Introduction Tutorial

In this tutorial we will be creating a bench.

![a bench](https://github.com/sysunite/coins-2-sdk/blob/master/doc/bench.png)

## Outline
Creating a Coins Container file (.ccr) typically consists of the following steps:

1. Start a project in a DotNET or Java IDE.
2. Instantiate a CoinsContainer instance.
3. Register the ontology files.
4. Interact with the CoinsContainer with the use of some interaction classes.
5. Optionally trigger some post-processing.
6. Export the CoinsContainer to a file.

## Setting up the IDE
* For C#, open the File / New Project / Classic Desktop / Empty Project.

* Add the following references Project / Add References:
![dependencies](https://github.com/sysunite/coins-2-sdk/blob/master/doc/bench-dependencies.png)

* Optionally, configure the logger (e.g. with this [log4j.xml](https://github.com/sysunite/coins-2-sdk/raw/master/coins-api/src/test/resources/log4j.xml))
```c#
using org.apache.log4j.xml;
...
static void initLog()
{
    DOMConfigurator.configure(@"c:\log4j.xml");
}
```

## Instantiate

## Register ontologies

## Interact

## Post-processing

## Exporting