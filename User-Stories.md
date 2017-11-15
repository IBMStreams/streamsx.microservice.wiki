# Microservice Developer

Claudia the microservice developer would like to:

* easily create a microservice:
    * in Python, Java, Scala or SPL
    * with runtime properties such as job name automatically set when the microservice is submitted.
    * that can be packaged and easily consumed by Alec the application composer as a single entity.
* provide a way to allow clients to customize a service
* can evolve a microservice while maintaining compatibility to downstream services that subscribe to my data streams

# Application Composer

Alec the application composer would like to:

* discover microservices
    * running in an instance
    * available from a catalog
        * generally - ie. general list of what is available
or that subscribe to or publish a specific topic. (e.g. what microservices exist to analyze this stream of medical data)
        * understand which topics a microservice consumes and produces (meta-data for a service)
        * understand the data schema for any given topic that a microservice consumes or produces
* easily submit a microservice with no knowledge of its internals or dependencies.
* easily compose an application by connecting multiple microservices to make up an application
* easily submit an application that is made up of multiple microservices
* easily debug an application that is composed of multiple microservices:
    * be able to understand data flow
    * be able to inspect and monitor performance

# System Adminstrator

Sofia the system administrator would like to:

* monitor running applications that are composed by microservices
* be able to understand the data pipeline and how data flow from one service to another
* be able to inspect metrics at a service level - without having to understand the internals and details