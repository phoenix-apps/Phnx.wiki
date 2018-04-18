<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [MemoryStreamFactory](#T-MarkSFrancis-IO-Factories-MemoryStreamFactory 'MarkSFrancis.IO.Factories.MemoryStreamFactory')
  - [#ctor()](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-#ctor 'MarkSFrancis.IO.Factories.MemoryStreamFactory.#ctor')
  - [#ctor()](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-#ctor-System-Text-Encoding- 'MarkSFrancis.IO.Factories.MemoryStreamFactory.#ctor(System.Text.Encoding)')
  - [DefaultEncoding](#P-MarkSFrancis-IO-Factories-MemoryStreamFactory-DefaultEncoding 'MarkSFrancis.IO.Factories.MemoryStreamFactory.DefaultEncoding')
  - [Create()](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create 'MarkSFrancis.IO.Factories.MemoryStreamFactory.Create')
  - [Create(data)](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-String- 'MarkSFrancis.IO.Factories.MemoryStreamFactory.Create(System.String)')
  - [Create(data,encoding)](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-String,System-Text-Encoding- 'MarkSFrancis.IO.Factories.MemoryStreamFactory.Create(System.String,System.Text.Encoding)')
  - [Create(data)](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.IO.Factories.MemoryStreamFactory.Create(System.Collections.Generic.IEnumerable{System.String})')
  - [Create(data,delimiter)](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String},System-String- 'MarkSFrancis.IO.Factories.MemoryStreamFactory.Create(System.Collections.Generic.IEnumerable{System.String},System.String)')
  - [Create(data,delimiter,encoding)](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String},System-String,System-Text-Encoding- 'MarkSFrancis.IO.Factories.MemoryStreamFactory.Create(System.Collections.Generic.IEnumerable{System.String},System.String,System.Text.Encoding)')
- [StreamExtensions](#T-MarkSFrancis-IO-Extensions-StreamExtensions 'MarkSFrancis.IO.Extensions.StreamExtensions')
  - [ReachedEnd(stream)](#M-MarkSFrancis-IO-Extensions-StreamExtensions-ReachedEnd-System-IO-Stream- 'MarkSFrancis.IO.Extensions.StreamExtensions.ReachedEnd(System.IO.Stream)')
  - [ReachedEnd(reader)](#M-MarkSFrancis-IO-Extensions-StreamExtensions-ReachedEnd-System-IO-TextReader- 'MarkSFrancis.IO.Extensions.StreamExtensions.ReachedEnd(System.IO.TextReader)')
  - [ReadToEnd(stream)](#M-MarkSFrancis-IO-Extensions-StreamExtensions-ReadToEnd-System-IO-Stream- 'MarkSFrancis.IO.Extensions.StreamExtensions.ReadToEnd(System.IO.Stream)')

<a name='assembly'></a>
# MarkSFrancis.IO [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-IO-Factories-MemoryStreamFactory'></a>
## MemoryStreamFactory [#](#T-MarkSFrancis-IO-Factories-MemoryStreamFactory 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Factories

##### Summary

A factory for creating new instances of [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream')

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an instance of [MemoryStreamFactory](#T-MarkSFrancis-IO-Factories-MemoryStreamFactory 'MarkSFrancis.IO.Factories.MemoryStreamFactory') with a default encoding of [UTF8](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding.UTF8 'System.Text.Encoding.UTF8')

##### Parameters

This constructor has no parameters.

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-#ctor-System-Text-Encoding-'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-#ctor-System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an instance of [MemoryStreamFactory](#T-MarkSFrancis-IO-Factories-MemoryStreamFactory 'MarkSFrancis.IO.Factories.MemoryStreamFactory') with a custom default encoding

##### Parameters

This constructor has no parameters.

<a name='P-MarkSFrancis-IO-Factories-MemoryStreamFactory-DefaultEncoding'></a>
### DefaultEncoding `property` [#](#P-MarkSFrancis-IO-Factories-MemoryStreamFactory-DefaultEncoding 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default encoding to use when creating new streams

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create'></a>
### Create() `method` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new empty [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream')

##### Returns

A new empty [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream')

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-String-'></a>
### Create(data) `method` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') encoded using the [DefaultEncoding](#P-MarkSFrancis-IO-Factories-MemoryStreamFactory-DefaultEncoding 'MarkSFrancis.IO.Factories.MemoryStreamFactory.DefaultEncoding')

##### Returns

A new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') encoded using the [DefaultEncoding](#P-MarkSFrancis-IO-Factories-MemoryStreamFactory-DefaultEncoding 'MarkSFrancis.IO.Factories.MemoryStreamFactory.DefaultEncoding')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to populate the new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with |

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-String,System-Text-Encoding-'></a>
### Create(data,encoding) `method` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-String,System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

##### Returns

A new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to populate the new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The encoding to use to load `data` into the new stream |

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String}-'></a>
### Create(data) `method` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1'). The records will be delimited by [NewLine](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Environment.NewLine 'System.Environment.NewLine')

##### Returns

A new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of the data in `data` delimited by an [NewLine](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Environment.NewLine 'System.Environment.NewLine')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The data to populate the new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with |

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String},System-String-'></a>
### Create(data,delimiter) `method` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1'). The records will be delimited by `delimiter`

##### Returns

A new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of the data in `data` delimited by `delimiter`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The data to populate the new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with |
| delimiter | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The delimiter to use between each record |

<a name='M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String},System-String,System-Text-Encoding-'></a>
### Create(data,delimiter,encoding) `method` [#](#M-MarkSFrancis-IO-Factories-MemoryStreamFactory-Create-System-Collections-Generic-IEnumerable{System-String},System-String,System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1'). The records will be delimited by `delimiter`

##### Returns

A new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with an encoded [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of the data in `data` delimited by `delimiter`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The data to populate the new [MemoryStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.MemoryStream 'System.IO.MemoryStream') with |
| delimiter | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The delimiter to use between each record |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The encoding to use to load each record in `data`, and the delimiter(s) into the new stream |

<a name='T-MarkSFrancis-IO-Extensions-StreamExtensions'></a>
## StreamExtensions [#](#T-MarkSFrancis-IO-Extensions-StreamExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.IO.Extensions

##### Summary

Extensions for [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') and [TextReader](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextReader 'System.IO.TextReader')

<a name='M-MarkSFrancis-IO-Extensions-StreamExtensions-ReachedEnd-System-IO-Stream-'></a>
### ReachedEnd(stream) `method` [#](#M-MarkSFrancis-IO-Extensions-StreamExtensions-ReachedEnd-System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether this stream has been read to the end

##### Returns

Whether this stream has been read to the end

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to check |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | An I/O error occurs |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Methods were called after the stream was closed |

<a name='M-MarkSFrancis-IO-Extensions-StreamExtensions-ReachedEnd-System-IO-TextReader-'></a>
### ReachedEnd(reader) `method` [#](#M-MarkSFrancis-IO-Extensions-StreamExtensions-ReachedEnd-System-IO-TextReader- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether this text reader has been read to the end

##### Returns

Whether this text reader has been read to the end

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [System.IO.TextReader](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextReader 'System.IO.TextReader') | The text reader to check |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | An I/O error occurs |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Methods were called after the text reader was closed |

<a name='M-MarkSFrancis-IO-Extensions-StreamExtensions-ReadToEnd-System-IO-Stream-'></a>
### ReadToEnd(stream) `method` [#](#M-MarkSFrancis-IO-Extensions-StreamExtensions-ReadToEnd-System-IO-Stream- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Read to the end of the current stream, and return all the data read

##### Returns

A [byte](#T-byte 'byte') containing all the data read from the `stream`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to read all data from |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | An I/O error occurs |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Methods were called after the stream was closed |
