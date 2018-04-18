<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ThreadedReader\`1](#T-MarkSFrancis-IO-Threaded-ThreadedReader`1 'MarkSFrancis.IO.Threaded.ThreadedReader`1')
  - [#ctor(readFunc,lookAheadCount,sleepTime)](#M-MarkSFrancis-IO-Threaded-ThreadedReader`1-#ctor-System-Func{`0},System-Int32,System-Int32- 'MarkSFrancis.IO.Threaded.ThreadedReader`1.#ctor(System.Func{`0},System.Int32,System.Int32)')
  - [_errorOccured](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_errorOccured 'MarkSFrancis.IO.Threaded.ThreadedReader`1._errorOccured')
  - [_manualReadNext](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNext 'MarkSFrancis.IO.Threaded.ThreadedReader`1._manualReadNext')
  - [_manualReadNextSyncContext](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNextSyncContext 'MarkSFrancis.IO.Threaded.ThreadedReader`1._manualReadNextSyncContext')
  - [_safeExit](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_safeExit 'MarkSFrancis.IO.Threaded.ThreadedReader`1._safeExit')
  - [CachedCount](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-CachedCount 'MarkSFrancis.IO.Threaded.ThreadedReader`1.CachedCount')
  - [LookAheadCount](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-LookAheadCount 'MarkSFrancis.IO.Threaded.ThreadedReader`1.LookAheadCount')
  - [ReadNext](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-ReadNext 'MarkSFrancis.IO.Threaded.ThreadedReader`1.ReadNext')
  - [SleepTime](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-SleepTime 'MarkSFrancis.IO.Threaded.ThreadedReader`1.SleepTime')
  - [Dispose()](#M-MarkSFrancis-IO-Threaded-ThreadedReader`1-Dispose 'MarkSFrancis.IO.Threaded.ThreadedReader`1.Dispose')
  - [Read()](#M-MarkSFrancis-IO-Threaded-ThreadedReader`1-Read 'MarkSFrancis.IO.Threaded.ThreadedReader`1.Read')
- [ThreadedWriter\`1](#T-MarkSFrancis-IO-Threaded-ThreadedWriter`1 'MarkSFrancis.IO.Threaded.ThreadedWriter`1')
  - [#ctor(writeFunc,writeQueueCount,sleepTime)](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-#ctor-System-Action{`0},System-Int32,System-Int32- 'MarkSFrancis.IO.Threaded.ThreadedWriter`1.#ctor(System.Action{`0},System.Int32,System.Int32)')
  - [_error](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_error 'MarkSFrancis.IO.Threaded.ThreadedWriter`1._error')
  - [_errorSyncContext](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_errorSyncContext 'MarkSFrancis.IO.Threaded.ThreadedWriter`1._errorSyncContext')
  - [_safeExit](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_safeExit 'MarkSFrancis.IO.Threaded.ThreadedWriter`1._safeExit')
  - [SleepTime](#P-MarkSFrancis-IO-Threaded-ThreadedWriter`1-SleepTime 'MarkSFrancis.IO.Threaded.ThreadedWriter`1.SleepTime')
  - [WriteQueueCount](#P-MarkSFrancis-IO-Threaded-ThreadedWriter`1-WriteQueueCount 'MarkSFrancis.IO.Threaded.ThreadedWriter`1.WriteQueueCount')
  - [Dispose(finishWriting)](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Dispose-System-Boolean- 'MarkSFrancis.IO.Threaded.ThreadedWriter`1.Dispose(System.Boolean)')
  - [Dispose()](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Dispose 'MarkSFrancis.IO.Threaded.ThreadedWriter`1.Dispose')
  - [Write(valueToWrite)](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Write-`0- 'MarkSFrancis.IO.Threaded.ThreadedWriter`1.Write(`0)')

<a name='assembly'></a>
# MarkSFrancis.IO.Threaded [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-IO-Threaded-ThreadedReader`1'></a>
## ThreadedReader\`1 [#](#T-MarkSFrancis-IO-Threaded-ThreadedReader`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Threaded

##### Summary

A threaded reader which reads ahead on a seperate thread, caching records ready for consumption

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to read |

<a name='M-MarkSFrancis-IO-Threaded-ThreadedReader`1-#ctor-System-Func{`0},System-Int32,System-Int32-'></a>
### #ctor(readFunc,lookAheadCount,sleepTime) `constructor` [#](#M-MarkSFrancis-IO-Threaded-ThreadedReader`1-#ctor-System-Func{`0},System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| readFunc | [System.Func{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0}') |  |
| lookAheadCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of values to cache |
| sleepTime | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | How long in ms to sleep if the look ahead is full, and no tasks are waiting |

<a name='F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_errorOccured'></a>
### _errorOccured `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_errorOccured 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether an error has occured with the reading thread

<a name='F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNext'></a>
### _manualReadNext `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNext 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of times that a manual read has been requested. This only happens if the user has emptied the cache. Lock [_manualReadNextSyncContext](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNextSyncContext 'MarkSFrancis.IO.Threaded.ThreadedReader`1._manualReadNextSyncContext') before accessing this member

<a name='F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNextSyncContext'></a>
### _manualReadNextSyncContext `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNextSyncContext 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The sync context for [_manualReadNext](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_manualReadNext 'MarkSFrancis.IO.Threaded.ThreadedReader`1._manualReadNext')

<a name='F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_safeExit'></a>
### _safeExit `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedReader`1-_safeExit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the parent thread has asked to have the read thread exit

<a name='P-MarkSFrancis-IO-Threaded-ThreadedReader`1-CachedCount'></a>
### CachedCount `property` [#](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-CachedCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of items currently cached

<a name='P-MarkSFrancis-IO-Threaded-ThreadedReader`1-LookAheadCount'></a>
### LookAheadCount `property` [#](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-LookAheadCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The maximum number of items to cache

<a name='P-MarkSFrancis-IO-Threaded-ThreadedReader`1-ReadNext'></a>
### ReadNext `property` [#](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-ReadNext 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether to read the next value

<a name='P-MarkSFrancis-IO-Threaded-ThreadedReader`1-SleepTime'></a>
### SleepTime `property` [#](#P-MarkSFrancis-IO-Threaded-ThreadedReader`1-SleepTime 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of milliseconds to sleep if the cache is full, or if the main thread is waiting for an entry in the cache

<a name='M-MarkSFrancis-IO-Threaded-ThreadedReader`1-Dispose'></a>
### Dispose() `method` [#](#M-MarkSFrancis-IO-Threaded-ThreadedReader`1-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Cleans up the reading resource thread, finishing any currently active reads, then safely exits the reading thread

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Threaded-ThreadedReader`1-Read'></a>
### Read() `method` [#](#M-MarkSFrancis-IO-Threaded-ThreadedReader`1-Read 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Read the next object

##### Returns

The object read from the data source

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-IO-Threaded-ThreadedWriter`1'></a>
## ThreadedWriter\`1 [#](#T-MarkSFrancis-IO-Threaded-ThreadedWriter`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Threaded

##### Summary

A threaded writer which writes behind on a seperate thread, caching records ready for writing

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to write |

<a name='M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-#ctor-System-Action{`0},System-Int32,System-Int32-'></a>
### #ctor(writeFunc,writeQueueCount,sleepTime) `constructor` [#](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-#ctor-System-Action{`0},System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writeFunc | [System.Action{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{`0}') |  |
| writeQueueCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum size of the write queue. If this is exceeded, write will be paused whilst waiting for space in the queue to add the new entry |
| sleepTime | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | How long in ms to sleep if there are no queued tasks |

<a name='F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_error'></a>
### _error `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_error 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The most recent writing error. This will be thrown either when the object is disposed, or when the next write is called. Lock [_errorSyncContext](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_errorSyncContext 'MarkSFrancis.IO.Threaded.ThreadedWriter`1._errorSyncContext') before accessing this member

<a name='F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_errorSyncContext'></a>
### _errorSyncContext `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_errorSyncContext 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The sync context for [_error](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_error 'MarkSFrancis.IO.Threaded.ThreadedWriter`1._error')

<a name='F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_safeExit'></a>
### _safeExit `constants` [#](#F-MarkSFrancis-IO-Threaded-ThreadedWriter`1-_safeExit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the parent thread has asked to have the write thread exit

<a name='P-MarkSFrancis-IO-Threaded-ThreadedWriter`1-SleepTime'></a>
### SleepTime `property` [#](#P-MarkSFrancis-IO-Threaded-ThreadedWriter`1-SleepTime 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of milliseconds to sleep if the cache is empty

<a name='P-MarkSFrancis-IO-Threaded-ThreadedWriter`1-WriteQueueCount'></a>
### WriteQueueCount `property` [#](#P-MarkSFrancis-IO-Threaded-ThreadedWriter`1-WriteQueueCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The maximum number of items to cache

<a name='M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Dispose-System-Boolean-'></a>
### Dispose(finishWriting) `method` [#](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Dispose-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Optionally finishes writing to the output stream any pending output, and then safely exits all background threads

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| finishWriting | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to finish writing to all background threads |

<a name='M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Dispose'></a>
### Dispose() `method` [#](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Disposes the object, finishing writing to the output first

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Write-`0-'></a>
### Write(valueToWrite) `method` [#](#M-MarkSFrancis-IO-Threaded-ThreadedWriter`1-Write-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write the object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToWrite | [\`0](#T-`0 '`0') | The value to write |
