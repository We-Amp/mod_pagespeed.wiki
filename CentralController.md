CentralController is a class that abstracts operations that should be performed centrally as opposed to per-process.

The central controller currently supports two operations; ScheduleExpensiveOperation and ScheduleRewrite. Requests for these operations are eventually routed to an ExpensiveOperationController or ScheduleRewriteController, respectively. These will be described in more detail later, but the routing is the interesting part.

An important design consideration is that the underlying controller implementations should not need to be aware of network timeouts and suchlike. If any client disconnect occurs, this should be detected by the network layer and forwarded to the appropriate controller. This frees the underlying controllers from having to worry about client disconnections/crashes, though did result in significant code complexity in the network layer.

To help provide this transactional guarantee, extensive use of RAII is employed. Whenever you successfully start a transaction on the server through a call to a CentralController, some sort of Context is allocated. The Context is your "handle" to the server and you can invoke methods on it to notify the server side of whatever. Then when you are done, delete the Context and the Context ensures that all required notifications will fire.

## How we use gRPC

In order to receive disconnect notifications, all the rpcs to the controller process use grpc streaming requests; gRPC will do both client and server side notifications if a stream disconnects. The pattern used here is:

1. client makes an initial request
1. Server waits for unbounded time before considering the request
1. If the server decides that the client is not permitted to perform the operation, it sends a single reply message with ok_to_proceed = false and terminates the session.
1. Otherwise, the server sends a reply with ok_to_proceed = true and leaves the connection open.
1. The client does whatever it needs to. When it's done, it sends the server a final message indicating that the operation has completed (possibly with additional state).
1. The server processes the final message and terminates the session.

If the stream is connected at any point before the transaction is complete gRPC generates an error. The various classes on our side ensure that both the client and server sides correctly register a failed operation in this case.

In the code, this whole pattern is (perhaps poorly) named a "RequestResult" transaction, indicating that the client sends first a request, then a result message. 

## Simple CentralControllers

There are two simple implementations of CentralController; InProcessCentralController and CompatibleCentralController. InProcessCentralController is designed for server processes that do not fork at all. In that case, the RPC system described below is wasteful. InProcessCentralController instead simply encapsulates the underlying controllers and passes requests directly to them.

CompatibleCentralController is a special-case of InProcessCentralController. It implements the CentralController API but using underlying controller implementations that do not require an RPC system. These implementations (WorkBoundExpensiveOperationController and NamedLockScheduleRewriteController) are re-packagings of the pre-CentralController code and are generally less sophisticated.

## RPC based central controller

The most interesting CentralController implementation is CentralControllerRpcClient. This uses gRPC to connect to an actual central controller which will do all the work for us.

CentralControllerRpcClient encapsulates a thread that is used to connect to the server and dispatch RPCs. However, it's important that this thread is not used for actual operations (such as image rewrites) since that would block the entire system. For this reason, all callbacks supplied to a CentralController must inherit from CentralControllerCallback. This encapsulates a Sequence that will actually be used to run the operations and ensure the RpcHandler thread is only used to queue the callback onto the Sequence.



Essentially the CentralControllerRpcClient manages a collection of grpc::ClientContexts, dispatching to them as 

RequestResultRpcClient


## How we start the server side

## Underlying controllers



Currently supported operations are:

ScheduleExpensiveOperation

This is used for limiting CPU usage; Child processes should call this before attempting an operation that would burn a lot of CPU, for instance image transcoding. The controller uses this to ensure not too many things are burning CPU at once. Calls to ScheduleExpensiveOperation are (eventually) routed to a ExpensiveOperationController. There are currently two implementations WorkBoundExpensiveOperationController and QueuedExpensiveOperationController.

ScheduleRewrite

This is used to ensure that a given rewrite is only happening once (not multiple redundant times) and more importantly to order the rewrites in order of the most demanding. Calls to ScheduleRewrite are managed by a ScheduleRewriteController instance. There are currently two implementations, PopularityContestScheduleRewriteController and NamedLockScheduleRewriteController.




