## Client

A breakdown/study of the following code:  
https://github.com/wolfpld/tracy/blob/9d3c02686fbe125833914eb333503af0a223b0fb/public/client/TracySysTrace.cpp#L208-L228
```cpp
    case 0xdef2fe46:    // StackWalk Guid
        if( hdr.EventDescriptor.Opcode == 32 )
        {
            const auto sw = (const StackWalkEvent*)record->UserData;
            if( sw->stackProcess == s_pid )
            {
                const uint64_t sz = ( record->UserDataLength - 16 ) / 8;
                if( sz > 0 )
                {
                    auto trace = (uint64_t*)tracy_malloc( ( 1 + sz ) * sizeof( uint64_t ) );
                    memcpy( trace, &sz, sizeof( uint64_t ) );
                    memcpy( trace+1, sw->stack, sizeof( uint64_t ) * sz );
                    TracyLfqPrepare( QueueType::CallstackSample );
                    MemWrite( &item->callstackSampleFat.time, sw->eventTimeStamp );
                    MemWrite( &item->callstackSampleFat.thread, sw->stackThread );
                    MemWrite( &item->callstackSampleFat.ptr, (uint64_t)trace );
                    TracyLfqCommit;
                }
            }
        }
        break;
```

The "StackWalk Guid" (`0xdef2fe46`) above comes from the "Windows Kernel Trace" (ETW) Provider GUID, and the associated event (Opcode 32) corresponds to a `StackWalk_Event`:  
https://github.com/jdu2600/Windows10EtwEvents/blob/8a8a66f7a4becc0cabaa1640d4e874f7a75af3da/mof/Windows_Kernel_Trace.tsv#L500

| Provider | GUID | Event ID | Version | Event Data Layout |
| -------- | ---- | -------- | ------- | ----------------- |
| Windows Kernel Trace | `{def2fe46-7bd6-4b80-bd94-f57fe20d0ce3}` | 32 | 2 | `StackWalk_Event(UInt64 EventTimeStamp, UInt32 StackProcess, UInt32 StackThread, UInt32 Stack1, ..., UInt32 Stack32)` |

The cast of the raw event data (`UserData`) to the `StackWalkEvent` type in the snippet is just an "overlay" helper struct over the data layout of the event in question:
```
struct StackWalkEvent
{
    uint64_t eventTimeStamp;
    uint32_t stackProcess;
    uint32_t stackThread;
    uint64_t stack[192];
};
```
> NOTE: the choice for the upper limit of 192 "stack" frames is seemingly arbitrary.

The StackWalk size (`sz`) is the number of call-stack frames in the back-trace. From the total size of the event record (`UserDataLength`), a total of 16 bytes is subtracted (8 bytes from `eventTimeStamp`, plus 4 bytes each for `stackProcess` and `stackThread`). The remaining data length is divided by 8, since each call-stack frame is 8 bytes (in a 64-bit system).

The client then prepares a `QueueType::CallstackSample` message with the timestamp, thread-id, and a _pointer_ to the back-trace. Note that `trace` is a **copy** of the back-trace, **pre-pended** with the number of call-stack frames in it, and stored in the **heap** via `tracy_malloc()`.

This message is not sent immediately to the server, but is instead deferred to further processing by the client at a later time:  
https://github.com/wolfpld/tracy/blob/9d3c02686fbe125833914eb333503af0a223b0fb/public/client/TracyProfiler.cpp#L2529-L2540
```cpp
                    case QueueType::CallstackSample:
                    case QueueType::CallstackSampleContextSwitch:
                    {
                        ptr = MemRead<uint64_t>( &item->callstackSampleFat.ptr );
                        SendCallstackPayload64( ptr );
                        tracy_free_fast( (void*)ptr );
                        int64_t t = MemRead<int64_t>( &item->callstackSampleFat.time );
                        int64_t dt = t - refCtx;
                        refCtx = t;
                        MemWrite( &item->callstackSampleFat.time, dt );
                        break;
                    }
```
> This client-side processing prior to sending the message to the server can be a bit confusing at first. This is because messages processed in this `switch` statement will be appended to a network buffer, which, when full, is sent to the server. The [`AppendData()` call _after_ the switch statement](https://github.com/wolfpld/tracy/blob/9d3c02686fbe125833914eb333503af0a223b0fb/public/client/TracyProfiler.cpp#L2723) writes a copy of the processed message to the network buffer. Even more confusing is the call to `SendCallstackPayload64()` during processing: it won't send any data, and will instead append a chunk of data to the network buffer such that it will be placed _**immediately before**_ the current message being processed is placed (via `AppendData()`) in the network buffer.

So, what ultimately is sent to the server is a `QueueType::CallstackPayload` message immediately before its corresponding `QueueType::CallstackSample` message. The `CallstackPayload` contains the **entire** back-trace, while the `CallstackSample` contains contextual information about it (timestamp and thread-id, along with the _pointer_ that was allocated on the heap to hold a copy of the back-trace when the StackWalk event was notified).

> I need to investigate further, but I think that the server may use this "client pointer" as a cheap way to refer to the entire back-trace during client queries. Once the client responds to all server queries related to a back-trace, the client can then finally release the heap memory that it allocated for it.

## Server

The server will eventually receive these network messages and dispatch them for processing via `Worker::DispatchProcess()`.

In the case of `QueueType::CallstackPayload`, processing happens in `AddCallstackPayload()`, which is guaranteed to happen before the corresponding `QueueType::CallstackSample` has been processed. The back-trace payload is stored in a `VarArray<CallstackFrameId>`, which is wrapper-container for a `(ptr, size)` array that also computes and stores a hash of the data. The data-type `CallstackFrameId` is, for all intents and purposes, just a `uint64_t` which corresponds to a call-stack frame (address) in the client. The back-trace is placed on a cache, and the "cached index" is then stored to process the subsequent `QueueType::CallstackSample` message that is pending. This is also where individual call-stack frame queries are sent to the client. The call-stack frames are also cached to avoid flooding the client with redundant queries.

> Maybe it's just me, but I find confusing [the way the `VarArray` is constructed with placement-new](https://github.com/wolfpld/tracy/blob/9d3c02686fbe125833914eb333503af0a223b0fb/server/TracyWorker.cpp#L4015-L4028): the payload is copied immediately _before_ where the `VarArray` will be ultimately constructed. I am more accustomed to payload data being copied _after_ the placeholder for the enclosing struct (as below). Is this just personal preference, or are there advantages to pre-pending?
> ```cpp
>    auto data = (CallstackFrameId*)(mem + sizeof( VarArray<CallstackFrameId> ));
>    auto src = (uint64_t*)_data;
>    for( size_t i=0; i<sz; i++ )
>        data[i] = PackPointer( src[i] );
>    new (mem) VarArray<CallstackFrameId>( sz, data );
> ```

In the case of `QueueType::CallstackSample`, processing happens in `Worker::ProcessCallstackSample()`. Some interesting processing happens there, related to per-thread call-stack merging based on timestamps (I think it's merging call-stack samples that happens consecutively?). No queries are generated by the server to the client at this time (but I may be wrong).
