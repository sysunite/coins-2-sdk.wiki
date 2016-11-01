There are currently three graphSet implementations. Feel free to write a new one, for example to build a connection to a database like Virtuoso or Stardog.

* **InMemGraphSet** - uses no file storage and is completely embedded
* **TDBStoreGraphSet** - is completely embedded, but uses a file storage inside the temp folder
* **FusekiGraphSet** - connects to an external Fuseki database

> (!) Be careful with the FusekiGraphSet, because this database apparently has different results when using it for the validator! This means the results are not trustworthy when using this database.


