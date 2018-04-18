<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [Benchmark](#T-MarkSFrancis-Benchmark-Benchmark 'MarkSFrancis.Benchmark.Benchmark')
  - [#ctor(computeMethods,log)](#M-MarkSFrancis-Benchmark-Benchmark-#ctor-System-Action[],System-Action{System-String}- 'MarkSFrancis.Benchmark.Benchmark.#ctor(System.Action[],System.Action{System.String})')
  - [_computeMethods](#F-MarkSFrancis-Benchmark-Benchmark-_computeMethods 'MarkSFrancis.Benchmark.Benchmark._computeMethods')
  - [_log](#F-MarkSFrancis-Benchmark-Benchmark-_log 'MarkSFrancis.Benchmark.Benchmark._log')
  - [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark.ComputeMethods')
  - [WriteToLog](#P-MarkSFrancis-Benchmark-Benchmark-WriteToLog 'MarkSFrancis.Benchmark.Benchmark.WriteToLog')
  - [LogIfVerbose(message)](#M-MarkSFrancis-Benchmark-Benchmark-LogIfVerbose-System-String- 'MarkSFrancis.Benchmark.Benchmark.LogIfVerbose(System.String)')
  - [Run()](#M-MarkSFrancis-Benchmark-Benchmark-Run-System-Int64- 'MarkSFrancis.Benchmark.Benchmark.Run(System.Int64)')
- [Benchmark\`1](#T-MarkSFrancis-Benchmark-Benchmark`1 'MarkSFrancis.Benchmark.Benchmark`1')
  - [#ctor(computeMethods,log)](#M-MarkSFrancis-Benchmark-Benchmark`1-#ctor-System-Action{`0}[],System-Action{System-String}- 'MarkSFrancis.Benchmark.Benchmark`1.#ctor(System.Action{`0}[],System.Action{System.String})')
  - [_computeMethods](#F-MarkSFrancis-Benchmark-Benchmark`1-_computeMethods 'MarkSFrancis.Benchmark.Benchmark`1._computeMethods')
  - [_log](#F-MarkSFrancis-Benchmark-Benchmark`1-_log 'MarkSFrancis.Benchmark.Benchmark`1._log')
  - [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods')
  - [WriteToLog](#P-MarkSFrancis-Benchmark-Benchmark`1-WriteToLog 'MarkSFrancis.Benchmark.Benchmark`1.WriteToLog')
  - [GenerateValues(generateValue,arr)](#M-MarkSFrancis-Benchmark-Benchmark`1-GenerateValues-System-Func{System-Int64,`0},`0[]- 'MarkSFrancis.Benchmark.Benchmark`1.GenerateValues(System.Func{System.Int64,`0},`0[])')
  - [LogIfVerbose(message)](#M-MarkSFrancis-Benchmark-Benchmark`1-LogIfVerbose-System-String- 'MarkSFrancis.Benchmark.Benchmark`1.LogIfVerbose(System.String)')
  - [Run(benchmarkWithValues)](#M-MarkSFrancis-Benchmark-Benchmark`1-Run-`0[]- 'MarkSFrancis.Benchmark.Benchmark`1.Run(`0[])')
  - [Run(generateValue,numberOfValuesToGenerate)](#M-MarkSFrancis-Benchmark-Benchmark`1-Run-System-Func{System-Int64,`0},System-Int64- 'MarkSFrancis.Benchmark.Benchmark`1.Run(System.Func{System.Int64,`0},System.Int64)')
- [BenchmarkSection](#T-MarkSFrancis-Benchmark-Section-BenchmarkSection 'MarkSFrancis.Benchmark.Section.BenchmarkSection')
  - [#ctor(benchmarkSectionTime)](#M-MarkSFrancis-Benchmark-Section-BenchmarkSection-#ctor-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime@- 'MarkSFrancis.Benchmark.Section.BenchmarkSection.#ctor(MarkSFrancis.Benchmark.Section.BenchmarkSectionTime@)')
  - [Dispose()](#M-MarkSFrancis-Benchmark-Section-BenchmarkSection-Dispose 'MarkSFrancis.Benchmark.Section.BenchmarkSection.Dispose')
- [BenchmarkSectionTime](#T-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime 'MarkSFrancis.Benchmark.Section.BenchmarkSectionTime')
  - [TimeTaken](#P-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime-TimeTaken 'MarkSFrancis.Benchmark.Section.BenchmarkSectionTime.TimeTaken')
- [ErrorFactoryExtensions](#T-MarkSFrancis-Benchmark-ErrorFactoryExtensions 'MarkSFrancis.Benchmark.ErrorFactoryExtensions')
  - [BenchmarkNotFinished(factory)](#M-MarkSFrancis-Benchmark-ErrorFactoryExtensions-BenchmarkNotFinished-MarkSFrancis-ErrorFactory- 'MarkSFrancis.Benchmark.ErrorFactoryExtensions.BenchmarkNotFinished(MarkSFrancis.ErrorFactory)')

<a name='assembly'></a>
# MarkSFrancis.Benchmark [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Benchmark-Benchmark'></a>
## Benchmark [#](#T-MarkSFrancis-Benchmark-Benchmark 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Benchmark

##### Summary

Benchmark a function or series of functions, timing how long each function takes to run a certain number of times

<a name='M-MarkSFrancis-Benchmark-Benchmark-#ctor-System-Action[],System-Action{System-String}-'></a>
### #ctor(computeMethods,log) `constructor` [#](#M-MarkSFrancis-Benchmark-Benchmark-#ctor-System-Action[],System-Action{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [Benchmark](#T-MarkSFrancis-Benchmark-Benchmark 'MarkSFrancis.Benchmark.Benchmark')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| computeMethods | [System.Action[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action[] 'System.Action[]') | The methods to benchmark |
| log | [System.Action{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{System.String}') | The function called when events such as "values generated" occur, with the event description passed in |

<a name='F-MarkSFrancis-Benchmark-Benchmark-_computeMethods'></a>
### _computeMethods `constants` [#](#F-MarkSFrancis-Benchmark-Benchmark-_computeMethods 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The methods that are being benchmarked

<a name='F-MarkSFrancis-Benchmark-Benchmark-_log'></a>
### _log `constants` [#](#F-MarkSFrancis-Benchmark-Benchmark-_log 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The method that logs events

<a name='P-MarkSFrancis-Benchmark-Benchmark-ComputeMethods'></a>
### ComputeMethods `property` [#](#P-MarkSFrancis-Benchmark-Benchmark-ComputeMethods 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The methods that are being benchmarked

<a name='P-MarkSFrancis-Benchmark-Benchmark-WriteToLog'></a>
### WriteToLog `property` [#](#P-MarkSFrancis-Benchmark-Benchmark-WriteToLog 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether to log events

<a name='M-MarkSFrancis-Benchmark-Benchmark-LogIfVerbose-System-String-'></a>
### LogIfVerbose(message) `method` [#](#M-MarkSFrancis-Benchmark-Benchmark-LogIfVerbose-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Logs to the logging method if [WriteToLog](#P-MarkSFrancis-Benchmark-Benchmark-WriteToLog 'MarkSFrancis.Benchmark.Benchmark.WriteToLog') is `true`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to log |

<a name='M-MarkSFrancis-Benchmark-Benchmark-Run-System-Int64-'></a>
### Run() `method` [#](#M-MarkSFrancis-Benchmark-Benchmark-Run-System-Int64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Benchmarks all methods, and returns how long each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark.ComputeMethods') took to compute all methods in a [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') array

##### Returns

How long each [_computeMethods](#F-MarkSFrancis-Benchmark-Benchmark-_computeMethods 'MarkSFrancis.Benchmark.Benchmark._computeMethods') took to process all values

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Benchmark-Benchmark`1'></a>
## Benchmark\`1 [#](#T-MarkSFrancis-Benchmark-Benchmark`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Benchmark

##### Summary

Benchmark a function or series of functions by generating values and then sending those values to each function, timing how long each function takes to compute all values

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type passed to each function as an input |

<a name='M-MarkSFrancis-Benchmark-Benchmark`1-#ctor-System-Action{`0}[],System-Action{System-String}-'></a>
### #ctor(computeMethods,log) `constructor` [#](#M-MarkSFrancis-Benchmark-Benchmark`1-#ctor-System-Action{`0}[],System-Action{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [Benchmark\`1](#T-MarkSFrancis-Benchmark-Benchmark`1 'MarkSFrancis.Benchmark.Benchmark`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| computeMethods | [System.Action{\`0}[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{`0}[]') | The methods to benchmark |
| log | [System.Action{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{System.String}') | The function called when events such as "values generated" occur, with the event description passed in |

<a name='F-MarkSFrancis-Benchmark-Benchmark`1-_computeMethods'></a>
### _computeMethods `constants` [#](#F-MarkSFrancis-Benchmark-Benchmark`1-_computeMethods 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The methods that are being benchmarked

<a name='F-MarkSFrancis-Benchmark-Benchmark`1-_log'></a>
### _log `constants` [#](#F-MarkSFrancis-Benchmark-Benchmark`1-_log 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The method that logs events

<a name='P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods'></a>
### ComputeMethods `property` [#](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The methods that are being benchmarked

<a name='P-MarkSFrancis-Benchmark-Benchmark`1-WriteToLog'></a>
### WriteToLog `property` [#](#P-MarkSFrancis-Benchmark-Benchmark`1-WriteToLog 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether to log events

<a name='M-MarkSFrancis-Benchmark-Benchmark`1-GenerateValues-System-Func{System-Int64,`0},`0[]-'></a>
### GenerateValues(generateValue,arr) `method` [#](#M-MarkSFrancis-Benchmark-Benchmark`1-GenerateValues-System-Func{System-Int64,`0},`0[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generates a number of values using a function

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| generateValue | [System.Func{System.Int64,\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Int64,`0}') | The function used to generate values. The number of values generated so far is passed in as a parameter to the function |
| arr | [\`0[]](#T-`0[] '`0[]') | The array to fill with generated values |

<a name='M-MarkSFrancis-Benchmark-Benchmark`1-LogIfVerbose-System-String-'></a>
### LogIfVerbose(message) `method` [#](#M-MarkSFrancis-Benchmark-Benchmark`1-LogIfVerbose-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Logs to the logging method if [WriteToLog](#P-MarkSFrancis-Benchmark-Benchmark`1-WriteToLog 'MarkSFrancis.Benchmark.Benchmark`1.WriteToLog') is `true`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to log |

<a name='M-MarkSFrancis-Benchmark-Benchmark`1-Run-`0[]-'></a>
### Run(benchmarkWithValues) `method` [#](#M-MarkSFrancis-Benchmark-Benchmark`1-Run-`0[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Benchmarks all methods, and returns how long each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods') took to compute all the `benchmarkWithValues`

##### Returns

How long each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods') took to process all values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| benchmarkWithValues | [\`0[]](#T-`0[] '`0[]') | The values to pass to each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods') when benchmarking them |

<a name='M-MarkSFrancis-Benchmark-Benchmark`1-Run-System-Func{System-Int64,`0},System-Int64-'></a>
### Run(generateValue,numberOfValuesToGenerate) `method` [#](#M-MarkSFrancis-Benchmark-Benchmark`1-Run-System-Func{System-Int64,`0},System-Int64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Benchmarks all methods, and returns how long each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods') took to compute all the `generateValue`s

##### Returns

How long each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods') took to process all values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| generateValue | [System.Func{System.Int64,\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Int64,`0}') | The method used to generate values to pass to each of the [ComputeMethods](#P-MarkSFrancis-Benchmark-Benchmark`1-ComputeMethods 'MarkSFrancis.Benchmark.Benchmark`1.ComputeMethods') when benchmarking them. The number of values generated so far is passed as a parameter |
| numberOfValuesToGenerate | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The number of values to generate with `generateValue` |

<a name='T-MarkSFrancis-Benchmark-Section-BenchmarkSection'></a>
## BenchmarkSection [#](#T-MarkSFrancis-Benchmark-Section-BenchmarkSection 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Benchmark.Section

##### Summary

A benchmark of a section of code, marked out by a dispose pattern

<a name='M-MarkSFrancis-Benchmark-Section-BenchmarkSection-#ctor-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime@-'></a>
### #ctor(benchmarkSectionTime) `constructor` [#](#M-MarkSFrancis-Benchmark-Section-BenchmarkSection-#ctor-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new benchmarked section, with a variable to store the execution time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| benchmarkSectionTime | [MarkSFrancis.Benchmark.Section.BenchmarkSectionTime@](#T-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime@ 'MarkSFrancis.Benchmark.Section.BenchmarkSectionTime@') | Where the execution time will be stored when the section is disposed |

<a name='M-MarkSFrancis-Benchmark-Section-BenchmarkSection-Dispose'></a>
### Dispose() `method` [#](#M-MarkSFrancis-Benchmark-Section-BenchmarkSection-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dipose of this [BenchmarkSection](#T-MarkSFrancis-Benchmark-Section-BenchmarkSection 'MarkSFrancis.Benchmark.Section.BenchmarkSection'), and finish the executing [BenchmarkSectionTime](#T-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime 'MarkSFrancis.Benchmark.Section.BenchmarkSectionTime')

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime'></a>
## BenchmarkSectionTime [#](#T-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Benchmark.Section

##### Summary

The amount of time a [BenchmarkSection](#T-MarkSFrancis-Benchmark-Section-BenchmarkSection 'MarkSFrancis.Benchmark.Section.BenchmarkSection') took to execute

<a name='P-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime-TimeTaken'></a>
### TimeTaken `property` [#](#P-MarkSFrancis-Benchmark-Section-BenchmarkSectionTime-TimeTaken 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The amount of time the section took to execute

<a name='T-MarkSFrancis-Benchmark-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-Benchmark-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Benchmark

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='M-MarkSFrancis-Benchmark-ErrorFactoryExtensions-BenchmarkNotFinished-MarkSFrancis-ErrorFactory-'></a>
### BenchmarkNotFinished(factory) `method` [#](#M-MarkSFrancis-Benchmark-ErrorFactoryExtensions-BenchmarkNotFinished-MarkSFrancis-ErrorFactory- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

An error that explains that the benchmark's time cannot be retrieved until the section finishes executing

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The factory to extend |
