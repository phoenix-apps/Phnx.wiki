<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ErrorFactoryExtensions](#T-MarkSFrancis-Data-Extensions-ErrorFactoryExtensions 'MarkSFrancis.Data.Extensions.ErrorFactoryExtensions')
  - [CannotSetValue(factory)](#M-MarkSFrancis-Data-Extensions-ErrorFactoryExtensions-CannotSetValue-MarkSFrancis-ErrorFactory- 'MarkSFrancis.Data.Extensions.ErrorFactoryExtensions.CannotSetValue(MarkSFrancis.ErrorFactory)')
- [Escaped](#T-MarkSFrancis-Data-Escaped 'MarkSFrancis.Data.Escaped')
  - [Escape(textToEscape,escapeChar,escapeTheseChars)](#M-MarkSFrancis-Data-Escaped-Escape-System-String,System-Char,System-Char[]- 'MarkSFrancis.Data.Escaped.Escape(System.String,System.Char,System.Char[])')
  - [Unescape(escapedText,escapeChar,escapedTheseChars)](#M-MarkSFrancis-Data-Escaped-Unescape-System-String,System-Char,System-Char[]- 'MarkSFrancis.Data.Escaped.Unescape(System.String,System.Char,System.Char[])')
- [IPrimaryKeyDataModel\`1](#T-MarkSFrancis-Data-IPrimaryKeyDataModel`1 'MarkSFrancis.Data.IPrimaryKeyDataModel`1')
  - [Id](#P-MarkSFrancis-Data-IPrimaryKeyDataModel`1-Id 'MarkSFrancis.Data.IPrimaryKeyDataModel`1.Id')
- [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1')
  - [#ctor(getFunction)](#M-MarkSFrancis-Data-LazyLoad-Lazy`1-#ctor-System-Func{`0}- 'MarkSFrancis.Data.LazyLoad.Lazy`1.#ctor(System.Func{`0})')
  - [#ctor(getFunction,setFunction)](#M-MarkSFrancis-Data-LazyLoad-Lazy`1-#ctor-System-Func{`0},System-Action{`0}- 'MarkSFrancis.Data.LazyLoad.Lazy`1.#ctor(System.Func{`0},System.Action{`0})')
  - [CanSet](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-CanSet 'MarkSFrancis.Data.LazyLoad.Lazy`1.CanSet')
  - [Value](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-Value 'MarkSFrancis.Data.LazyLoad.Lazy`1.Value')
  - [ValueChangedInLife](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueChangedInLife 'MarkSFrancis.Data.LazyLoad.Lazy`1.ValueChangedInLife')
  - [ClearCache()](#M-MarkSFrancis-Data-LazyLoad-Lazy`1-ClearCache 'MarkSFrancis.Data.LazyLoad.Lazy`1.ClearCache')
- [LazyData\`2](#T-MarkSFrancis-Data-LazyLoad-LazyData`2 'MarkSFrancis.Data.LazyLoad.LazyData`2')
  - [#ctor(getSingleFromDatabase)](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-#ctor-System-Func{`0,`1}- 'MarkSFrancis.Data.LazyLoad.LazyData`2.#ctor(System.Func{`0,`1})')
  - [CachedCount](#P-MarkSFrancis-Data-LazyLoad-LazyData`2-CachedCount 'MarkSFrancis.Data.LazyLoad.LazyData`2.CachedCount')
  - [AddOrUpdate(entry)](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-AddOrUpdate-`1- 'MarkSFrancis.Data.LazyLoad.LazyData`2.AddOrUpdate(`1)')
  - [Clear()](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-Clear 'MarkSFrancis.Data.LazyLoad.LazyData`2.Clear')
  - [Get(id)](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-Get-`0- 'MarkSFrancis.Data.LazyLoad.LazyData`2.Get(`0)')
  - [Remove(id)](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-Remove-`0- 'MarkSFrancis.Data.LazyLoad.LazyData`2.Remove(`0)')
- [LazyDatabase](#T-MarkSFrancis-Data-LazyLoad-LazyDatabase 'MarkSFrancis.Data.LazyLoad.LazyDatabase')
  - [TotalItemsCachedCount](#P-MarkSFrancis-Data-LazyLoad-LazyDatabase-TotalItemsCachedCount 'MarkSFrancis.Data.LazyLoad.LazyDatabase.TotalItemsCachedCount')
  - [AddOrUpdate\`\`2(id,value)](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-AddOrUpdate``2-``0,``1- 'MarkSFrancis.Data.LazyLoad.LazyDatabase.AddOrUpdate``2(``0,``1)')
  - [Clear(tableType)](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Clear-System-Type- 'MarkSFrancis.Data.LazyLoad.LazyDatabase.Clear(System.Type)')
  - [Clear()](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Clear 'MarkSFrancis.Data.LazyLoad.LazyDatabase.Clear')
  - [Get\`\`2(id,load)](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Get``2-``0,System-Func{``0,``1}- 'MarkSFrancis.Data.LazyLoad.LazyDatabase.Get``2(``0,System.Func{``0,``1})')
  - [Remove\`\`2(id)](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Remove``2-``0- 'MarkSFrancis.Data.LazyLoad.LazyDatabase.Remove``2(``0)')
  - [TableItemsCachedCount(tableType)](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-TableItemsCachedCount-System-Type- 'MarkSFrancis.Data.LazyLoad.LazyDatabase.TableItemsCachedCount(System.Type)')
- [ValueCachedEvent](#T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueCachedEvent 'MarkSFrancis.Data.LazyLoad.Lazy`1.ValueCachedEvent')
- [ValueGetEvent](#T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueGetEvent 'MarkSFrancis.Data.LazyLoad.Lazy`1.ValueGetEvent')
- [ValueSetEvent](#T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueSetEvent 'MarkSFrancis.Data.LazyLoad.Lazy`1.ValueSetEvent')

<a name='assembly'></a>
# MarkSFrancis.Data [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Data-Extensions-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-Data-Extensions-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.Extensions

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='M-MarkSFrancis-Data-Extensions-ErrorFactoryExtensions-CannotSetValue-MarkSFrancis-ErrorFactory-'></a>
### CannotSetValue(factory) `method` [#](#M-MarkSFrancis-Data-Extensions-ErrorFactoryExtensions-CannotSetValue-MarkSFrancis-ErrorFactory- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an error to describe that the value/ property cannot be set as the operation is not supported

##### Returns

A [NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') describing that a value cannot be set

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The factory to extend |

<a name='T-MarkSFrancis-Data-Escaped'></a>
## Escaped [#](#T-MarkSFrancis-Data-Escaped 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data

##### Summary

Generate escaped, or unescaped data such as escaping commas or speech marks in csv files

<a name='M-MarkSFrancis-Data-Escaped-Escape-System-String,System-Char,System-Char[]-'></a>
### Escape(textToEscape,escapeChar,escapeTheseChars) `method` [#](#M-MarkSFrancis-Data-Escaped-Escape-System-String,System-Char,System-Char[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Escapes certain characters within text using an escape character

##### Returns

The escaped string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textToEscape | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to escape |
| escapeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The character to use when escaping |
| escapeTheseChars | [System.Char[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char[] 'System.Char[]') | The characters that will be escaped |

<a name='M-MarkSFrancis-Data-Escaped-Unescape-System-String,System-Char,System-Char[]-'></a>
### Unescape(escapedText,escapeChar,escapedTheseChars) `method` [#](#M-MarkSFrancis-Data-Escaped-Unescape-System-String,System-Char,System-Char[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Unescapes certain characters within text, removing an escape character where appropriate

##### Returns

The restored (unescaped) string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| escapedText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to unescape |
| escapeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The character that's been used when escaping |
| escapedTheseChars | [System.Char[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char[] 'System.Char[]') | The characters that have be escaped |

<a name='T-MarkSFrancis-Data-IPrimaryKeyDataModel`1'></a>
## IPrimaryKeyDataModel\`1 [#](#T-MarkSFrancis-Data-IPrimaryKeyDataModel`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data

##### Summary

A data model with a single primary key

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of primary key |

<a name='P-MarkSFrancis-Data-IPrimaryKeyDataModel`1-Id'></a>
### Id `property` [#](#P-MarkSFrancis-Data-IPrimaryKeyDataModel`1-Id 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The primary key for this data model

<a name='T-MarkSFrancis-Data-LazyLoad-Lazy`1'></a>
## Lazy\`1 [#](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.LazyLoad

##### Summary

Lazy loading for a property, with the option to set and get its value

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-MarkSFrancis-Data-LazyLoad-Lazy`1-#ctor-System-Func{`0}-'></a>
### #ctor(getFunction) `constructor` [#](#M-MarkSFrancis-Data-LazyLoad-Lazy`1-#ctor-System-Func{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new read-only [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') using a function to load the data from an external source when requested

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| getFunction | [System.Func{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0}') | The function to load the data from an external source |

<a name='M-MarkSFrancis-Data-LazyLoad-Lazy`1-#ctor-System-Func{`0},System-Action{`0}-'></a>
### #ctor(getFunction,setFunction) `constructor` [#](#M-MarkSFrancis-Data-LazyLoad-Lazy`1-#ctor-System-Func{`0},System-Action{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') using a function to load the data from an external source when requested, and a function to update the external source. The external source is updated immediately when the [Value](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-Value 'MarkSFrancis.Data.LazyLoad.Lazy`1.Value') is set

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| getFunction | [System.Func{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0}') | The function to load the data from an external source |
| setFunction | [System.Action{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{`0}') | The function to send the data to an external source |

<a name='P-MarkSFrancis-Data-LazyLoad-Lazy`1-CanSet'></a>
### CanSet `property` [#](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-CanSet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the value for this [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') can be set

<a name='P-MarkSFrancis-Data-LazyLoad-Lazy`1-Value'></a>
### Value `property` [#](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-Value 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The lazy-loaded value

<a name='P-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueChangedInLife'></a>
### ValueChangedInLife `property` [#](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueChangedInLife 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the value of this has ever been set

<a name='M-MarkSFrancis-Data-LazyLoad-Lazy`1-ClearCache'></a>
### ClearCache() `method` [#](#M-MarkSFrancis-Data-LazyLoad-Lazy`1-ClearCache 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Reset and clear the cache. The next time [Value](#P-MarkSFrancis-Data-LazyLoad-Lazy`1-Value 'MarkSFrancis.Data.LazyLoad.Lazy`1.Value') is retrieved, it will reload from the external source

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Data-LazyLoad-LazyData`2'></a>
## LazyData\`2 [#](#T-MarkSFrancis-Data-LazyLoad-LazyData`2 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.LazyLoad

##### Summary

A lazy loaded table

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of identifier for this entry |
| TEntry | The type of data in this table |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyData`2-#ctor-System-Func{`0,`1}-'></a>
### #ctor(getSingleFromDatabase) `constructor` [#](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-#ctor-System-Func{`0,`1}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [LazyData\`2](#T-MarkSFrancis-Data-LazyLoad-LazyData`2 'MarkSFrancis.Data.LazyLoad.LazyData`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| getSingleFromDatabase | [System.Func{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1}') | The method to use when getting an item for the first time from the database |

<a name='P-MarkSFrancis-Data-LazyLoad-LazyData`2-CachedCount'></a>
### CachedCount `property` [#](#P-MarkSFrancis-Data-LazyLoad-LazyData`2-CachedCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of items cached

<a name='M-MarkSFrancis-Data-LazyLoad-LazyData`2-AddOrUpdate-`1-'></a>
### AddOrUpdate(entry) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-AddOrUpdate-`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add or update an entry in the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [\`1](#T-`1 '`1') | The entry to add or update |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyData`2-Clear'></a>
### Clear() `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-Clear 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clear the cache

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Data-LazyLoad-LazyData`2-Get-`0-'></a>
### Get(id) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-Get-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get an entry from the cache, loading it if it does not exist

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`0](#T-`0 '`0') |  |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyData`2-Remove-`0-'></a>
### Remove(id) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyData`2-Remove-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Remove an entry from the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`0](#T-`0 '`0') |  |

<a name='T-MarkSFrancis-Data-LazyLoad-LazyDatabase'></a>
## LazyDatabase [#](#T-MarkSFrancis-Data-LazyLoad-LazyDatabase 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.LazyLoad

##### Summary

A thread-safe lazy loaded database, with tables seperated by model types

<a name='P-MarkSFrancis-Data-LazyLoad-LazyDatabase-TotalItemsCachedCount'></a>
### TotalItemsCachedCount `property` [#](#P-MarkSFrancis-Data-LazyLoad-LazyDatabase-TotalItemsCachedCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the total number of items cached

<a name='M-MarkSFrancis-Data-LazyLoad-LazyDatabase-AddOrUpdate``2-``0,``1-'></a>
### AddOrUpdate\`\`2(id,value) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-AddOrUpdate``2-``0,``1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add or update an entry in the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`\`0](#T-``0 '``0') | The id of the entry to add or update |
| value | [\`\`1](#T-``1 '``1') | The value to add or update |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TId | The type of id for the object to add or update |
| TEntry | The type of entry to add or update |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Clear-System-Type-'></a>
### Clear(tableType) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Clear-System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clear a table from the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tableType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type of the table to clear |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Clear'></a>
### Clear() `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Clear 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clear the entire cache

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Get``2-``0,System-Func{``0,``1}-'></a>
### Get\`\`2(id,load) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Get``2-``0,System-Func{``0,``1}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Lazy load an entry from the cache

##### Returns

The lazy loaded value with the primary key of `id`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`\`0](#T-``0 '``0') | The id of the entry to load |
| load | [System.Func{\`\`0,\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1}') | The method to call if the value is not already in the cache |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TId | The type of id for the object to load |
| TEntry | The type of entry to load |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Remove``2-``0-'></a>
### Remove\`\`2(id) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-Remove``2-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Remove an entry from the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [\`\`0](#T-``0 '``0') | The id of the entry to remove |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TId | The type of id for the object to remove |
| TEntry | The type of entry to remove |

<a name='M-MarkSFrancis-Data-LazyLoad-LazyDatabase-TableItemsCachedCount-System-Type-'></a>
### TableItemsCachedCount(tableType) `method` [#](#M-MarkSFrancis-Data-LazyLoad-LazyDatabase-TableItemsCachedCount-System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the number of items cached in a specific table

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tableType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') |  |

<a name='T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueCachedEvent'></a>
## ValueCachedEvent [#](#T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueCachedEvent 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.LazyLoad.Lazy`1

##### Summary

Occurs when the value for a [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') is loaded from an external source into its cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sender | [T:MarkSFrancis.Data.LazyLoad.Lazy\`1.ValueCachedEvent](#T-T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueCachedEvent 'T:MarkSFrancis.Data.LazyLoad.Lazy`1.ValueCachedEvent') | The [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') that triggered the event |

<a name='T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueGetEvent'></a>
## ValueGetEvent [#](#T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueGetEvent 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.LazyLoad.Lazy`1

##### Summary

Occurs when the value for a [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') is requested

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sender | [T:MarkSFrancis.Data.LazyLoad.Lazy\`1.ValueGetEvent](#T-T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueGetEvent 'T:MarkSFrancis.Data.LazyLoad.Lazy`1.ValueGetEvent') | The [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') that triggered the event |

<a name='T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueSetEvent'></a>
## ValueSetEvent [#](#T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueSetEvent 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Data.LazyLoad.Lazy`1

##### Summary

Occurs when the value for a [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') is set

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sender | [T:MarkSFrancis.Data.LazyLoad.Lazy\`1.ValueSetEvent](#T-T-MarkSFrancis-Data-LazyLoad-Lazy`1-ValueSetEvent 'T:MarkSFrancis.Data.LazyLoad.Lazy`1.ValueSetEvent') | The [Lazy\`1](#T-MarkSFrancis-Data-LazyLoad-Lazy`1 'MarkSFrancis.Data.LazyLoad.Lazy`1') that triggered the event |
