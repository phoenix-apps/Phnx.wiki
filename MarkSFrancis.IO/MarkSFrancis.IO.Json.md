<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [JObjectConverter](#T-MarkSFrancis-IO-Json-JObjectConverter 'MarkSFrancis.IO.Json.JObjectConverter')
  - [ChildPropertyDelimiter](#F-MarkSFrancis-IO-Json-JObjectConverter-ChildPropertyDelimiter 'MarkSFrancis.IO.Json.JObjectConverter.ChildPropertyDelimiter')
  - [FromJson(json)](#M-MarkSFrancis-IO-Json-JObjectConverter-FromJson-System-String- 'MarkSFrancis.IO.Json.JObjectConverter.FromJson(System.String)')
  - [FromObject(data)](#M-MarkSFrancis-IO-Json-JObjectConverter-FromObject-System-Object- 'MarkSFrancis.IO.Json.JObjectConverter.FromObject(System.Object)')
  - [FromPropertyDictionary(propertyDictionary)](#M-MarkSFrancis-IO-Json-JObjectConverter-FromPropertyDictionary-System-Collections-Generic-Dictionary{System-String,System-String}- 'MarkSFrancis.IO.Json.JObjectConverter.FromPropertyDictionary(System.Collections.Generic.Dictionary{System.String,System.String})')
  - [ToJson(jObject)](#M-MarkSFrancis-IO-Json-JObjectConverter-ToJson-Newtonsoft-Json-Linq-JObject- 'MarkSFrancis.IO.Json.JObjectConverter.ToJson(Newtonsoft.Json.Linq.JObject)')
  - [ToObject\`\`1(jObject)](#M-MarkSFrancis-IO-Json-JObjectConverter-ToObject``1-Newtonsoft-Json-Linq-JObject- 'MarkSFrancis.IO.Json.JObjectConverter.ToObject``1(Newtonsoft.Json.Linq.JObject)')
  - [ToPropertyDictionary(jObj)](#M-MarkSFrancis-IO-Json-JObjectConverter-ToPropertyDictionary-Newtonsoft-Json-Linq-JObject- 'MarkSFrancis.IO.Json.JObjectConverter.ToPropertyDictionary(Newtonsoft.Json.Linq.JObject)')
- [JsonConverter](#T-MarkSFrancis-IO-Json-JsonConverter 'MarkSFrancis.IO.Json.JsonConverter')
  - [ToJson(data)](#M-MarkSFrancis-IO-Json-JsonConverter-ToJson-System-Object- 'MarkSFrancis.IO.Json.JsonConverter.ToJson(System.Object)')
  - [ToObject\`\`1(json)](#M-MarkSFrancis-IO-Json-JsonConverter-ToObject``1-System-String- 'MarkSFrancis.IO.Json.JsonConverter.ToObject``1(System.String)')
- [JsonReadStream](#T-MarkSFrancis-IO-Json-Streams-JsonReadStream 'MarkSFrancis.IO.Json.Streams.JsonReadStream')
  - [#ctor(stream,closeStreamWhenDisposed)](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-#ctor-System-IO-TextReader,System-Boolean- 'MarkSFrancis.IO.Json.Streams.JsonReadStream.#ctor(System.IO.TextReader,System.Boolean)')
  - [CloseStreamWhenDisposed](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-CloseStreamWhenDisposed 'MarkSFrancis.IO.Json.Streams.JsonReadStream.CloseStreamWhenDisposed')
  - [ReachedEnd](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReachedEnd 'MarkSFrancis.IO.Json.Streams.JsonReadStream.ReachedEnd')
  - [Reader](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-Reader 'MarkSFrancis.IO.Json.Streams.JsonReadStream.Reader')
  - [TextReader](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-TextReader 'MarkSFrancis.IO.Json.Streams.JsonReadStream.TextReader')
  - [Dispose()](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-Dispose 'MarkSFrancis.IO.Json.Streams.JsonReadStream.Dispose')
  - [ReadJObject()](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadJObject 'MarkSFrancis.IO.Json.Streams.JsonReadStream.ReadJObject')
  - [ReadJson()](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadJson 'MarkSFrancis.IO.Json.Streams.JsonReadStream.ReadJson')
  - [ReadObject\`\`1()](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadObject``1 'MarkSFrancis.IO.Json.Streams.JsonReadStream.ReadObject``1')
  - [ReadPropertyDictionary()](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadPropertyDictionary 'MarkSFrancis.IO.Json.Streams.JsonReadStream.ReadPropertyDictionary')
- [JsonWrapper](#T-MarkSFrancis-IO-Json-JsonWrapper 'MarkSFrancis.IO.Json.JsonWrapper')
- [JsonWriteStream](#T-MarkSFrancis-IO-Json-Streams-JsonWriteStream 'MarkSFrancis.IO.Json.Streams.JsonWriteStream')
  - [#ctor(stream,closeStreamWhenDisposed)](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-#ctor-System-IO-TextWriter,System-Boolean- 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.#ctor(System.IO.TextWriter,System.Boolean)')
  - [CloseStreamWhenDisposed](#P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-CloseStreamWhenDisposed 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.CloseStreamWhenDisposed')
  - [TextWriter](#P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-TextWriter 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.TextWriter')
  - [Writer](#P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-Writer 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.Writer')
  - [Dispose()](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-Dispose 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.Dispose')
  - [WriteJObject(jObject)](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteJObject-Newtonsoft-Json-Linq-JObject- 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.WriteJObject(Newtonsoft.Json.Linq.JObject)')
  - [WriteJson()](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteJson-System-String- 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.WriteJson(System.String)')
  - [WriteObject(o)](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteObject-System-Object- 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.WriteObject(System.Object)')
  - [WritePropertyDictionary(data)](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WritePropertyDictionary-System-Collections-Generic-Dictionary{System-String,System-String}- 'MarkSFrancis.IO.Json.Streams.JsonWriteStream.WritePropertyDictionary(System.Collections.Generic.Dictionary{System.String,System.String})')

<a name='assembly'></a>
# MarkSFrancis.IO.Json [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-IO-Json-JObjectConverter'></a>
## JObjectConverter [#](#T-MarkSFrancis-IO-Json-JObjectConverter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Json

##### Summary

Helper methods related to converting [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')s

<a name='F-MarkSFrancis-IO-Json-JObjectConverter-ChildPropertyDelimiter'></a>
### ChildPropertyDelimiter `constants` [#](#F-MarkSFrancis-IO-Json-JObjectConverter-ChildPropertyDelimiter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The string inserted between child and parent properties in a property dictionary

<a name='M-MarkSFrancis-IO-Json-JObjectConverter-FromJson-System-String-'></a>
### FromJson(json) `method` [#](#M-MarkSFrancis-IO-Json-JObjectConverter-FromJson-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert Json to a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Returns

`json` as a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| json | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The json to convert |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [Newtonsoft.Json.JsonReaderException](#T-Newtonsoft-Json-JsonReaderException 'Newtonsoft.Json.JsonReaderException') |  |

<a name='M-MarkSFrancis-IO-Json-JObjectConverter-FromObject-System-Object-'></a>
### FromObject(data) `method` [#](#M-MarkSFrancis-IO-Json-JObjectConverter-FromObject-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize an object to a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Returns

`data` as a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to convert |

<a name='M-MarkSFrancis-IO-Json-JObjectConverter-FromPropertyDictionary-System-Collections-Generic-Dictionary{System-String,System-String}-'></a>
### FromPropertyDictionary(propertyDictionary) `method` [#](#M-MarkSFrancis-IO-Json-JObjectConverter-FromPropertyDictionary-System-Collections-Generic-Dictionary{System-String,System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert a property dictionary to a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Returns

`propertyDictionary` as a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| propertyDictionary | [System.Collections.Generic.Dictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary 'System.Collections.Generic.Dictionary{System.String,System.String}') | The property dictionary to convert |

<a name='M-MarkSFrancis-IO-Json-JObjectConverter-ToJson-Newtonsoft-Json-Linq-JObject-'></a>
### ToJson(jObject) `method` [#](#M-MarkSFrancis-IO-Json-JObjectConverter-ToJson-Newtonsoft-Json-Linq-JObject- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') to a Json string

##### Returns

The serialized `jObject`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| jObject | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | The [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') to serialize |

<a name='M-MarkSFrancis-IO-Json-JObjectConverter-ToObject``1-Newtonsoft-Json-Linq-JObject-'></a>
### ToObject\`\`1(jObject) `method` [#](#M-MarkSFrancis-IO-Json-JObjectConverter-ToObject``1-Newtonsoft-Json-Linq-JObject- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserialize a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') to a `T`

##### Returns

`jObject` deserialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| jObject | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | The [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') to deserialize |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to deserialize to |

<a name='M-MarkSFrancis-IO-Json-JObjectConverter-ToPropertyDictionary-Newtonsoft-Json-Linq-JObject-'></a>
### ToPropertyDictionary(jObj) `method` [#](#M-MarkSFrancis-IO-Json-JObjectConverter-ToPropertyDictionary-Newtonsoft-Json-Linq-JObject- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') to a property dictionary

##### Returns

`jObj` as a property dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| jObj | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | The [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') to convert |

<a name='T-MarkSFrancis-IO-Json-JsonConverter'></a>
## JsonConverter [#](#T-MarkSFrancis-IO-Json-JsonConverter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Json

##### Summary

Provides helpers for converting between json text and objects

<a name='M-MarkSFrancis-IO-Json-JsonConverter-ToJson-System-Object-'></a>
### ToJson(data) `method` [#](#M-MarkSFrancis-IO-Json-JsonConverter-ToJson-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert an object to a json string

##### Returns

`data` serialized to a json string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to serialize to json |

<a name='M-MarkSFrancis-IO-Json-JsonConverter-ToObject``1-System-String-'></a>
### ToObject\`\`1(json) `method` [#](#M-MarkSFrancis-IO-Json-JsonConverter-ToObject``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert a json string to an object

##### Returns

`json` deserialized to an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| json | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The json to convert |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to convert the json to |

<a name='T-MarkSFrancis-IO-Json-Streams-JsonReadStream'></a>
## JsonReadStream [#](#T-MarkSFrancis-IO-Json-Streams-JsonReadStream 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Json.Streams

##### Summary

Provides a way to read a stream containing Json data into a series of objects

<a name='M-MarkSFrancis-IO-Json-Streams-JsonReadStream-#ctor-System-IO-TextReader,System-Boolean-'></a>
### #ctor(stream,closeStreamWhenDisposed) `constructor` [#](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-#ctor-System-IO-TextReader,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [JsonReadStream](#T-MarkSFrancis-IO-Json-Streams-JsonReadStream 'MarkSFrancis.IO.Json.Streams.JsonReadStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.TextReader](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextReader 'System.IO.TextReader') | The stream to read Json from |
| closeStreamWhenDisposed | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to close the stream when this [JsonReadStream](#T-MarkSFrancis-IO-Json-Streams-JsonReadStream 'MarkSFrancis.IO.Json.Streams.JsonReadStream') is disposed |

<a name='P-MarkSFrancis-IO-Json-Streams-JsonReadStream-CloseStreamWhenDisposed'></a>
### CloseStreamWhenDisposed `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-CloseStreamWhenDisposed 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether to close the stream when this is disposed

<a name='P-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReachedEnd'></a>
### ReachedEnd `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReachedEnd 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the end of the stream has been reached

<a name='P-MarkSFrancis-IO-Json-Streams-JsonReadStream-Reader'></a>
### Reader `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-Reader 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The reader used to deserialize json into objects

<a name='P-MarkSFrancis-IO-Json-Streams-JsonReadStream-TextReader'></a>
### TextReader `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonReadStream-TextReader 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The stream from which to get Json data

<a name='M-MarkSFrancis-IO-Json-Streams-JsonReadStream-Dispose'></a>
### Dispose() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dispose of this reader, and close the stream if specified

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadJObject'></a>
### ReadJObject() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadJObject 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Read and deserialize a Json object as a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject')

##### Returns

A [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') representing the Json object read from the stream

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadJson'></a>
### ReadJson() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadJson 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Read but don't deserialize a Json object from the stream, returning it as a raw Json string. The string is validated as Json

##### Returns

A Json string

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadObject``1'></a>
### ReadObject\`\`1() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadObject``1 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Read and deserialize a Json object from the stream as `T`

##### Returns

A deseriliazed object from the stream

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to deserialize to |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Object is not of type `T` |

<a name='M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadPropertyDictionary'></a>
### ReadPropertyDictionary() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonReadStream-ReadPropertyDictionary 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Read a deserialize a Json object from the stream, returning it as a property dictionary instead of an object

##### Returns

A property dictionary, where the key is the name of the property, and the value is the value of that property

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-IO-Json-JsonWrapper'></a>
## JsonWrapper [#](#T-MarkSFrancis-IO-Json-JsonWrapper 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Json

##### Summary

Provides methods for converting between a property dictionary and json

<a name='T-MarkSFrancis-IO-Json-Streams-JsonWriteStream'></a>
## JsonWriteStream [#](#T-MarkSFrancis-IO-Json-Streams-JsonWriteStream 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Json.Streams

##### Summary

Provides a way to write Json data to a stream from a series of objects

<a name='M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-#ctor-System-IO-TextWriter,System-Boolean-'></a>
### #ctor(stream,closeStreamWhenDisposed) `constructor` [#](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-#ctor-System-IO-TextWriter,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [JsonWriteStream](#T-MarkSFrancis-IO-Json-Streams-JsonWriteStream 'MarkSFrancis.IO.Json.Streams.JsonWriteStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.TextWriter](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextWriter 'System.IO.TextWriter') | The stream to write Json to |
| closeStreamWhenDisposed | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to close the stream when this [JsonWriteStream](#T-MarkSFrancis-IO-Json-Streams-JsonWriteStream 'MarkSFrancis.IO.Json.Streams.JsonWriteStream') is disposed |

<a name='P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-CloseStreamWhenDisposed'></a>
### CloseStreamWhenDisposed `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-CloseStreamWhenDisposed 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether to close the stream when this is disposed

<a name='P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-TextWriter'></a>
### TextWriter `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-TextWriter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The stream to write Json data to

<a name='P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-Writer'></a>
### Writer `property` [#](#P-MarkSFrancis-IO-Json-Streams-JsonWriteStream-Writer 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The writer used to serialize objects to json

<a name='M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-Dispose'></a>
### Dispose() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dispose of this writer, and close the stream if specified

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteJObject-Newtonsoft-Json-Linq-JObject-'></a>
### WriteJObject(jObject) `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteJObject-Newtonsoft-Json-Linq-JObject- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize and write a [JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') as Json

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| jObject | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | The object to write to the stream |

<a name='M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteJson-System-String-'></a>
### WriteJson() `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteJson-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write Json text to the stream after validating that it is valid Json

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteObject-System-Object-'></a>
### WriteObject(o) `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WriteObject-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize and write an object as Json

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| o | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to write to the stream |

<a name='M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WritePropertyDictionary-System-Collections-Generic-Dictionary{System-String,System-String}-'></a>
### WritePropertyDictionary(data) `method` [#](#M-MarkSFrancis-IO-Json-Streams-JsonWriteStream-WritePropertyDictionary-System-Collections-Generic-Dictionary{System-String,System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize, then write a property dictionary as Json

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.Dictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary 'System.Collections.Generic.Dictionary{System.String,System.String}') | The property dictionary to write |
