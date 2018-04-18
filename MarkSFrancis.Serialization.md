<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [BinarySerializer](#T-MarkSFrancis-Serialization-BinarySerializer 'MarkSFrancis.Serialization.BinarySerializer')
  - [Deserialize\`\`1(inputStream)](#M-MarkSFrancis-Serialization-BinarySerializer-Deserialize``1-System-IO-Stream- 'MarkSFrancis.Serialization.BinarySerializer.Deserialize``1(System.IO.Stream)')
  - [Deserialize\`\`1(bytes)](#M-MarkSFrancis-Serialization-BinarySerializer-Deserialize``1-System-Byte[]- 'MarkSFrancis.Serialization.BinarySerializer.Deserialize``1(System.Byte[])')
  - [Serialize\`\`1(value,outputStream)](#M-MarkSFrancis-Serialization-BinarySerializer-Serialize``1-``0,System-IO-Stream- 'MarkSFrancis.Serialization.BinarySerializer.Serialize``1(``0,System.IO.Stream)')
  - [Serialize\`\`1(value)](#M-MarkSFrancis-Serialization-BinarySerializer-Serialize``1-``0- 'MarkSFrancis.Serialization.BinarySerializer.Serialize``1(``0)')
- [ISerializer](#T-MarkSFrancis-Serialization-Interfaces-ISerializer 'MarkSFrancis.Serialization.Interfaces.ISerializer')
  - [Deserialize\`\`1(inputStream)](#M-MarkSFrancis-Serialization-Interfaces-ISerializer-Deserialize``1-System-IO-Stream- 'MarkSFrancis.Serialization.Interfaces.ISerializer.Deserialize``1(System.IO.Stream)')
  - [Serialize\`\`1(value,outputStream)](#M-MarkSFrancis-Serialization-Interfaces-ISerializer-Serialize``1-``0,System-IO-Stream- 'MarkSFrancis.Serialization.Interfaces.ISerializer.Serialize``1(``0,System.IO.Stream)')
- [JsonSerializer](#T-MarkSFrancis-Serialization-JsonSerializer 'MarkSFrancis.Serialization.JsonSerializer')
  - [Deserialize\`\`1(bytes)](#M-MarkSFrancis-Serialization-JsonSerializer-Deserialize``1-System-Byte[]- 'MarkSFrancis.Serialization.JsonSerializer.Deserialize``1(System.Byte[])')
  - [Deserialize\`\`1(inputStream)](#M-MarkSFrancis-Serialization-JsonSerializer-Deserialize``1-System-IO-Stream- 'MarkSFrancis.Serialization.JsonSerializer.Deserialize``1(System.IO.Stream)')
  - [Serialize\`\`1(value)](#M-MarkSFrancis-Serialization-JsonSerializer-Serialize``1-``0- 'MarkSFrancis.Serialization.JsonSerializer.Serialize``1(``0)')
  - [Serialize\`\`1(value,outputStream)](#M-MarkSFrancis-Serialization-JsonSerializer-Serialize``1-``0,System-IO-Stream- 'MarkSFrancis.Serialization.JsonSerializer.Serialize``1(``0,System.IO.Stream)')
- [ObjectExtensions](#T-MarkSFrancis-Serialization-Extensions-ObjectExtensions 'MarkSFrancis.Serialization.Extensions.ObjectExtensions')
  - [DeepCopy\`\`1(valueToCopy)](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-DeepCopy``1-``0- 'MarkSFrancis.Serialization.Extensions.ObjectExtensions.DeepCopy``1(``0)')
  - [Deserialize\`\`1(bytes)](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-Deserialize``1-System-Byte[]- 'MarkSFrancis.Serialization.Extensions.ObjectExtensions.Deserialize``1(System.Byte[])')
  - [Serialize\`\`1(value)](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-Serialize``1-``0- 'MarkSFrancis.Serialization.Extensions.ObjectExtensions.Serialize``1(``0)')
  - [ShallowCopy\`\`1(valueToCopy)](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-ShallowCopy``1-``0- 'MarkSFrancis.Serialization.Extensions.ObjectExtensions.ShallowCopy``1(``0)')
- [XmlSerializer](#T-MarkSFrancis-Serialization-XmlSerializer 'MarkSFrancis.Serialization.XmlSerializer')
  - [#ctor()](#M-MarkSFrancis-Serialization-XmlSerializer-#ctor 'MarkSFrancis.Serialization.XmlSerializer.#ctor')
  - [StreamFactory](#P-MarkSFrancis-Serialization-XmlSerializer-StreamFactory 'MarkSFrancis.Serialization.XmlSerializer.StreamFactory')
  - [CreateSerializer\`\`1()](#M-MarkSFrancis-Serialization-XmlSerializer-CreateSerializer``1 'MarkSFrancis.Serialization.XmlSerializer.CreateSerializer``1')
  - [Deserialize\`\`1(inputStream)](#M-MarkSFrancis-Serialization-XmlSerializer-Deserialize``1-System-IO-Stream- 'MarkSFrancis.Serialization.XmlSerializer.Deserialize``1(System.IO.Stream)')
  - [Deserialize\`\`1(xml)](#M-MarkSFrancis-Serialization-XmlSerializer-Deserialize``1-System-String- 'MarkSFrancis.Serialization.XmlSerializer.Deserialize``1(System.String)')
  - [Serialize\`\`1(value,outputStream)](#M-MarkSFrancis-Serialization-XmlSerializer-Serialize``1-``0,System-IO-Stream- 'MarkSFrancis.Serialization.XmlSerializer.Serialize``1(``0,System.IO.Stream)')
  - [Serialize\`\`1(value)](#M-MarkSFrancis-Serialization-XmlSerializer-Serialize``1-``0- 'MarkSFrancis.Serialization.XmlSerializer.Serialize``1(``0)')

<a name='assembly'></a>
# MarkSFrancis.Serialization [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Serialization-BinarySerializer'></a>
## BinarySerializer [#](#T-MarkSFrancis-Serialization-BinarySerializer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Serialization

##### Summary

Binary serialization for transferring a value and its members to and from a [byte[]](#T-byte[] 'byte[]')

<a name='M-MarkSFrancis-Serialization-BinarySerializer-Deserialize``1-System-IO-Stream-'></a>
### Deserialize\`\`1(inputStream) `method` [#](#M-MarkSFrancis-Serialization-BinarySerializer-Deserialize``1-System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserialize an object from the data in a stream

##### Returns

The value that was deserialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to deserialize the value from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to deserialize |

<a name='M-MarkSFrancis-Serialization-BinarySerializer-Deserialize``1-System-Byte[]-'></a>
### Deserialize\`\`1(bytes) `method` [#](#M-MarkSFrancis-Serialization-BinarySerializer-Deserialize``1-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserialize an object from the data in a [byte[]](#T-byte[] 'byte[]')

##### Returns

The value that was deserialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bytes | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The [byte[]](#T-byte[] 'byte[]') to deserialize the value from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to deserialize |

<a name='M-MarkSFrancis-Serialization-BinarySerializer-Serialize``1-``0,System-IO-Stream-'></a>
### Serialize\`\`1(value,outputStream) `method` [#](#M-MarkSFrancis-Serialization-BinarySerializer-Serialize``1-``0,System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize an object, and append it to a stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to serialize |
| outputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to serialize the value to |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to serialize |

<a name='M-MarkSFrancis-Serialization-BinarySerializer-Serialize``1-``0-'></a>
### Serialize\`\`1(value) `method` [#](#M-MarkSFrancis-Serialization-BinarySerializer-Serialize``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize an object to a [byte[]](#T-byte[] 'byte[]')

##### Returns

`value` serialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to serialize |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to serialize |

<a name='T-MarkSFrancis-Serialization-Interfaces-ISerializer'></a>
## ISerializer [#](#T-MarkSFrancis-Serialization-Interfaces-ISerializer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Serialization.Interfaces

##### Summary

Represents a serializer for objects, such as XML, Json and binary

<a name='M-MarkSFrancis-Serialization-Interfaces-ISerializer-Deserialize``1-System-IO-Stream-'></a>
### Deserialize\`\`1(inputStream) `method` [#](#M-MarkSFrancis-Serialization-Interfaces-ISerializer-Deserialize``1-System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserialize an object from the data in a stream

##### Returns

The value that was deserialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to deserialize the value from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to deserialize |

<a name='M-MarkSFrancis-Serialization-Interfaces-ISerializer-Serialize``1-``0,System-IO-Stream-'></a>
### Serialize\`\`1(value,outputStream) `method` [#](#M-MarkSFrancis-Serialization-Interfaces-ISerializer-Serialize``1-``0,System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize an object, and append it to a stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to serialize |
| outputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to serialize the value to |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to serialize |

<a name='T-MarkSFrancis-Serialization-JsonSerializer'></a>
## JsonSerializer [#](#T-MarkSFrancis-Serialization-JsonSerializer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Serialization

##### Summary

Provides extension methods for serializing and deserializing objects and [byte[]](#T-byte[] 'byte[]')

<a name='M-MarkSFrancis-Serialization-JsonSerializer-Deserialize``1-System-Byte[]-'></a>
### Deserialize\`\`1(bytes) `method` [#](#M-MarkSFrancis-Serialization-JsonSerializer-Deserialize``1-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserializes an object from bytes by converting from UTF-8 bytes to a JSON string, then to `T`

##### Returns

The deserialized value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bytes | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The bytes containing the serialized data |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to deserialized to |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Object is not of type `T` |

<a name='M-MarkSFrancis-Serialization-JsonSerializer-Deserialize``1-System-IO-Stream-'></a>
### Deserialize\`\`1(inputStream) `method` [#](#M-MarkSFrancis-Serialization-JsonSerializer-Deserialize``1-System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserializes the next object from a stream

##### Returns

The deserialized value read from the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to deserialize from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to read |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Object is not of type `T` |

<a name='M-MarkSFrancis-Serialization-JsonSerializer-Serialize``1-``0-'></a>
### Serialize\`\`1(value) `method` [#](#M-MarkSFrancis-Serialization-JsonSerializer-Serialize``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serializes an object to bytes by converting to JSON, then converting the JSON to UTF-8 bytes

##### Returns

The serialized value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The object to serialize |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to serialize |

<a name='M-MarkSFrancis-Serialization-JsonSerializer-Serialize``1-``0,System-IO-Stream-'></a>
### Serialize\`\`1(value,outputStream) `method` [#](#M-MarkSFrancis-Serialization-JsonSerializer-Serialize``1-``0,System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serializes an object and appends it to a stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to write |
| outputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to output the serialized data to |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to write |

<a name='T-MarkSFrancis-Serialization-Extensions-ObjectExtensions'></a>
## ObjectExtensions [#](#T-MarkSFrancis-Serialization-Extensions-ObjectExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Serialization.Extensions

##### Summary

Extensions for [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') related to serialization

<a name='M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-DeepCopy``1-``0-'></a>
### DeepCopy\`\`1(valueToCopy) `method` [#](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-DeepCopy``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deep clones an object

##### Returns

A deep copy of `valueToCopy`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToCopy | [\`\`0](#T-``0 '``0') | The object to serialize |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to serialize |

<a name='M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-Deserialize``1-System-Byte[]-'></a>
### Deserialize\`\`1(bytes) `method` [#](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-Deserialize``1-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserializes an object from bytes by converting from UTF-8 bytes to a JSON string, then to `T`

##### Returns

The deserialized value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bytes | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The bytes containing the serialized data |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to deserialized to |

<a name='M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-Serialize``1-``0-'></a>
### Serialize\`\`1(value) `method` [#](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-Serialize``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serializes an object to bytes by converting to JSON, then converting the JSON to UTF-8 bytes

##### Returns

The serialized value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The object to serialize |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to serialize |

<a name='M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-ShallowCopy``1-``0-'></a>
### ShallowCopy\`\`1(valueToCopy) `method` [#](#M-MarkSFrancis-Serialization-Extensions-ObjectExtensions-ShallowCopy``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Shallow clones an object, copying its members

##### Returns

A shallow copy of `valueToCopy`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToCopy | [\`\`0](#T-``0 '``0') | The object to shallow clone |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to shallow clone |

<a name='T-MarkSFrancis-Serialization-XmlSerializer'></a>
## XmlSerializer [#](#T-MarkSFrancis-Serialization-XmlSerializer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Serialization

##### Summary

XML (Extensible Markup Language) serialization for transferring a value and its members to and from a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

<a name='M-MarkSFrancis-Serialization-XmlSerializer-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Serialization-XmlSerializer-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [XmlSerializer](#T-MarkSFrancis-Serialization-XmlSerializer 'MarkSFrancis.Serialization.XmlSerializer')

##### Parameters

This constructor has no parameters.

<a name='P-MarkSFrancis-Serialization-XmlSerializer-StreamFactory'></a>
### StreamFactory `property` [#](#P-MarkSFrancis-Serialization-XmlSerializer-StreamFactory 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

A factory used to create streams for serialization

<a name='M-MarkSFrancis-Serialization-XmlSerializer-CreateSerializer``1'></a>
### CreateSerializer\`\`1() `method` [#](#M-MarkSFrancis-Serialization-XmlSerializer-CreateSerializer``1 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [XmlSerializer](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.Serialization.XmlSerializer 'System.Xml.Serialization.XmlSerializer') for a given type

##### Returns



##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-MarkSFrancis-Serialization-XmlSerializer-Deserialize``1-System-IO-Stream-'></a>
### Deserialize\`\`1(inputStream) `method` [#](#M-MarkSFrancis-Serialization-XmlSerializer-Deserialize``1-System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserialize an object from the data in a stream

##### Returns

The value that was deserialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to deserialize the value from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to deserialize |

<a name='M-MarkSFrancis-Serialization-XmlSerializer-Deserialize``1-System-String-'></a>
### Deserialize\`\`1(xml) `method` [#](#M-MarkSFrancis-Serialization-XmlSerializer-Deserialize``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Deserialize an object from the data in a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

##### Returns

The value that was deserialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| xml | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') to deserialize the value from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to deserialize |

<a name='M-MarkSFrancis-Serialization-XmlSerializer-Serialize``1-``0,System-IO-Stream-'></a>
### Serialize\`\`1(value,outputStream) `method` [#](#M-MarkSFrancis-Serialization-XmlSerializer-Serialize``1-``0,System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize an object, and append it to a stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to serialize |
| outputStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to serialize the value to |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to serialize |

<a name='M-MarkSFrancis-Serialization-XmlSerializer-Serialize``1-``0-'></a>
### Serialize\`\`1(value) `method` [#](#M-MarkSFrancis-Serialization-XmlSerializer-Serialize``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Serialize an object to a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

##### Returns

`value` serialized

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to serialize |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to serialize |
