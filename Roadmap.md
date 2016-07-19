Spark is built on Microsoft ASP.NET. In June 2016, the next version of it, ASP.NET Core is released as RTM. We will take the strenghts of this new platform and re-architecture Spark upon it. For the purpose of this Roadmap we therefore have two main versions of Spark:

1. Spark Classic: the current version of Spark, based on ASP.NET 4.6, Windows only, FHIR DSTU2 only, with support for most of the operations in the FHIR specification.
2. Spark vNext: built on ASP.NET Core, more componentized, easily adaptable to your needs and eventually even cross platform. This will provide support for DSTU2 first (to get it up to par with Spark Classic), but also for STU3 and future versions of the FHIR specification.

Spark Classic is in this GitHub repository. We have plans to open source Spark vNext when we have established a reasonably stable architecture and code base. 

####  2016 Q2

* Spark Classic
    * Stabilize: primarily bug-fixes

* Spark vNext
    * Establish the architecture.
    * Build a proof of concept with support for Create and Read operations.

#### 2016 Q3

* Spark Classic
    * Stabilize

* Spark vNext
    * Extend the proof of concept with Search capabilities

#### 2017 Q1

* Spark vNext
    * Release Candidate 1
