## Introduction
The Container object keeps track of a set of models. One model called the instanceModel contains all the triples that are stored in the content.rdf file. All operations that are done using the api consists of reading or writing this model.

Another model is the woaModel. By default this model is empty, but it can be used to set restrictions to the access to objects from the instanceModel.

## Use of existing woa
When a container file is opened with an existing woa model it can happen that the WOA restriction error WOAAccessDeniedException is thrown during production. This means some restriction is present in the woa model.

## Creating woa restrictions
It is possible to add restrictions to the woaModel. The generated coinswoa.jar/coinswoa.dll library is needed for this.

After editing the woaModel, don't forget to rebuild the woa cache, because all access checks are actually processed using this cache.

```java
// Set up the container
ModelFactory factory = new JenaModelFactory();
JenaCoinsContainer container = new JenaCoinsContainer(factory, "http://playground.com/");

// Because the uri already exists, first we instantiate it
Part landhoofd = new Part(container, "http://www.buildingbits.nl/validatieContainer.rdf#_BB526node1a1hg7ekvx25");

// The first thing to add to the woaModel is the type definition
landhoofd.addType(container.getWoaModel(), NoAccess.classUri);

// The object can now be instantiated as a NoAccess instance to set the layer depth
NoAccess noAccess = new NoAccess(container, container.getWoaModel(), "http://www.buildingbits.nl/validatieContainer.rdf#_BB526node1a1hg7ekvx25");
noAccess.setLayerdepth(1);

// Rebuild the cache
for(Injector injector : container.getInjectors()) {
  if(injector instanceof WOAInjector) {
    ((WOAInjector)injector).buildCache();
  }
}
```
