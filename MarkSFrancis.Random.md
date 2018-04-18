<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [IRandomGenerator\`1](#T-MarkSFrancis-Random-Generator-Interfaces-IRandomGenerator`1 'MarkSFrancis.Random.Generator.Interfaces.IRandomGenerator`1')
  - [Get()](#M-MarkSFrancis-Random-Generator-Interfaces-IRandomGenerator`1-Get 'MarkSFrancis.Random.Generator.Interfaces.IRandomGenerator`1.Get')
- [IRandomNumberGenerator\`1](#T-MarkSFrancis-Random-Generator-Interfaces-IRandomNumberGenerator`1 'MarkSFrancis.Random.Generator.Interfaces.IRandomNumberGenerator`1')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-Interfaces-IRandomNumberGenerator`1-Get-`0,`0- 'MarkSFrancis.Random.Generator.Interfaces.IRandomNumberGenerator`1.Get(`0,`0)')
- [RandomAlphaNumericTextGenerator](#T-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator 'MarkSFrancis.Random.Generator.RandomAlphaNumericTextGenerator')
  - [#ctor()](#M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-#ctor 'MarkSFrancis.Random.Generator.RandomAlphaNumericTextGenerator.#ctor')
  - [AlphaNumericChars](#F-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-AlphaNumericChars 'MarkSFrancis.Random.Generator.RandomAlphaNumericTextGenerator.AlphaNumericChars')
  - [Get()](#M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-Get 'MarkSFrancis.Random.Generator.RandomAlphaNumericTextGenerator.Get')
  - [Get(length)](#M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-Get-System-Int32- 'MarkSFrancis.Random.Generator.RandomAlphaNumericTextGenerator.Get(System.Int32)')
- [RandomBoolGenerator](#T-MarkSFrancis-Random-Generator-RandomBoolGenerator 'MarkSFrancis.Random.Generator.RandomBoolGenerator')
  - [Get()](#M-MarkSFrancis-Random-Generator-RandomBoolGenerator-Get 'MarkSFrancis.Random.Generator.RandomBoolGenerator.Get')
- [RandomByteArray](#T-MarkSFrancis-Random-Generator-RandomByteArray 'MarkSFrancis.Random.Generator.RandomByteArray')
  - [Get(length)](#M-MarkSFrancis-Random-Generator-RandomByteArray-Get-System-Int32- 'MarkSFrancis.Random.Generator.RandomByteArray.Get(System.Int32)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte[]}#Get()](#M-MarkSFrancis-Random-Generator-RandomByteArray-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte[]}#Get 'MarkSFrancis.Random.Generator.RandomByteArray.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte[]}#Get')
- [RandomByteGenerator](#T-MarkSFrancis-Random-Generator-RandomByteGenerator 'MarkSFrancis.Random.Generator.RandomByteGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomByteGenerator-Get-System-Byte,System-Byte- 'MarkSFrancis.Random.Generator.RandomByteGenerator.Get(System.Byte,System.Byte)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte}#Get()](#M-MarkSFrancis-Random-Generator-RandomByteGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte}#Get 'MarkSFrancis.Random.Generator.RandomByteGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte}#Get')
- [RandomDateTimeGenerator](#T-MarkSFrancis-Random-Generator-RandomDateTimeGenerator 'MarkSFrancis.Random.Generator.RandomDateTimeGenerator')
  - [#ctor()](#M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-#ctor 'MarkSFrancis.Random.Generator.RandomDateTimeGenerator.#ctor')
  - [Get()](#M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-Get 'MarkSFrancis.Random.Generator.RandomDateTimeGenerator.Get')
  - [Get(from,to)](#M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-Get-System-DateTime,System-DateTime- 'MarkSFrancis.Random.Generator.RandomDateTimeGenerator.Get(System.DateTime,System.DateTime)')
- [RandomHelper](#T-MarkSFrancis-Random-RandomHelper 'MarkSFrancis.Random.RandomHelper')
  - [Random](#P-MarkSFrancis-Random-RandomHelper-Random 'MarkSFrancis.Random.RandomHelper.Random')
  - [GetBool()](#M-MarkSFrancis-Random-RandomHelper-GetBool 'MarkSFrancis.Random.RandomHelper.GetBool')
  - [GetByte(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetByte-System-Byte,System-Byte- 'MarkSFrancis.Random.RandomHelper.GetByte(System.Byte,System.Byte)')
  - [GetDateTime(from,to)](#M-MarkSFrancis-Random-RandomHelper-GetDateTime-System-DateTime,System-DateTime- 'MarkSFrancis.Random.RandomHelper.GetDateTime(System.DateTime,System.DateTime)')
  - [GetInt(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetInt-System-Int32,System-Int32- 'MarkSFrancis.Random.RandomHelper.GetInt(System.Int32,System.Int32)')
  - [GetLong(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetLong-System-Int64,System-Int64- 'MarkSFrancis.Random.RandomHelper.GetLong(System.Int64,System.Int64)')
  - [GetSByte(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetSByte-System-SByte,System-SByte- 'MarkSFrancis.Random.RandomHelper.GetSByte(System.SByte,System.SByte)')
  - [GetShort(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetShort-System-Int16,System-Int16- 'MarkSFrancis.Random.RandomHelper.GetShort(System.Int16,System.Int16)')
  - [GetUInt(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetUInt-System-UInt32,System-UInt32- 'MarkSFrancis.Random.RandomHelper.GetUInt(System.UInt32,System.UInt32)')
  - [GetULong(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetULong-System-UInt64,System-UInt64- 'MarkSFrancis.Random.RandomHelper.GetULong(System.UInt64,System.UInt64)')
  - [GetUShort(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-RandomHelper-GetUShort-System-UInt16,System-UInt16- 'MarkSFrancis.Random.RandomHelper.GetUShort(System.UInt16,System.UInt16)')
  - [OneOf\`\`1(value,value2,additionalValues)](#M-MarkSFrancis-Random-RandomHelper-OneOf``1-``0,``0,``0[]- 'MarkSFrancis.Random.RandomHelper.OneOf``1(``0,``0,``0[])')
  - [OneOf\`\`1(values)](#M-MarkSFrancis-Random-RandomHelper-OneOf``1-System-Collections-Generic-IList{``0}- 'MarkSFrancis.Random.RandomHelper.OneOf``1(System.Collections.Generic.IList{``0})')
  - [OneOf\`\`1(values,totalValuesCount)](#M-MarkSFrancis-Random-RandomHelper-OneOf``1-System-Collections-Generic-IEnumerable{``0},System-Int32- 'MarkSFrancis.Random.RandomHelper.OneOf``1(System.Collections.Generic.IEnumerable{``0},System.Int32)')
  - [OneOf2D\`\`1(values)](#M-MarkSFrancis-Random-RandomHelper-OneOf2D``1-System-Collections-Generic-IList{System-Collections-Generic-IList{``0}}- 'MarkSFrancis.Random.RandomHelper.OneOf2D``1(System.Collections.Generic.IList{System.Collections.Generic.IList{``0}})')
- [RandomIntGenerator](#T-MarkSFrancis-Random-Generator-RandomIntGenerator 'MarkSFrancis.Random.Generator.RandomIntGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomIntGenerator-Get-System-Int32,System-Int32- 'MarkSFrancis.Random.Generator.RandomIntGenerator.Get(System.Int32,System.Int32)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int32}#Get()](#M-MarkSFrancis-Random-Generator-RandomIntGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int32}#Get 'MarkSFrancis.Random.Generator.RandomIntGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int32}#Get')
- [RandomLetterGenerator](#T-MarkSFrancis-Random-Generator-RandomLetterGenerator 'MarkSFrancis.Random.Generator.RandomLetterGenerator')
  - [LowerCaseAlphabet](#F-MarkSFrancis-Random-Generator-RandomLetterGenerator-LowerCaseAlphabet 'MarkSFrancis.Random.Generator.RandomLetterGenerator.LowerCaseAlphabet')
  - [UpperCaseAlphabet](#F-MarkSFrancis-Random-Generator-RandomLetterGenerator-UpperCaseAlphabet 'MarkSFrancis.Random.Generator.RandomLetterGenerator.UpperCaseAlphabet')
  - [Get()](#M-MarkSFrancis-Random-Generator-RandomLetterGenerator-Get 'MarkSFrancis.Random.Generator.RandomLetterGenerator.Get')
  - [GetLowerCase()](#M-MarkSFrancis-Random-Generator-RandomLetterGenerator-GetLowerCase 'MarkSFrancis.Random.Generator.RandomLetterGenerator.GetLowerCase')
  - [GetUpperCase()](#M-MarkSFrancis-Random-Generator-RandomLetterGenerator-GetUpperCase 'MarkSFrancis.Random.Generator.RandomLetterGenerator.GetUpperCase')
- [RandomLongGenerator](#T-MarkSFrancis-Random-Generator-RandomLongGenerator 'MarkSFrancis.Random.Generator.RandomLongGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomLongGenerator-Get-System-Int64,System-Int64- 'MarkSFrancis.Random.Generator.RandomLongGenerator.Get(System.Int64,System.Int64)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int64}#Get()](#M-MarkSFrancis-Random-Generator-RandomLongGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int64}#Get 'MarkSFrancis.Random.Generator.RandomLongGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int64}#Get')
- [RandomShortGenerator](#T-MarkSFrancis-Random-Generator-RandomShortGenerator 'MarkSFrancis.Random.Generator.RandomShortGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomShortGenerator-Get-System-Int16,System-Int16- 'MarkSFrancis.Random.Generator.RandomShortGenerator.Get(System.Int16,System.Int16)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int16}#Get()](#M-MarkSFrancis-Random-Generator-RandomShortGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int16}#Get 'MarkSFrancis.Random.Generator.RandomShortGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int16}#Get')
- [RandomUIntGenerator](#T-MarkSFrancis-Random-Generator-RandomUIntGenerator 'MarkSFrancis.Random.Generator.RandomUIntGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomUIntGenerator-Get-System-UInt32,System-UInt32- 'MarkSFrancis.Random.Generator.RandomUIntGenerator.Get(System.UInt32,System.UInt32)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt32}#Get()](#M-MarkSFrancis-Random-Generator-RandomUIntGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt32}#Get 'MarkSFrancis.Random.Generator.RandomUIntGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt32}#Get')
- [RandomULongGenerator](#T-MarkSFrancis-Random-Generator-RandomULongGenerator 'MarkSFrancis.Random.Generator.RandomULongGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomULongGenerator-Get-System-UInt64,System-UInt64- 'MarkSFrancis.Random.Generator.RandomULongGenerator.Get(System.UInt64,System.UInt64)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt64}#Get()](#M-MarkSFrancis-Random-Generator-RandomULongGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt64}#Get 'MarkSFrancis.Random.Generator.RandomULongGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt64}#Get')
- [RandomUShortGenerator](#T-MarkSFrancis-Random-Generator-RandomUShortGenerator 'MarkSFrancis.Random.Generator.RandomUShortGenerator')
  - [Get(inclusiveMinValue,inclusiveMaxValue)](#M-MarkSFrancis-Random-Generator-RandomUShortGenerator-Get-System-UInt16,System-UInt16- 'MarkSFrancis.Random.Generator.RandomUShortGenerator.Get(System.UInt16,System.UInt16)')
  - [MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt16}#Get()](#M-MarkSFrancis-Random-Generator-RandomUShortGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt16}#Get 'MarkSFrancis.Random.Generator.RandomUShortGenerator.MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt16}#Get')

<a name='assembly'></a>
# MarkSFrancis.Random [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Random-Generator-Interfaces-IRandomGenerator`1'></a>
## IRandomGenerator\`1 [#](#T-MarkSFrancis-Random-Generator-Interfaces-IRandomGenerator`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator.Interfaces

##### Summary

Provides a way to generate random data of type `T`

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-MarkSFrancis-Random-Generator-Interfaces-IRandomGenerator`1-Get'></a>
### Get() `method` [#](#M-MarkSFrancis-Random-Generator-Interfaces-IRandomGenerator`1-Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of `T`

##### Returns

A random instance of `T`

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-Interfaces-IRandomNumberGenerator`1'></a>
## IRandomNumberGenerator\`1 [#](#T-MarkSFrancis-Random-Generator-Interfaces-IRandomNumberGenerator`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator.Interfaces

##### Summary

Provides a way to generate random data of type `T` where `T` is numeric (int, decimal etc)

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-MarkSFrancis-Random-Generator-Interfaces-IRandomNumberGenerator`1-Get-`0,`0-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-Interfaces-IRandomNumberGenerator`1-Get-`0,`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of `T` within a limited range

##### Returns

A random instance of `T` with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [\`0](#T-`0 '`0') | The inclusive minimum value to generate |
| inclusiveMaxValue | [\`0](#T-`0 '`0') | The inclusive maximum value to generate |

<a name='T-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator'></a>
## RandomAlphaNumericTextGenerator [#](#T-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') from only alphanumeric characters

<a name='M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of [RandomAlphaNumericTextGenerator](#T-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator 'MarkSFrancis.Random.Generator.RandomAlphaNumericTextGenerator')

##### Parameters

This constructor has no parameters.

<a name='F-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-AlphaNumericChars'></a>
### AlphaNumericChars `constants` [#](#F-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-AlphaNumericChars 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

All alphanumeric characters

<a name='M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-Get'></a>
### Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of alphanumeric characters between 1 and 20 characters long

##### Returns

A random [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of alphanumeric characters between 1 and 20 characters long

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-Get-System-Int32-'></a>
### Get(length) `method` [#](#M-MarkSFrancis-Random-Generator-RandomAlphaNumericTextGenerator-Get-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of alphanumeric characters with a fixed length

##### Returns

A random [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') of alphanumeric characters with a fixed length

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| length | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The length of the random [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') to generate |

<a name='T-MarkSFrancis-Random-Generator-RandomBoolGenerator'></a>
## RandomBoolGenerator [#](#T-MarkSFrancis-Random-Generator-RandomBoolGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean')

<a name='M-MarkSFrancis-Random-Generator-RandomBoolGenerator-Get'></a>
### Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomBoolGenerator-Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean')

##### Returns

A random [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomByteArray'></a>
## RandomByteArray [#](#T-MarkSFrancis-Random-Generator-RandomByteArray 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [byte[]](#T-byte[] 'byte[]')

<a name='M-MarkSFrancis-Random-Generator-RandomByteArray-Get-System-Int32-'></a>
### Get(length) `method` [#](#M-MarkSFrancis-Random-Generator-RandomByteArray-Get-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [byte[]](#T-byte[] 'byte[]') with a specified length

##### Returns

A random [byte[]](#T-byte[] 'byte[]')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| length | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The size of the array of [byte](#T-byte 'byte') to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomByteArray-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte[]}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte[]}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomByteArray-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte[]}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [byte[]](#T-byte[] 'byte[]') 4 bytes long

##### Returns

A random [byte[]](#T-byte[] 'byte[]')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomByteGenerator'></a>
## RandomByteGenerator [#](#T-MarkSFrancis-Random-Generator-RandomByteGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')

<a name='M-MarkSFrancis-Random-Generator-RandomByteGenerator-Get-System-Byte,System-Byte-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomByteGenerator-Get-System-Byte,System-Byte- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') within a limited range

##### Returns

A random instance of [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomByteGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomByteGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Byte}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')

##### Returns

A random [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomDateTimeGenerator'></a>
## RandomDateTimeGenerator [#](#T-MarkSFrancis-Random-Generator-RandomDateTimeGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime')

<a name='M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of [RandomDateTimeGenerator](#T-MarkSFrancis-Random-Generator-RandomDateTimeGenerator 'MarkSFrancis.Random.Generator.RandomDateTimeGenerator')

##### Parameters

This constructor has no parameters.

<a name='M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-Get'></a>
### Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime')

##### Returns

A random [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime')

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-Get-System-DateTime,System-DateTime-'></a>
### Get(from,to) `method` [#](#M-MarkSFrancis-Random-Generator-RandomDateTimeGenerator-Get-System-DateTime,System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') within a limited range

##### Returns

A random instance of [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| from | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The inclusive minimum value to generate |
| to | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The inclusive maximum value to generate |

<a name='T-MarkSFrancis-Random-RandomHelper'></a>
## RandomHelper [#](#T-MarkSFrancis-Random-RandomHelper 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random

##### Summary

Contains helpers for generating random things (such as data)

<a name='P-MarkSFrancis-Random-RandomHelper-Random'></a>
### Random `property` [#](#P-MarkSFrancis-Random-RandomHelper-Random 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The static [Random](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Random 'System.Random') object. As this is created when the app opens, [Random](#P-MarkSFrancis-Random-RandomHelper-Random 'MarkSFrancis.Random.RandomHelper.Random') is better to use than recreating a new [Random](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Random 'System.Random') object each time you generate a value

<a name='M-MarkSFrancis-Random-RandomHelper-GetBool'></a>
### GetBool() `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetBool 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean')

##### Returns

A random instance of [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean')

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Random-RandomHelper-GetByte-System-Byte,System-Byte-'></a>
### GetByte(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetByte-System-Byte,System-Byte- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') within a limited range

##### Returns

A random instance of [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetDateTime-System-DateTime,System-DateTime-'></a>
### GetDateTime(from,to) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetDateTime-System-DateTime,System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') within a limited range

##### Returns

A random instance of [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| from | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The inclusive minimum value to generate |
| to | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetInt-System-Int32,System-Int32-'></a>
### GetInt(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetInt-System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') within a limited range

##### Returns

A random instance of [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetLong-System-Int64,System-Int64-'></a>
### GetLong(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetLong-System-Int64,System-Int64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') within a limited range

##### Returns

A random instance of [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetSByte-System-SByte,System-SByte-'></a>
### GetSByte(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetSByte-System-SByte,System-SByte- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [SByte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.SByte 'System.SByte') within a limited range

##### Returns

A random instance of [SByte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.SByte 'System.SByte') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.SByte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.SByte 'System.SByte') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.SByte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.SByte 'System.SByte') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetShort-System-Int16,System-Int16-'></a>
### GetShort(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetShort-System-Int16,System-Int16- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') within a limited range

##### Returns

A random instance of [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetUInt-System-UInt32,System-UInt32-'></a>
### GetUInt(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetUInt-System-UInt32,System-UInt32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') within a limited range

##### Returns

A random instance of [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetULong-System-UInt64,System-UInt64-'></a>
### GetULong(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetULong-System-UInt64,System-UInt64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') within a limited range

##### Returns

A random instance of [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-GetUShort-System-UInt16,System-UInt16-'></a>
### GetUShort(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-RandomHelper-GetUShort-System-UInt16,System-UInt16- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') within a limited range

##### Returns

A random instance of [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-RandomHelper-OneOf``1-``0,``0,``0[]-'></a>
### OneOf\`\`1(value,value2,additionalValues) `method` [#](#M-MarkSFrancis-Random-RandomHelper-OneOf``1-``0,``0,``0[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random instance of `T` from a collection

##### Returns

A random instance of `T` from a collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The first value in the collection of values to get an instance of |
| value2 | [\`\`0](#T-``0 '``0') | The second value in the collection of values to get an instance of |
| additionalValues | [\`\`0[]](#T-``0[] '``0[]') | All other values in the collection of values to get an instance of |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of item to get a random instance of |

<a name='M-MarkSFrancis-Random-RandomHelper-OneOf``1-System-Collections-Generic-IList{``0}-'></a>
### OneOf\`\`1(values) `method` [#](#M-MarkSFrancis-Random-RandomHelper-OneOf``1-System-Collections-Generic-IList{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random instance of `T` from a collection

##### Returns

A random instance of `T` from a collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| values | [System.Collections.Generic.IList{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{``0}') | The collection of values to get random instance from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of item to get a random instance of |

<a name='M-MarkSFrancis-Random-RandomHelper-OneOf``1-System-Collections-Generic-IEnumerable{``0},System-Int32-'></a>
### OneOf\`\`1(values,totalValuesCount) `method` [#](#M-MarkSFrancis-Random-RandomHelper-OneOf``1-System-Collections-Generic-IEnumerable{``0},System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random instance of `T` from a collection

##### Returns

A random instance of `T` from a collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| values | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The collection of values to get random instance from |
| totalValuesCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | A count of the total number of values in the collection |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of item to get a random instance of |

<a name='M-MarkSFrancis-Random-RandomHelper-OneOf2D``1-System-Collections-Generic-IList{System-Collections-Generic-IList{``0}}-'></a>
### OneOf2D\`\`1(values) `method` [#](#M-MarkSFrancis-Random-RandomHelper-OneOf2D``1-System-Collections-Generic-IList{System-Collections-Generic-IList{``0}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random instance of `T` from a two dimensional collection

##### Returns

A random instance of `T` from a two dimensional collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| values | [System.Collections.Generic.IList{System.Collections.Generic.IList{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.Collections.Generic.IList{``0}}') | The two dimensional collection of values to get random instance from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of item to get a random instance of |

<a name='T-MarkSFrancis-Random-Generator-RandomIntGenerator'></a>
## RandomIntGenerator [#](#T-MarkSFrancis-Random-Generator-RandomIntGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32')

<a name='M-MarkSFrancis-Random-Generator-RandomIntGenerator-Get-System-Int32,System-Int32-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomIntGenerator-Get-System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') within a limited range

##### Returns

A random instance of [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomIntGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int32}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int32}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomIntGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int32}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32')

##### Returns

A random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomLetterGenerator'></a>
## RandomLetterGenerator [#](#T-MarkSFrancis-Random-Generator-RandomLetterGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') from only letters of the alphabet

<a name='F-MarkSFrancis-Random-Generator-RandomLetterGenerator-LowerCaseAlphabet'></a>
### LowerCaseAlphabet `constants` [#](#F-MarkSFrancis-Random-Generator-RandomLetterGenerator-LowerCaseAlphabet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The lowercase alphabet in a [char[]](#T-char[] 'char[]')

<a name='F-MarkSFrancis-Random-Generator-RandomLetterGenerator-UpperCaseAlphabet'></a>
### UpperCaseAlphabet `constants` [#](#F-MarkSFrancis-Random-Generator-RandomLetterGenerator-UpperCaseAlphabet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The uppercase alphabet in a [char[]](#T-char[] 'char[]')

<a name='M-MarkSFrancis-Random-Generator-RandomLetterGenerator-Get'></a>
### Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomLetterGenerator-Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random upper or lower case letter of the alphabet

##### Returns

A random upper or lower case letter of the alphabet

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Random-Generator-RandomLetterGenerator-GetLowerCase'></a>
### GetLowerCase() `method` [#](#M-MarkSFrancis-Random-Generator-RandomLetterGenerator-GetLowerCase 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random lower case letter of the alphabet

##### Returns

A random lower case letter of the alphabet

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Random-Generator-RandomLetterGenerator-GetUpperCase'></a>
### GetUpperCase() `method` [#](#M-MarkSFrancis-Random-Generator-RandomLetterGenerator-GetUpperCase 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random upper case letter of the alphabet

##### Returns

A random upper case letter of the alphabet

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomLongGenerator'></a>
## RandomLongGenerator [#](#T-MarkSFrancis-Random-Generator-RandomLongGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64')

<a name='M-MarkSFrancis-Random-Generator-RandomLongGenerator-Get-System-Int64,System-Int64-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomLongGenerator-Get-System-Int64,System-Int64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') within a limited range

##### Returns

A random instance of [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomLongGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int64}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int64}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomLongGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int64}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64')

##### Returns

A random [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomShortGenerator'></a>
## RandomShortGenerator [#](#T-MarkSFrancis-Random-Generator-RandomShortGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16')

<a name='M-MarkSFrancis-Random-Generator-RandomShortGenerator-Get-System-Int16,System-Int16-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomShortGenerator-Get-System-Int16,System-Int16- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') within a limited range

##### Returns

A random instance of [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomShortGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int16}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int16}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomShortGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#Int16}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16')

##### Returns

A random [Int16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int16 'System.Int16')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomUIntGenerator'></a>
## RandomUIntGenerator [#](#T-MarkSFrancis-Random-Generator-RandomUIntGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32')

<a name='M-MarkSFrancis-Random-Generator-RandomUIntGenerator-Get-System-UInt32,System-UInt32-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomUIntGenerator-Get-System-UInt32,System-UInt32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') within a limited range

##### Returns

A random instance of [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomUIntGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt32}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt32}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomUIntGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt32}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32')

##### Returns

A random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomULongGenerator'></a>
## RandomULongGenerator [#](#T-MarkSFrancis-Random-Generator-RandomULongGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64')

<a name='M-MarkSFrancis-Random-Generator-RandomULongGenerator-Get-System-UInt64,System-UInt64-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomULongGenerator-Get-System-UInt64,System-UInt64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') within a limited range

##### Returns

A random instance of [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomULongGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt64}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt64}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomULongGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt64}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64')

##### Returns

A random [UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Random-Generator-RandomUShortGenerator'></a>
## RandomUShortGenerator [#](#T-MarkSFrancis-Random-Generator-RandomUShortGenerator 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Random.Generator

##### Summary

Provides methods for generating a random [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16')

<a name='M-MarkSFrancis-Random-Generator-RandomUShortGenerator-Get-System-UInt16,System-UInt16-'></a>
### Get(inclusiveMinValue,inclusiveMaxValue) `method` [#](#M-MarkSFrancis-Random-Generator-RandomUShortGenerator-Get-System-UInt16,System-UInt16- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a new random instance of [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') within a limited range

##### Returns

A random instance of [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') with the specified range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inclusiveMinValue | [System.UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') | The inclusive minimum value to generate |
| inclusiveMaxValue | [System.UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16') | The inclusive maximum value to generate |

<a name='M-MarkSFrancis-Random-Generator-RandomUShortGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt16}#Get'></a>
### MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt16}#Get() `method` [#](#M-MarkSFrancis-Random-Generator-RandomUShortGenerator-MarkSFrancis#Random#Generator#Interfaces#IRandomGenerator{System#UInt16}#Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a random [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16')

##### Returns

A random [UInt16](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt16 'System.UInt16')

##### Parameters

This method has no parameters.
