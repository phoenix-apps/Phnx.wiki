<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ConsoleIo](#T-MarkSFrancis-Console-ConsoleIo 'MarkSFrancis.Console.ConsoleIo')
  - [#ctor()](#M-MarkSFrancis-Console-ConsoleIo-#ctor 'MarkSFrancis.Console.ConsoleIo.#ctor')
  - [BackgroundColor](#P-MarkSFrancis-Console-ConsoleIo-BackgroundColor 'MarkSFrancis.Console.ConsoleIo.BackgroundColor')
  - [FontColor](#P-MarkSFrancis-Console-ConsoleIo-FontColor 'MarkSFrancis.Console.ConsoleIo.FontColor')
  - [Title](#P-MarkSFrancis-Console-ConsoleIo-Title 'MarkSFrancis.Console.ConsoleIo.Title')
  - [Clear()](#M-MarkSFrancis-Console-ConsoleIo-Clear 'MarkSFrancis.Console.ConsoleIo.Clear')
  - [Get\`\`1(converter,question)](#M-MarkSFrancis-Console-ConsoleIo-Get``1-System-Func{System-String,``0},System-String- 'MarkSFrancis.Console.ConsoleIo.Get``1(System.Func{System.String,``0},System.String)')
  - [ReadKey()](#M-MarkSFrancis-Console-ConsoleIo-ReadKey-System-Boolean- 'MarkSFrancis.Console.ConsoleIo.ReadKey(System.Boolean)')
  - [ResetColor()](#M-MarkSFrancis-Console-ConsoleIo-ResetColor 'MarkSFrancis.Console.ConsoleIo.ResetColor')
  - [YesNo(question)](#M-MarkSFrancis-Console-ConsoleIo-YesNo-System-String- 'MarkSFrancis.Console.ConsoleIo.YesNo(System.String)')
  - [YesNoCancel(question)](#M-MarkSFrancis-Console-ConsoleIo-YesNoCancel-System-String- 'MarkSFrancis.Console.ConsoleIo.YesNoCancel(System.String)')
- [TextIo](#T-MarkSFrancis-Console-TextIo 'MarkSFrancis.Console.TextIo')
  - [#ctor(input,output)](#M-MarkSFrancis-Console-TextIo-#ctor-System-IO-TextReader,System-IO-TextWriter- 'MarkSFrancis.Console.TextIo.#ctor(System.IO.TextReader,System.IO.TextWriter)')
  - [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input')
  - [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output')
  - [Get\`\`1(converter,question)](#M-MarkSFrancis-Console-TextIo-Get``1-System-Func{System-String,``0},System-String- 'MarkSFrancis.Console.TextIo.Get``1(System.Func{System.String,``0},System.String)')
  - [GetDateTime(question)](#M-MarkSFrancis-Console-TextIo-GetDateTime-System-String- 'MarkSFrancis.Console.TextIo.GetDateTime(System.String)')
  - [GetDecimal(question)](#M-MarkSFrancis-Console-TextIo-GetDecimal-System-String- 'MarkSFrancis.Console.TextIo.GetDecimal(System.String)')
  - [GetInt(question)](#M-MarkSFrancis-Console-TextIo-GetInt-System-String- 'MarkSFrancis.Console.TextIo.GetInt(System.String)')
  - [GetLong(question)](#M-MarkSFrancis-Console-TextIo-GetLong-System-String- 'MarkSFrancis.Console.TextIo.GetLong(System.String)')
  - [GetSelection(options,question)](#M-MarkSFrancis-Console-TextIo-GetSelection-System-Collections-Generic-IEnumerable{System-String},System-String- 'MarkSFrancis.Console.TextIo.GetSelection(System.Collections.Generic.IEnumerable{System.String},System.String)')
  - [GetString()](#M-MarkSFrancis-Console-TextIo-GetString 'MarkSFrancis.Console.TextIo.GetString')
  - [GetString(question)](#M-MarkSFrancis-Console-TextIo-GetString-System-String- 'MarkSFrancis.Console.TextIo.GetString(System.String)')
  - [Write(s)](#M-MarkSFrancis-Console-TextIo-Write-System-String- 'MarkSFrancis.Console.TextIo.Write(System.String)')
  - [Write(o)](#M-MarkSFrancis-Console-TextIo-Write-System-Object- 'MarkSFrancis.Console.TextIo.Write(System.Object)')
  - [WriteCollection(collection)](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-String[]- 'MarkSFrancis.Console.TextIo.WriteCollection(System.String[])')
  - [WriteCollection(collection)](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-Object[]- 'MarkSFrancis.Console.TextIo.WriteCollection(System.Object[])')
  - [WriteCollection(collection)](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Console.TextIo.WriteCollection(System.Collections.Generic.IEnumerable{System.String})')
  - [WriteCollection(collection,delimiter)](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-Collections-Generic-IEnumerable{System-String},System-String- 'MarkSFrancis.Console.TextIo.WriteCollection(System.Collections.Generic.IEnumerable{System.String},System.String)')
  - [WriteCollection\`\`1(collection)](#M-MarkSFrancis-Console-TextIo-WriteCollection``1-System-Collections-Generic-IEnumerable{``0}- 'MarkSFrancis.Console.TextIo.WriteCollection``1(System.Collections.Generic.IEnumerable{``0})')
  - [WriteCollection\`\`1(collection,delimiter)](#M-MarkSFrancis-Console-TextIo-WriteCollection``1-System-Collections-Generic-IEnumerable{``0},System-String- 'MarkSFrancis.Console.TextIo.WriteCollection``1(System.Collections.Generic.IEnumerable{``0},System.String)')
  - [WriteLine(s)](#M-MarkSFrancis-Console-TextIo-WriteLine-System-String- 'MarkSFrancis.Console.TextIo.WriteLine(System.String)')
  - [WriteLine(o)](#M-MarkSFrancis-Console-TextIo-WriteLine-System-Object- 'MarkSFrancis.Console.TextIo.WriteLine(System.Object)')

<a name='assembly'></a>
# MarkSFrancis.Console [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Console-ConsoleIo'></a>
## ConsoleIo [#](#T-MarkSFrancis-Console-ConsoleIo 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Console

##### Summary

Creates a wrapper around [Console](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Console 'System.Console') to make reading and writing easier to use, such as getting numbers, printing collections and more

<a name='M-MarkSFrancis-Console-ConsoleIo-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Console-ConsoleIo-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of ConsoleIo

##### Parameters

This constructor has no parameters.

<a name='P-MarkSFrancis-Console-ConsoleIo-BackgroundColor'></a>
### BackgroundColor `property` [#](#P-MarkSFrancis-Console-ConsoleIo-BackgroundColor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get or set the console background color

<a name='P-MarkSFrancis-Console-ConsoleIo-FontColor'></a>
### FontColor `property` [#](#P-MarkSFrancis-Console-ConsoleIo-FontColor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get or set the output font color

<a name='P-MarkSFrancis-Console-ConsoleIo-Title'></a>
### Title `property` [#](#P-MarkSFrancis-Console-ConsoleIo-Title 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get or set the title to display in the console's title bar

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | In a get operation, the retrieved title is longer than 24500 characters |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | In a set operation, the specified title is longer than 24500 characters |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | In a set operation, the specified title is `null` |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | An I/O error occurred |

<a name='M-MarkSFrancis-Console-ConsoleIo-Clear'></a>
### Clear() `method` [#](#M-MarkSFrancis-Console-ConsoleIo-Clear 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clear the console

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Console-ConsoleIo-Get``1-System-Func{System-String,``0},System-String-'></a>
### Get\`\`1(converter,question) `method` [#](#M-MarkSFrancis-Console-ConsoleIo-Get``1-System-Func{System-String,``0},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Console](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Console 'System.Console'), and then get attempt to get a value from the [Console](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Console 'System.Console') using `converter`. If the received input is invalid, [Clear](#M-MarkSFrancis-Console-ConsoleIo-Clear 'MarkSFrancis.Console.ConsoleIo.Clear') is called, and the process repeats. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| converter | [System.Func{System.String,\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.String,``0}') | The method to use when converting from the text to the desired type |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-ConsoleIo-ReadKey-System-Boolean-'></a>
### ReadKey() `method` [#](#M-MarkSFrancis-Console-ConsoleIo-ReadKey-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Waits for a key press from the console, and return the key that is pressed

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Console-ConsoleIo-ResetColor'></a>
### ResetColor() `method` [#](#M-MarkSFrancis-Console-ConsoleIo-ResetColor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Resets the console text and background color to their default values

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Console-ConsoleIo-YesNo-System-String-'></a>
### YesNo(question) `method` [#](#M-MarkSFrancis-Console-ConsoleIo-YesNo-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Ask a simple yes or no question from the user, blocking moving on until the user enters [Y](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ConsoleKey.Y 'System.ConsoleKey.Y') or [N](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ConsoleKey.N 'System.ConsoleKey.N')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The yes or no question to ask the user. " (y/n): " is appended to the question automatically |

<a name='M-MarkSFrancis-Console-ConsoleIo-YesNoCancel-System-String-'></a>
### YesNoCancel(question) `method` [#](#M-MarkSFrancis-Console-ConsoleIo-YesNoCancel-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Ask a simple yes or no question, which can also be cancelled by pressing [Escape](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ConsoleKey.Escape 'System.ConsoleKey.Escape'). This method will block until the user presses [Y](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ConsoleKey.Y 'System.ConsoleKey.Y'), [N](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ConsoleKey.N 'System.ConsoleKey.N') or [Escape](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ConsoleKey.Escape 'System.ConsoleKey.Escape')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The yes or no question to ask the user. " (y/n/escape): " is appended to the question automatically |

<a name='T-MarkSFrancis-Console-TextIo'></a>
## TextIo [#](#T-MarkSFrancis-Console-TextIo 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Console

##### Summary

Stream data input and output between a [TextReader](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextReader 'System.IO.TextReader') and [TextWriter](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextWriter 'System.IO.TextWriter') such as [In](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Console.In 'System.Console.In'), a file, or a web stream

<a name='M-MarkSFrancis-Console-TextIo-#ctor-System-IO-TextReader,System-IO-TextWriter-'></a>
### #ctor(input,output) `constructor` [#](#M-MarkSFrancis-Console-TextIo-#ctor-System-IO-TextReader,System-IO-TextWriter- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of [TextIo](#T-MarkSFrancis-Console-TextIo 'MarkSFrancis.Console.TextIo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [System.IO.TextReader](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextReader 'System.IO.TextReader') | Where to get input from |
| output | [System.IO.TextWriter](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.TextWriter 'System.IO.TextWriter') | Where to send output to |

<a name='P-MarkSFrancis-Console-TextIo-Input'></a>
### Input `property` [#](#P-MarkSFrancis-Console-TextIo-Input 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The text reader to get input from

<a name='P-MarkSFrancis-Console-TextIo-Output'></a>
### Output `property` [#](#P-MarkSFrancis-Console-TextIo-Output 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The text writer to write output to

<a name='M-MarkSFrancis-Console-TextIo-Get``1-System-Func{System-String,``0},System-String-'></a>
### Get\`\`1(converter,question) `method` [#](#M-MarkSFrancis-Console-TextIo-Get``1-System-Func{System-String,``0},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get attempt to get a value from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input') using `converter`. If the received input is invalid, this process repeats. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns

The `T` entered by the user

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| converter | [System.Func{System.String,\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.String,``0}') | The method to use when converting from the text to the desired type |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-GetDateTime-System-String-'></a>
### GetDateTime(question) `method` [#](#M-MarkSFrancis-Console-TextIo-GetDateTime-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get attempt to get a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input') using [Parse](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.Parse 'System.DateTime.Parse(System.String)'). This process repeats if the received input is invalid. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns

The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') entered by the user

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-GetDecimal-System-String-'></a>
### GetDecimal(question) `method` [#](#M-MarkSFrancis-Console-TextIo-GetDecimal-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get attempt to get a [Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal') from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input'). This process repeats if the received input is invalid. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns

The [Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal') entered by the user

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-GetInt-System-String-'></a>
### GetInt(question) `method` [#](#M-MarkSFrancis-Console-TextIo-GetInt-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get attempt to get an [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input'). This process repeats if the received input is invalid. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns

The [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') entered by the user

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-GetLong-System-String-'></a>
### GetLong(question) `method` [#](#M-MarkSFrancis-Console-TextIo-GetLong-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get attempt to get a [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input'). This process repeats if the received input is invalid. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns

The [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') entered by the user

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-GetSelection-System-Collections-Generic-IEnumerable{System-String},System-String-'></a>
### GetSelection(options,question) `method` [#](#M-MarkSFrancis-Console-TextIo-GetSelection-System-Collections-Generic-IEnumerable{System-String},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get attempt to get an [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input') of the index of the selected option. This process repeats if the received input is invalid or out of range of the options. Any errors are written to [Debug](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.Debug 'System.Diagnostics.Debug')

##### Returns

The index of the selected option

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The range of options to choose from |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-GetString'></a>
### GetString() `method` [#](#M-MarkSFrancis-Console-TextIo-GetString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a line of text from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input')

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Console-TextIo-GetString-System-String-'></a>
### GetString(question) `method` [#](#M-MarkSFrancis-Console-TextIo-GetString-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a question to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), and then get a line of text from the [Input](#P-MarkSFrancis-Console-TextIo-Input 'MarkSFrancis.Console.TextIo.Input')

##### Returns

The line of text entered by the user

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| question | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The question to write |

<a name='M-MarkSFrancis-Console-TextIo-Write-System-String-'></a>
### Write(s) `method` [#](#M-MarkSFrancis-Console-TextIo-Write-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write text to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to write |

<a name='M-MarkSFrancis-Console-TextIo-Write-System-Object-'></a>
### Write(o) `method` [#](#M-MarkSFrancis-Console-TextIo-Write-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write an oject to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output') using its [ToString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object.ToString 'System.Object.ToString')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| o | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to write |

<a name='M-MarkSFrancis-Console-TextIo-WriteCollection-System-String[]-'></a>
### WriteCollection(collection) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a collection of text to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), with each value delimited by a newline

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The collection of text to write |

<a name='M-MarkSFrancis-Console-TextIo-WriteCollection-System-Object[]-'></a>
### WriteCollection(collection) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-Object[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a collection of objects to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output') using their default [ToString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object.ToString 'System.Object.ToString'), with each value delimited by a newline

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | The collection of objects to write |

<a name='M-MarkSFrancis-Console-TextIo-WriteCollection-System-Collections-Generic-IEnumerable{System-String}-'></a>
### WriteCollection(collection) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a collection of text to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), with each value delimited by a newline

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The collection of text to write |

<a name='M-MarkSFrancis-Console-TextIo-WriteCollection-System-Collections-Generic-IEnumerable{System-String},System-String-'></a>
### WriteCollection(collection,delimiter) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteCollection-System-Collections-Generic-IEnumerable{System-String},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a collection of text to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), with each value delimited with custom text

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The collection of text to write |
| delimiter | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The delimiter to write between each value in the collection |

<a name='M-MarkSFrancis-Console-TextIo-WriteCollection``1-System-Collections-Generic-IEnumerable{``0}-'></a>
### WriteCollection\`\`1(collection) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteCollection``1-System-Collections-Generic-IEnumerable{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a collection of objects to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output') using their default [ToString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object.ToString 'System.Object.ToString'), with each value delimited by a newline

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The collection of objects to write |

<a name='M-MarkSFrancis-Console-TextIo-WriteCollection``1-System-Collections-Generic-IEnumerable{``0},System-String-'></a>
### WriteCollection\`\`1(collection,delimiter) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteCollection``1-System-Collections-Generic-IEnumerable{``0},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a collection of objects to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output') using their default [ToString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object.ToString 'System.Object.ToString'), with each value delimited with text

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The collection of objects to write |
| delimiter | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The delimiter to write between each value in the collection |

<a name='M-MarkSFrancis-Console-TextIo-WriteLine-System-String-'></a>
### WriteLine(s) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteLine-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write a line of text to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output'), followed by a newline

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to write |

<a name='M-MarkSFrancis-Console-TextIo-WriteLine-System-Object-'></a>
### WriteLine(o) `method` [#](#M-MarkSFrancis-Console-TextIo-WriteLine-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Write an oject to the [Output](#P-MarkSFrancis-Console-TextIo-Output 'MarkSFrancis.Console.TextIo.Output') using its [ToString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object.ToString 'System.Object.ToString'), followed by a newline

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| o | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to write |
