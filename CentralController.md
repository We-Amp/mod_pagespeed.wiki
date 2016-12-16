At the highest possible level, the CentralController is an abstraction that supports operations that benefit from central scheduling. The CentralController was implemented to allow server-wide decision making with these operations, even when running on a server that forks multiple worker processes. It is an abstraction that allows workers to call an API and be oblivious to whether the request is being serviced in the local process or routed over an RPC system for central handling.

At the time of writing, the central controller supported two operations; ScheduleExpensiveOperation and ScheduleRewrite. Requests for each of these operations are eventually routed to an instance of ExpensiveOperationController or ScheduleRewriteController, respectively. These will be described in more detail later, but for now we focus on the CentralController itself.

To help transactional guarantees, RAII is employed. Whenever you successfully start an operation  through a call to a CentralController, a Context object is returned to you. The Context is your "handle" to the server. It encapsulates whatever identifier is requires and you can just invoke methods on it to notify the server side of whatever. When you are done, delete the Context and the Context ensures that all required notifications will fire.

An important design consideration is that it is the responsibility of the network layer to detect disconnections/timeouts, not the implementations of the per-operation controllers. If any such a problem occurs, the network layer must detect it and forward an error condition "upwards". This frees the per-operation controllers and client side from having to worry about client disconnections/crashes, though does result in more code complexity at the network layer. 

At the time of writing, the only supported "network layer" was gRPC. In turn this can use unix or TCP sockets as its underlying transport.

### How we use gRPC

In order to detect disconnection on both the client and server sides, all rpcs to the controller process use grpc streaming requests. Unlike unary requests, with streaming requests gRPC will notify the server side if a client disconnects.

The pattern used here is:

1. Client sends a single Request proto, which includes enough information for the server to start the request.
1. Server waits for unbounded time before considering the request
1. Upon consideration, if the server decides that the client is not permitted to perform the operation, it sends a single Reply proto with ok_to_proceed = false and terminates the session.
1. Otherwise, the server sends a Reply with ok_to_proceed = true and leaves the connection open.
1. The client does whatever processing is required.
1. When it's done, the client sends the server another Request message indicating that the operation has completed (possibly with additional inforation).
1. The server processes the final Request and terminates the session.

If the stream is connected at any point before the transaction is complete gRPC generates an error. The various classes on our side ensure that both the client and server sides correctly register a failed operation in this case.

In the code, this whole pattern is (perhaps poorly) named a "RequestResult" transaction, indicating that the client sends first a request, then a result message. The generic client and server side implementations of this pattern are RequestResultRpcClient and RequestResultRpcHandler, respectively.

### RPC based central controller

The CentralController implementation that uses gRPC is CentralControllerRpcClient. It talks to a CentralControllerRpcServer which has per-operation controllers.

CentralControllerRpcClient encapsulates a thread that is used to connect to the server and dispatch RPCs. Because it is just a single thread, it's important that this thread is not used for actual operations (such as image rewrites) since that would block the entire RPC system. Thus, all callbacks supplied to a CentralController must inherit from CentralControllerCallback. This encapsulates a Sequence that will actually be used to run the operations. The RpcClient thread is used only for the trivial task of queuing the callback onto the Sequence.

At its core, CentralControllerRpcClient manages a collection of grpc::ClientContexts. Whenever an operation is scheduled through a CentralControllerRpcClient, the created context encapsulates a RequestResultRpcClient, which itself has a grpc::ClientContext at its core. The CentralControllerRpcClient does little more than schedule the callbacks as they come off the work queue (gRPC calls this a CompletionQueue) and shut down all the ClientContexts at exit.

### Starting the server

A true central controller process is started when you configure `ExperimentalCentralControllerPort`. This can be a fixed TCP port or, if prefixed with `unix:`, a UNIX domain socket that will be created for you. For various reasons, forking a process in a portable and reliable way is a pain in the neck. The controller server uses _jefftk's_ `ControllerManager`, which ensures that the controller process is restarted if it crashes, but also dies at process exit. The main gRPC server class is `CentralControllerRpcServer`.

## Non-RPC CentralController implementations

There are two simpler implementations of CentralController; InProcessCentralController and CompatibleCentralController. InProcessCentralController is designed for server processes that do not fork at all, where an RPC system would be wasteful. InProcessCentralController simply encapsulates the per-operation controllers and passes requests directly to them. At the time of writing it was not used directly in mod_pagespeed.

There is also CompatibleCentralController (a subclass of InProcessCentralController) which is used when there is no real CentralController. It implements the CentralController using per-operation controllers that do not require an RPC system (WorkBoundExpensiveOperationController and NamedLockScheduleRewriteController). These implementations are the pre-CentralController code and are generally less sophisticated.





## How we start the server side

## Per-operation controllers



Currently supported operations are:

ScheduleExpensiveOperation

This is used for limiting CPU usage; Child processes should call this before attempting an operation that would burn a lot of CPU, for instance image transcoding. The controller uses this to ensure not too many things are burning CPU at once. Calls to ScheduleExpensiveOperation are (eventually) routed to a ExpensiveOperationController. There are currently two implementations WorkBoundExpensiveOperationController and QueuedExpensiveOperationController.

ScheduleRewrite

This is used to ensure that a given rewrite is only happening once (not multiple redundant times) and more importantly to order the rewrites in order of the most demanding. Calls to ScheduleRewrite are managed by a ScheduleRewriteController instance. There are currently two implementations, PopularityContestScheduleRewriteController and NamedLockScheduleRewriteController.




