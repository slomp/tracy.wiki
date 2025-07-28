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

The client then prepares a `QueueType::CallstackSample` message with the timestamp, thread-id, and the entire back-trace (note that the number of call-stack frames is pre-pended in the `trace` payload).