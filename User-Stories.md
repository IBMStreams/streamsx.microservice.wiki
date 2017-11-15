# Microservice Developer

Claudia the microservice developer would like to easily create a microservice:
* in Python, Java, Scala or SPL
* with runtime properties such as job name automatically set when the microservice is submitted.
* that can be packaged and easily consumed by Alec the application composer as a single entity.

# Application Composer

Alec the application composer would like to:

* discover microservices
    * running in an instance
    * available from a catalog
        * generally - ie. general list of what is available
or that subscribe to or publish a specific topic. (e.g. what microservices exist to analyze this stream of medical data)
        * understand which topics a microservice consumes and produces (meta-data for a service)
* easily submit a microservice with no knowledge of its internals or dependencies.