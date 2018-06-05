The [BatchWriter](https://github.com/rjrudin/ml-javaclient-util/tree/master/src/main/java/com/marklogic/client/batch) library was created primarily for applications using [marklogic-spring-batch](https://github.com/sastafford/marklogic-spring-batch). But it can be used in any environment. It provides the following features:

1. Uses Spring's [TaskExecutor library](https://docs.spring.io/spring/docs/current/spring-framework-reference/html/scheduling.html) for parallelizing writes
1. Supports writes via the REST API, XCC, or DMSDK

This capability is similar to what MLCP and DMSDK use under the hood, but it's intended to be usable in any context, with either the REST API or XCC as the API for connecting to MarkLogic.

Via Spring's TaskExecutor library, you can essentially throw an infinite number of documents at this interface. The library will default to a sensible implementation of [ThreadPoolTaskExecutor](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.html),
but you can override that with any TaskExecutor implementation you like.

Here's a sample using two DatabaseClient instances:

    // This is all basic Java Client API stuff
    DatabaseClient client1 = DatabaseClientFactory.newClient("host1", ...);
    DatabaseClient client2 = DatabaseClientFactory.newClient("host2", ...);
    DocumentWriteOperation doc1 = new DocumentWriteOperationImpl("test1.xml", ...);
    DocumentWriteOperation doc2 = new DocumentWriteOperationImpl("test2.xml", ...);
    
    // Here's how BatchWriter works
    BatchWriter writer = new RestBatchWriter(Arrays.asList(client1, client2));
    writer.initialize();
    writer.write(Arrays.asList(doc1, doc2));
    writer.waitForCompletion();
