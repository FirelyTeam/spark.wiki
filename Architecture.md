# Spark is built in three layers:

1. Spark Server (Spark.csproj): An ASP.Net MVC application hosting both a (minimal) visual interface, the FHIR (REST) endpoint and a Maintenance operation.
2. Spark Engine (Spark.Engine.csproj): The implementation of everything FHIR: the REST interface, indexing of the search parameters and interpreting search requests, construction of FHIR responses etc.
3. Spark Mongo (Spark.Mongo.csproj): Storage and retrieval of both resources and the index based on MongoDB.

# Spark is built on the .NET FHIR API

Spark uses the .NET FHIR API to parse and serialize resources, and as a source of metadata about the FHIR specification: what Resource types are available, what is the definition of the SearchParameters and so on. The parsing and serialization in this API is heavily optimized. Using Spark you get the benefits of that. It also means that Spark is bound to a specific version of the API, which is currently the DSTU2 version.

# Spark Engine

Spark Engine provides:

1. Interfaces for the various functions that must be implemented by the storage layer: 
* IFhirStore: Add and retrieve resources.
* IFhirIndex: Process resources to index entries, search resources using the index.
* IIndexStore: Save and delete index entries.
* ISnapShotStore: Save and retrieve snapshots of search results for paging.
* IGenerator: Generate ID's for new resources and new versions of resources.
2. 