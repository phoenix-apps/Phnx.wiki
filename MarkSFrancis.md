<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [AsyncExtensions](#T-MarkSFrancis-Extensions-AsyncExtensions 'MarkSFrancis.Extensions.AsyncExtensions')
  - [InvokeAsync(action,withContext)](#M-MarkSFrancis-Extensions-AsyncExtensions-InvokeAsync-System-Action,System-Boolean- 'MarkSFrancis.Extensions.AsyncExtensions.InvokeAsync(System.Action,System.Boolean)')
  - [InvokeAsync\`\`1(func,withContext)](#M-MarkSFrancis-Extensions-AsyncExtensions-InvokeAsync``1-System-Func{``0},System-Boolean- 'MarkSFrancis.Extensions.AsyncExtensions.InvokeAsync``1(System.Func{``0},System.Boolean)')
- [BooleanExtensions](#T-MarkSFrancis-Extensions-BooleanExtensions 'MarkSFrancis.Extensions.BooleanExtensions')
  - [ToString(condition,trueText,falseText)](#M-MarkSFrancis-Extensions-BooleanExtensions-ToString-System-Boolean,System-String,System-String- 'MarkSFrancis.Extensions.BooleanExtensions.ToString(System.Boolean,System.String,System.String)')
- [ByteExtensions](#T-MarkSFrancis-Extensions-Numeric-ByteExtensions 'MarkSFrancis.Extensions.Numeric.ByteExtensions')
  - [RoundToNearest(valueToRound,toNearest)](#M-MarkSFrancis-Extensions-Numeric-ByteExtensions-RoundToNearest-System-Byte,System-Byte- 'MarkSFrancis.Extensions.Numeric.ByteExtensions.RoundToNearest(System.Byte,System.Byte)')
  - [ToHex(b)](#M-MarkSFrancis-Extensions-Numeric-ByteExtensions-ToHex-System-Byte- 'MarkSFrancis.Extensions.Numeric.ByteExtensions.ToHex(System.Byte)')
  - [ToHex(b)](#M-MarkSFrancis-Extensions-Numeric-ByteExtensions-ToHex-System-Byte[]- 'MarkSFrancis.Extensions.Numeric.ByteExtensions.ToHex(System.Byte[])')
- [CharExtensions](#T-MarkSFrancis-Extensions-CharExtensions 'MarkSFrancis.Extensions.CharExtensions')
  - [ToString(character,repeat)](#M-MarkSFrancis-Extensions-CharExtensions-ToString-System-Char,System-Int32- 'MarkSFrancis.Extensions.CharExtensions.ToString(System.Char,System.Int32)')
- [ComparerHelpers](#T-MarkSFrancis-ComparerHelpers 'MarkSFrancis.ComparerHelpers')
  - [DefaultComparer\`\`1()](#M-MarkSFrancis-ComparerHelpers-DefaultComparer``1 'MarkSFrancis.ComparerHelpers.DefaultComparer``1')
  - [DefaultEqualityComparer\`\`1()](#M-MarkSFrancis-ComparerHelpers-DefaultEqualityComparer``1 'MarkSFrancis.ComparerHelpers.DefaultEqualityComparer``1')
- [ConverterHelpers](#T-MarkSFrancis-ConverterHelpers 'MarkSFrancis.ConverterHelpers')
  - [GetDefaultConverter(convertFrom,convertTo)](#M-MarkSFrancis-ConverterHelpers-GetDefaultConverter-System-Type,System-Type- 'MarkSFrancis.ConverterHelpers.GetDefaultConverter(System.Type,System.Type)')
  - [GetDefaultConverter\`\`2()](#M-MarkSFrancis-ConverterHelpers-GetDefaultConverter``2 'MarkSFrancis.ConverterHelpers.GetDefaultConverter``2')
- [DateTimeExtensions](#T-MarkSFrancis-Extensions-Time-DateTimeExtensions 'MarkSFrancis.Extensions.Time.DateTimeExtensions')
  - [Epoch](#F-MarkSFrancis-Extensions-Time-DateTimeExtensions-Epoch 'MarkSFrancis.Extensions.Time.DateTimeExtensions.Epoch')
  - [Age(dob,dobTimeZone)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-Age-System-DateTime,System-TimeZoneInfo- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.Age(System.DateTime,System.TimeZoneInfo)')
  - [AgeUtc(dob)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AgeUtc-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.AgeUtc(System.DateTime)')
  - [AsDateString(dt,numericDate)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AsDateString-System-DateTime,System-Boolean- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.AsDateString(System.DateTime,System.Boolean)')
  - [AsTimeString(dt,includeSeconds)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AsTimeString-System-DateTime,System-Boolean- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.AsTimeString(System.DateTime,System.Boolean)')
  - [EndOfDay(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfDay-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.EndOfDay(System.DateTime)')
  - [EndOfMonth(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfMonth-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.EndOfMonth(System.DateTime)')
  - [EndOfWeek(dt,weekStartMonday)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfWeek-System-DateTime,System-Boolean- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.EndOfWeek(System.DateTime,System.Boolean)')
  - [EndOfYear(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfYear-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.EndOfYear(System.DateTime)')
  - [IsAfternoon(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsAfternoon-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsAfternoon(System.DateTime)')
  - [IsInTheFuture(dt,dtTimeZone)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInTheFuture-System-DateTime,System-TimeZoneInfo- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsInTheFuture(System.DateTime,System.TimeZoneInfo)')
  - [IsInTheFutureUtc(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInTheFutureUtc-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsInTheFutureUtc(System.DateTime)')
  - [IsInThePast(dt,dtTimeZone)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInThePast-System-DateTime,System-TimeZoneInfo- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsInThePast(System.DateTime,System.TimeZoneInfo)')
  - [IsInThePastUtc(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInThePastUtc-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsInThePastUtc(System.DateTime)')
  - [IsMorning(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsMorning-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsMorning(System.DateTime)')
  - [IsToday(dt,dtTimeZone)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsToday-System-DateTime,System-TimeZoneInfo- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsToday(System.DateTime,System.TimeZoneInfo)')
  - [IsTodayUtc(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsTodayUtc-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsTodayUtc(System.DateTime)')
  - [IsWeekend(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsWeekend-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.IsWeekend(System.DateTime)')
  - [SetTime(dt,hour,minute,second,millisecond)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-SetTime-System-DateTime,System-Int32,System-Int32,System-Int32,System-Int32- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.SetTime(System.DateTime,System.Int32,System.Int32,System.Int32,System.Int32)')
  - [StartOfWeek(dt,weekStartMonday)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-StartOfWeek-System-DateTime,System-Boolean- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.StartOfWeek(System.DateTime,System.Boolean)')
  - [ToEpochTimeSpan(dt)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToEpochTimeSpan-System-DateTime- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.ToEpochTimeSpan(System.DateTime)')
  - [ToLocal(dt,timeZone)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToLocal-System-DateTime,System-TimeZoneInfo- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.ToLocal(System.DateTime,System.TimeZoneInfo)')
  - [ToUtc(dt,timeZone)](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToUtc-System-DateTime,System-TimeZoneInfo- 'MarkSFrancis.Extensions.Time.DateTimeExtensions.ToUtc(System.DateTime,System.TimeZoneInfo)')
- [DecimalExtensions](#T-MarkSFrancis-Extensions-Numeric-DecimalExtensions 'MarkSFrancis.Extensions.Numeric.DecimalExtensions')
  - [RoundToNearest(valueToRound,toNearest)](#M-MarkSFrancis-Extensions-Numeric-DecimalExtensions-RoundToNearest-System-Decimal,System-Decimal- 'MarkSFrancis.Extensions.Numeric.DecimalExtensions.RoundToNearest(System.Decimal,System.Decimal)')
  - [ToMoney(value,currencySymbol,symbolBeforeValue)](#M-MarkSFrancis-Extensions-Numeric-DecimalExtensions-ToMoney-System-Decimal,System-String,System-Boolean- 'MarkSFrancis.Extensions.Numeric.DecimalExtensions.ToMoney(System.Decimal,System.String,System.Boolean)')
- [DoubleExtensions](#T-MarkSFrancis-Extensions-Numeric-DoubleExtensions 'MarkSFrancis.Extensions.Numeric.DoubleExtensions')
  - [RoundToNearest(valueToRound,toNearest)](#M-MarkSFrancis-Extensions-Numeric-DoubleExtensions-RoundToNearest-System-Double,System-Double- 'MarkSFrancis.Extensions.Numeric.DoubleExtensions.RoundToNearest(System.Double,System.Double)')
  - [ToMoney(value,currencySymbol,symbolBeforeValue)](#M-MarkSFrancis-Extensions-Numeric-DoubleExtensions-ToMoney-System-Double,System-String,System-Boolean- 'MarkSFrancis.Extensions.Numeric.DoubleExtensions.ToMoney(System.Double,System.String,System.Boolean)')
- [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')
  - [Default](#F-MarkSFrancis-ErrorFactory-Default 'MarkSFrancis.ErrorFactory.Default')
  - [ArgumentLessThanZero(paramName)](#M-MarkSFrancis-ErrorFactory-ArgumentLessThanZero-System-String- 'MarkSFrancis.ErrorFactory.ArgumentLessThanZero(System.String)')
  - [ArgumentNull(paramName)](#M-MarkSFrancis-ErrorFactory-ArgumentNull-System-String- 'MarkSFrancis.ErrorFactory.ArgumentNull(System.String)')
  - [ArgumentNull(paramName,message)](#M-MarkSFrancis-ErrorFactory-ArgumentNull-System-String,System-String- 'MarkSFrancis.ErrorFactory.ArgumentNull(System.String,System.String)')
  - [ArgumentOutOfRange(paramName)](#M-MarkSFrancis-ErrorFactory-ArgumentOutOfRange-System-String- 'MarkSFrancis.ErrorFactory.ArgumentOutOfRange(System.String)')
  - [ArgumentOutOfRange(paramName,message)](#M-MarkSFrancis-ErrorFactory-ArgumentOutOfRange-System-String,System-String- 'MarkSFrancis.ErrorFactory.ArgumentOutOfRange(System.String,System.String)')
  - [IndexOutOfRange(indexerName)](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String- 'MarkSFrancis.ErrorFactory.IndexOutOfRange(System.String)')
  - [IndexOutOfRange(indexerName,indexerValue)](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32- 'MarkSFrancis.ErrorFactory.IndexOutOfRange(System.String,System.Int32)')
  - [IndexOutOfRange(indexerName,indexerValue,collectionValuesCount)](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-Int32- 'MarkSFrancis.ErrorFactory.IndexOutOfRange(System.String,System.Int32,System.Int32)')
  - [IndexOutOfRange(indexerName,indexerValue,collectionName)](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-String- 'MarkSFrancis.ErrorFactory.IndexOutOfRange(System.String,System.Int32,System.String)')
  - [IndexOutOfRange(indexerName,indexerValue,collectionName,collectionValuesCount)](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-String,System-Int32- 'MarkSFrancis.ErrorFactory.IndexOutOfRange(System.String,System.Int32,System.String,System.Int32)')
  - [InvalidCast(paramName,castingFrom,castingTo)](#M-MarkSFrancis-ErrorFactory-InvalidCast-System-String,System-Type,System-Type- 'MarkSFrancis.ErrorFactory.InvalidCast(System.String,System.Type,System.Type)')
  - [InvalidCast(paramName,castingFrom,castingTo)](#M-MarkSFrancis-ErrorFactory-InvalidCast-System-String,System-String,System-String- 'MarkSFrancis.ErrorFactory.InvalidCast(System.String,System.String,System.String)')
  - [NotImplemented()](#M-MarkSFrancis-ErrorFactory-NotImplemented 'MarkSFrancis.ErrorFactory.NotImplemented')
  - [NotImplemented(todoNote)](#M-MarkSFrancis-ErrorFactory-NotImplemented-System-String- 'MarkSFrancis.ErrorFactory.NotImplemented(System.String)')
- [IntExtensions](#T-MarkSFrancis-Extensions-Numeric-IntExtensions 'MarkSFrancis.Extensions.Numeric.IntExtensions')
  - [RoundToNearest(valueToRound,toNearest)](#M-MarkSFrancis-Extensions-Numeric-IntExtensions-RoundToNearest-System-Int32,System-Int32- 'MarkSFrancis.Extensions.Numeric.IntExtensions.RoundToNearest(System.Int32,System.Int32)')
  - [ToString(number,minimumNumberOfDigitsToShow)](#M-MarkSFrancis-Extensions-Numeric-IntExtensions-ToString-System-Int32,System-Int32- 'MarkSFrancis.Extensions.Numeric.IntExtensions.ToString(System.Int32,System.Int32)')
- [LongExtensions](#T-MarkSFrancis-Extensions-Numeric-LongExtensions 'MarkSFrancis.Extensions.Numeric.LongExtensions')
  - [RoundToNearest(valueToRound,toNearest)](#M-MarkSFrancis-Extensions-Numeric-LongExtensions-RoundToNearest-System-Int64,System-Int64- 'MarkSFrancis.Extensions.Numeric.LongExtensions.RoundToNearest(System.Int64,System.Int64)')
  - [ToString(number,minimumNumberOfDigitsToShow)](#M-MarkSFrancis-Extensions-Numeric-LongExtensions-ToString-System-Int64,System-Int32- 'MarkSFrancis.Extensions.Numeric.LongExtensions.ToString(System.Int64,System.Int32)')
- [ObjectExtensions](#T-MarkSFrancis-Extensions-ObjectExtensions 'MarkSFrancis.Extensions.ObjectExtensions')
  - [Chain\`\`1(t,action)](#M-MarkSFrancis-Extensions-ObjectExtensions-Chain``1-``0,System-Action{``0}- 'MarkSFrancis.Extensions.ObjectExtensions.Chain``1(``0,System.Action{``0})')
  - [Is(o,t)](#M-MarkSFrancis-Extensions-ObjectExtensions-Is-System-Object,System-Type- 'MarkSFrancis.Extensions.ObjectExtensions.Is(System.Object,System.Type)')
  - [Is(childType,parentType)](#M-MarkSFrancis-Extensions-ObjectExtensions-Is-System-Type,System-Type- 'MarkSFrancis.Extensions.ObjectExtensions.Is(System.Type,System.Type)')
  - [IsEqualTo\`\`1(me,other)](#M-MarkSFrancis-Extensions-ObjectExtensions-IsEqualTo``1-``0,``0- 'MarkSFrancis.Extensions.ObjectExtensions.IsEqualTo``1(``0,``0)')
  - [SingleToIEnumerable\`\`1(single)](#M-MarkSFrancis-Extensions-ObjectExtensions-SingleToIEnumerable``1-``0- 'MarkSFrancis.Extensions.ObjectExtensions.SingleToIEnumerable``1(``0)')
- [StringExtensions](#T-MarkSFrancis-Extensions-StringExtensions 'MarkSFrancis.Extensions.StringExtensions')
  - [FromCamelAndPascalCase(str,startEachWordWithCapital)](#M-MarkSFrancis-Extensions-StringExtensions-FromCamelAndPascalCase-System-String,System-Boolean- 'MarkSFrancis.Extensions.StringExtensions.FromCamelAndPascalCase(System.String,System.Boolean)')
  - [IsEmptyOrWhitespace(str)](#M-MarkSFrancis-Extensions-StringExtensions-IsEmptyOrWhitespace-System-String- 'MarkSFrancis.Extensions.StringExtensions.IsEmptyOrWhitespace(System.String)')
  - [IsNullOrEmpty(str)](#M-MarkSFrancis-Extensions-StringExtensions-IsNullOrEmpty-System-String- 'MarkSFrancis.Extensions.StringExtensions.IsNullOrEmpty(System.String)')
  - [Join\`\`1(separator,values)](#M-MarkSFrancis-Extensions-StringExtensions-Join``1-System-Collections-Generic-IEnumerable{``0},System-String- 'MarkSFrancis.Extensions.StringExtensions.Join``1(System.Collections.Generic.IEnumerable{``0},System.String)')
  - [Remove(s,charsToRemove)](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Char[]- 'MarkSFrancis.Extensions.StringExtensions.Remove(System.String,System.Char[])')
  - [Remove(s,charsToRemove)](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Collections-Generic-IEnumerable{System-Char}- 'MarkSFrancis.Extensions.StringExtensions.Remove(System.String,System.Collections.Generic.IEnumerable{System.Char})')
  - [Remove(s,textToRemove)](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-String- 'MarkSFrancis.Extensions.StringExtensions.Remove(System.String,System.String)')
  - [Remove(s,textToRemove)](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-String[]- 'MarkSFrancis.Extensions.StringExtensions.Remove(System.String,System.String[])')
  - [Remove(s,textToRemove)](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Extensions.StringExtensions.Remove(System.String,System.Collections.Generic.IEnumerable{System.String})')
  - [ToCamelCase(str,firstCharIsUpper)](#M-MarkSFrancis-Extensions-StringExtensions-ToCamelCase-System-String,System-Boolean- 'MarkSFrancis.Extensions.StringExtensions.ToCamelCase(System.String,System.Boolean)')
  - [ToPascalCase(str)](#M-MarkSFrancis-Extensions-StringExtensions-ToPascalCase-System-String- 'MarkSFrancis.Extensions.StringExtensions.ToPascalCase(System.String)')
- [TimeComponents](#T-MarkSFrancis-Extensions-Time-TimeComponents 'MarkSFrancis.Extensions.Time.TimeComponents')
- [TimeSpanExtensions](#T-MarkSFrancis-Extensions-Time-TimeSpanExtensions 'MarkSFrancis.Extensions.Time.TimeSpanExtensions')
  - [FromEpochTimeSpan(span)](#M-MarkSFrancis-Extensions-Time-TimeSpanExtensions-FromEpochTimeSpan-System-TimeSpan- 'MarkSFrancis.Extensions.Time.TimeSpanExtensions.FromEpochTimeSpan(System.TimeSpan)')
  - [ToString(ts,tsComponents,longFormat)](#M-MarkSFrancis-Extensions-Time-TimeSpanExtensions-ToString-System-TimeSpan,MarkSFrancis-Extensions-Time-TimeComponents,System-Boolean- 'MarkSFrancis.Extensions.Time.TimeSpanExtensions.ToString(System.TimeSpan,MarkSFrancis.Extensions.Time.TimeComponents,System.Boolean)')
- [TypeExtensions](#T-MarkSFrancis-Extensions-TypeExtensions 'MarkSFrancis.Extensions.TypeExtensions')
  - [CreateInstance(type,args)](#M-MarkSFrancis-Extensions-TypeExtensions-CreateInstance-System-Type,System-Object[]- 'MarkSFrancis.Extensions.TypeExtensions.CreateInstance(System.Type,System.Object[])')

<a name='assembly'></a>
# MarkSFrancis [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Extensions-AsyncExtensions'></a>
## AsyncExtensions [#](#T-MarkSFrancis-Extensions-AsyncExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions

##### Summary

Extensions for [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') and [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action'), helping with asynchronous operations

<a name='M-MarkSFrancis-Extensions-AsyncExtensions-InvokeAsync-System-Action,System-Boolean-'></a>
### InvokeAsync(action,withContext) `method` [#](#M-MarkSFrancis-Extensions-AsyncExtensions-InvokeAsync-System-Action,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Invoke a method asynchronously

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The method to invoke |
| withContext | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to preserve the [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current'). This should generally be set to `true` if you're writing a library |

<a name='M-MarkSFrancis-Extensions-AsyncExtensions-InvokeAsync``1-System-Func{``0},System-Boolean-'></a>
### InvokeAsync\`\`1(func,withContext) `method` [#](#M-MarkSFrancis-Extensions-AsyncExtensions-InvokeAsync``1-System-Func{``0},System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Invoke a method asynchronously

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The method to invoke |
| withContext | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to preserve the [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current'). This should generally be set to `true` if you're writing a library |

<a name='T-MarkSFrancis-Extensions-BooleanExtensions'></a>
## BooleanExtensions [#](#T-MarkSFrancis-Extensions-BooleanExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions

##### Summary

Extensions for [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean')

<a name='M-MarkSFrancis-Extensions-BooleanExtensions-ToString-System-Boolean,System-String,System-String-'></a>
### ToString(condition,trueText,falseText) `method` [#](#M-MarkSFrancis-Extensions-BooleanExtensions-ToString-System-Boolean,System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert a [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') to a string, with set values for what to display in each case

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| condition | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to display `trueText` or `falseText` |
| trueText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to return if `condition` is `true` |
| falseText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to return if `condition` is `false` |

<a name='T-MarkSFrancis-Extensions-Numeric-ByteExtensions'></a>
## ByteExtensions [#](#T-MarkSFrancis-Extensions-Numeric-ByteExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Numeric

##### Summary

Extensions for [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')

<a name='M-MarkSFrancis-Extensions-Numeric-ByteExtensions-RoundToNearest-System-Byte,System-Byte-'></a>
### RoundToNearest(valueToRound,toNearest) `method` [#](#M-MarkSFrancis-Extensions-Numeric-ByteExtensions-RoundToNearest-System-Byte,System-Byte- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Round to the nearest value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToRound | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The value to be rounded |
| toNearest | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The value to round to |

<a name='M-MarkSFrancis-Extensions-Numeric-ByteExtensions-ToHex-System-Byte-'></a>
### ToHex(b) `method` [#](#M-MarkSFrancis-Extensions-Numeric-ByteExtensions-ToHex-System-Byte- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts the byte to a hex code equivalent

##### Returns

The equivalent hex code

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| b | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The byte to convert to hex |

<a name='M-MarkSFrancis-Extensions-Numeric-ByteExtensions-ToHex-System-Byte[]-'></a>
### ToHex(b) `method` [#](#M-MarkSFrancis-Extensions-Numeric-ByteExtensions-ToHex-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts the bytes to a hex code equivalent

##### Returns

The equivalent hex code

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| b | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The bytes to convert to hex |

<a name='T-MarkSFrancis-Extensions-CharExtensions'></a>
## CharExtensions [#](#T-MarkSFrancis-Extensions-CharExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions

##### Summary

Extensions for [Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char')

<a name='M-MarkSFrancis-Extensions-CharExtensions-ToString-System-Char,System-Int32-'></a>
### ToString(character,repeat) `method` [#](#M-MarkSFrancis-Extensions-CharExtensions-ToString-System-Char,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert a character to a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String'), with a number of times this character should be repeated in the new [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| character | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The character to create the new string from |
| repeat | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times to put the `character` in the new string |

<a name='T-MarkSFrancis-ComparerHelpers'></a>
## ComparerHelpers [#](#T-MarkSFrancis-ComparerHelpers 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis

##### Summary

A set of methods to help with comparing objects

<a name='M-MarkSFrancis-ComparerHelpers-DefaultComparer``1'></a>
### DefaultComparer\`\`1() `method` [#](#M-MarkSFrancis-ComparerHelpers-DefaultComparer``1 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the default comparer for `T`

##### Returns

The default comparer for `T`

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type to get the default comparer for |

<a name='M-MarkSFrancis-ComparerHelpers-DefaultEqualityComparer``1'></a>
### DefaultEqualityComparer\`\`1() `method` [#](#M-MarkSFrancis-ComparerHelpers-DefaultEqualityComparer``1 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the default equality comparer for `T`

##### Returns

The default equality comparer for `T`

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type to get the default equality comparer for |

<a name='T-MarkSFrancis-ConverterHelpers'></a>
## ConverterHelpers [#](#T-MarkSFrancis-ConverterHelpers 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis

##### Summary

A set of methods to help with converting to and from objects

<a name='M-MarkSFrancis-ConverterHelpers-GetDefaultConverter-System-Type,System-Type-'></a>
### GetDefaultConverter(convertFrom,convertTo) `method` [#](#M-MarkSFrancis-ConverterHelpers-GetDefaultConverter-System-Type,System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

If `convertFrom` implements `convertTo`, it returns a method that simply casts between the two. If not, this gets the default [IConvertible](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IConvertible 'System.IConvertible') implementation for converting to `convertTo`

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| convertFrom | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to convert from |
| convertTo | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to convert to |

<a name='M-MarkSFrancis-ConverterHelpers-GetDefaultConverter``2'></a>
### GetDefaultConverter\`\`2() `method` [#](#M-MarkSFrancis-ConverterHelpers-GetDefaultConverter``2 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

If `TConvertFrom` implements `TConvertTo`, it returns a method that simply casts between the two. If not, this gets the default [IConvertible](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IConvertible 'System.IConvertible') implementation for converting to `TConvertTo`

##### Returns



##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TConvertFrom | The type to convert from |
| TConvertTo | The type to convert to |

<a name='T-MarkSFrancis-Extensions-Time-DateTimeExtensions'></a>
## DateTimeExtensions [#](#T-MarkSFrancis-Extensions-Time-DateTimeExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Time

##### Summary

Extensions for [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime')

<a name='F-MarkSFrancis-Extensions-Time-DateTimeExtensions-Epoch'></a>
### Epoch `constants` [#](#F-MarkSFrancis-Extensions-Time-DateTimeExtensions-Epoch 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

1st of January, 1970. Used by JavaScript to represent when time began

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-Age-System-DateTime,System-TimeZoneInfo-'></a>
### Age(dob,dobTimeZone) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-Age-System-DateTime,System-TimeZoneInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a person's age from their date of birth and the time zone they were born in

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dob | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The person's date of birth |
| dobTimeZone | [System.TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo') | The time zone that the person was born in |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AgeUtc-System-DateTime-'></a>
### AgeUtc(dob) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AgeUtc-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a person's age from their date of birth in UTC time zone

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dob | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The person's date of birth in UTC time zone |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AsDateString-System-DateTime,System-Boolean-'></a>
### AsDateString(dt,numericDate) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AsDateString-System-DateTime,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts `dt` to a string, displaying only the [Date](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.Date 'System.DateTime.Date') component

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to convert |
| numericDate | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to show the date in a numeric format (e.g 1/1/2001) or a text format (e.g 1st January 2001) |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AsTimeString-System-DateTime,System-Boolean-'></a>
### AsTimeString(dt,includeSeconds) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-AsTimeString-System-DateTime,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts `dt` to a string, displaying only the [TimeOfDay](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.TimeOfDay 'System.DateTime.TimeOfDay') component

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to convert |
| includeSeconds | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to include seconds in the time format (e.g 00:00 vs 00:00:00) |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfDay-System-DateTime-'></a>
### EndOfDay(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfDay-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') representing the time of the very end of the day that `dt` is within

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to get the end of the day of |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfMonth-System-DateTime-'></a>
### EndOfMonth(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfMonth-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') representing the time of the very end of the month that `dt` is within

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to get the end of the month of |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfWeek-System-DateTime,System-Boolean-'></a>
### EndOfWeek(dt,weekStartMonday) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfWeek-System-DateTime,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') representing the very end of the week

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to get the end of the week of |
| weekStartMonday | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the week starts on a Monday (`true`) or Sunday (`false`) |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfYear-System-DateTime-'></a>
### EndOfYear(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-EndOfYear-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') representing the time of the very end of the year that `dt` is within

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to get the end of the year of |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsAfternoon-System-DateTime-'></a>
### IsAfternoon(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsAfternoon-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` is in the afternoon

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInTheFuture-System-DateTime,System-TimeZoneInfo-'></a>
### IsInTheFuture(dt,dtTimeZone) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInTheFuture-System-DateTime,System-TimeZoneInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` (localized) is in the future

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |
| dtTimeZone | [System.TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo') | The time zone that `dt` is in |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInTheFutureUtc-System-DateTime-'></a>
### IsInTheFutureUtc(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInTheFutureUtc-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` (UTC) is in the future

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInThePast-System-DateTime,System-TimeZoneInfo-'></a>
### IsInThePast(dt,dtTimeZone) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInThePast-System-DateTime,System-TimeZoneInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` (localized) is in the past

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |
| dtTimeZone | [System.TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo') | The time zone that `dt` is in |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInThePastUtc-System-DateTime-'></a>
### IsInThePastUtc(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsInThePastUtc-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` (UTC) is in the past

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsMorning-System-DateTime-'></a>
### IsMorning(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsMorning-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` is in the morning

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsToday-System-DateTime,System-TimeZoneInfo-'></a>
### IsToday(dt,dtTimeZone) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsToday-System-DateTime,System-TimeZoneInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` (localized) is within today

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |
| dtTimeZone | [System.TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo') | The time zone that `dt` is in |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsTodayUtc-System-DateTime-'></a>
### IsTodayUtc(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsTodayUtc-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` (UTC) is within today

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsWeekend-System-DateTime-'></a>
### IsWeekend(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-IsWeekend-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether `dt` is within a weekend

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to check |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-SetTime-System-DateTime,System-Int32,System-Int32,System-Int32,System-Int32-'></a>
### SetTime(dt,hour,minute,second,millisecond) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-SetTime-System-DateTime,System-Int32,System-Int32,System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets the time of `dt` to a value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to change |
| hour | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The hour to assign |
| minute | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The minute to assign |
| second | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The second to assign |
| millisecond | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The millisecond to assign |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-StartOfWeek-System-DateTime,System-Boolean-'></a>
### StartOfWeek(dt,weekStartMonday) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-StartOfWeek-System-DateTime,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') representing the start of the week

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to get the start of the week of |
| weekStartMonday | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the week starts on a Monday (`true`) or Sunday (`false`) |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToEpochTimeSpan-System-DateTime-'></a>
### ToEpochTimeSpan(dt) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToEpochTimeSpan-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts `dt` to a [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') after [Epoch](#F-MarkSFrancis-Extensions-Time-DateTimeExtensions-Epoch 'MarkSFrancis.Extensions.Time.DateTimeExtensions.Epoch')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to convert |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToLocal-System-DateTime,System-TimeZoneInfo-'></a>
### ToLocal(dt,timeZone) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToLocal-System-DateTime,System-TimeZoneInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert `dt` from UTC to a time zone

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to convert |
| timeZone | [System.TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo') | The time zone to convert to |

<a name='M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToUtc-System-DateTime,System-TimeZoneInfo-'></a>
### ToUtc(dt,timeZone) `method` [#](#M-MarkSFrancis-Extensions-Time-DateTimeExtensions-ToUtc-System-DateTime,System-TimeZoneInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert `dt` to UTC given its [TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') to convert |
| timeZone | [System.TimeZoneInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeZoneInfo 'System.TimeZoneInfo') | The time zone to convert from |

<a name='T-MarkSFrancis-Extensions-Numeric-DecimalExtensions'></a>
## DecimalExtensions [#](#T-MarkSFrancis-Extensions-Numeric-DecimalExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Numeric

##### Summary

Extensions for [Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal')

<a name='M-MarkSFrancis-Extensions-Numeric-DecimalExtensions-RoundToNearest-System-Decimal,System-Decimal-'></a>
### RoundToNearest(valueToRound,toNearest) `method` [#](#M-MarkSFrancis-Extensions-Numeric-DecimalExtensions-RoundToNearest-System-Decimal,System-Decimal- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Round to the nearest value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToRound | [System.Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal') | The value to be rounded |
| toNearest | [System.Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal') | The value to round to |

<a name='M-MarkSFrancis-Extensions-Numeric-DecimalExtensions-ToMoney-System-Decimal,System-String,System-Boolean-'></a>
### ToMoney(value,currencySymbol,symbolBeforeValue) `method` [#](#M-MarkSFrancis-Extensions-Numeric-DecimalExtensions-ToMoney-System-Decimal,System-String,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Display the `value` as money

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Decimal](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Decimal 'System.Decimal') | The value to display as money |
| currencySymbol | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The currency symbol of the currency format to display |
| symbolBeforeValue | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the symbol should be placed before the value (such as $1.23 in the USA), or after (such as 1.23 € in France) |

<a name='T-MarkSFrancis-Extensions-Numeric-DoubleExtensions'></a>
## DoubleExtensions [#](#T-MarkSFrancis-Extensions-Numeric-DoubleExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Numeric

##### Summary

Extensions for [Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double')

<a name='M-MarkSFrancis-Extensions-Numeric-DoubleExtensions-RoundToNearest-System-Double,System-Double-'></a>
### RoundToNearest(valueToRound,toNearest) `method` [#](#M-MarkSFrancis-Extensions-Numeric-DoubleExtensions-RoundToNearest-System-Double,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Round to the nearest value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToRound | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The value to be rounded |
| toNearest | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The value to round to |

<a name='M-MarkSFrancis-Extensions-Numeric-DoubleExtensions-ToMoney-System-Double,System-String,System-Boolean-'></a>
### ToMoney(value,currencySymbol,symbolBeforeValue) `method` [#](#M-MarkSFrancis-Extensions-Numeric-DoubleExtensions-ToMoney-System-Double,System-String,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Display the `value` as money

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The value to display as money |
| currencySymbol | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The currency symbol of the currency format to display |
| symbolBeforeValue | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the symbol should be placed before the value (such as $1.23 in the USA), or after (such as 1.23 € in France) |

<a name='T-MarkSFrancis-ErrorFactory'></a>
## ErrorFactory [#](#T-MarkSFrancis-ErrorFactory 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis

##### Summary

An exception factory which contains a series of common errors and messages. To extend this object, use extension methods instead of inheriting

<a name='F-MarkSFrancis-ErrorFactory-Default'></a>
### Default `constants` [#](#F-MarkSFrancis-ErrorFactory-Default 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') available as a static object for use across the rest of the application

<a name='M-MarkSFrancis-ErrorFactory-ArgumentLessThanZero-System-String-'></a>
### ArgumentLessThanZero(paramName) `method` [#](#M-MarkSFrancis-ErrorFactory-ArgumentLessThanZero-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') for an argument that cannot be less than zero, but was passed with a negative value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that caused the exception |

<a name='M-MarkSFrancis-ErrorFactory-ArgumentNull-System-String-'></a>
### ArgumentNull(paramName) `method` [#](#M-MarkSFrancis-ErrorFactory-ArgumentNull-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') with the name of the parameter that caused this exception

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that caused the exception |

<a name='M-MarkSFrancis-ErrorFactory-ArgumentNull-System-String,System-String-'></a>
### ArgumentNull(paramName,message) `method` [#](#M-MarkSFrancis-ErrorFactory-ArgumentNull-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') with a specified error message and the name of the parameter that caused this exception

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that caused the exception |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A message that describes the error |

<a name='M-MarkSFrancis-ErrorFactory-ArgumentOutOfRange-System-String-'></a>
### ArgumentOutOfRange(paramName) `method` [#](#M-MarkSFrancis-ErrorFactory-ArgumentOutOfRange-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') with the name of the parameter that caused this exception

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that caused the exception |

<a name='M-MarkSFrancis-ErrorFactory-ArgumentOutOfRange-System-String,System-String-'></a>
### ArgumentOutOfRange(paramName,message) `method` [#](#M-MarkSFrancis-ErrorFactory-ArgumentOutOfRange-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') with a specified error message and the name of the parameter that caused this exception

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that caused the exception |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A message that describes the error |

<a name='M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String-'></a>
### IndexOutOfRange(indexerName) `method` [#](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [IndexOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IndexOutOfRangeException 'System.IndexOutOfRangeException') for an indexer that is outside a collection of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| indexerName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the indexer that caused the exception |

<a name='M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32-'></a>
### IndexOutOfRange(indexerName,indexerValue) `method` [#](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [IndexOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IndexOutOfRangeException 'System.IndexOutOfRangeException') for an indexer that is outside a collection of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| indexerName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the indexer that caused the exception |
| indexerValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The value of the indexer |

<a name='M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-Int32-'></a>
### IndexOutOfRange(indexerName,indexerValue,collectionValuesCount) `method` [#](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [IndexOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IndexOutOfRangeException 'System.IndexOutOfRangeException') for an indexer that is outside a collection of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| indexerName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the indexer that caused the exception |
| indexerValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The value of the indexer |
| collectionValuesCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of values in the collection that was being accessed by the indexer |

<a name='M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-String-'></a>
### IndexOutOfRange(indexerName,indexerValue,collectionName) `method` [#](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [IndexOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IndexOutOfRangeException 'System.IndexOutOfRangeException') for an indexer that is outside a collection of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| indexerName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the indexer that caused the exception |
| indexerValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The value of the indexer |
| collectionName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the collection of values that was being accessed by the indexer |

<a name='M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-String,System-Int32-'></a>
### IndexOutOfRange(indexerName,indexerValue,collectionName,collectionValuesCount) `method` [#](#M-MarkSFrancis-ErrorFactory-IndexOutOfRange-System-String,System-Int32,System-String,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [IndexOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IndexOutOfRangeException 'System.IndexOutOfRangeException') for an indexer that is outside a collection of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| indexerName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the indexer that caused the exception |
| indexerValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The value of the indexer |
| collectionName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the collection of values that was being accessed by the indexer |
| collectionValuesCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of values in the collection that was being accessed by the indexer |

<a name='M-MarkSFrancis-ErrorFactory-InvalidCast-System-String,System-Type,System-Type-'></a>
### InvalidCast(paramName,castingFrom,castingTo) `method` [#](#M-MarkSFrancis-ErrorFactory-InvalidCast-System-String,System-Type,System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [InvalidCastException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidCastException 'System.InvalidCastException') for a failed cast

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that could not be cast |
| castingFrom | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type being cast from |
| castingTo | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type being cast to |

<a name='M-MarkSFrancis-ErrorFactory-InvalidCast-System-String,System-String,System-String-'></a>
### InvalidCast(paramName,castingFrom,castingTo) `method` [#](#M-MarkSFrancis-ErrorFactory-InvalidCast-System-String,System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an [InvalidCastException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidCastException 'System.InvalidCastException') for a failed cast

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the parameter that could not be cast |
| castingFrom | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The type being cast from's full name |
| castingTo | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The type being cast to's full name |

<a name='M-MarkSFrancis-ErrorFactory-NotImplemented'></a>
### NotImplemented() `method` [#](#M-MarkSFrancis-ErrorFactory-NotImplemented 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') without a message

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-ErrorFactory-NotImplemented-System-String-'></a>
### NotImplemented(todoNote) `method` [#](#M-MarkSFrancis-ErrorFactory-NotImplemented-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') with a message

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| todoNote | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The TODO note. The message is prepended with "TODO: " automatically |

<a name='T-MarkSFrancis-Extensions-Numeric-IntExtensions'></a>
## IntExtensions [#](#T-MarkSFrancis-Extensions-Numeric-IntExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Numeric

##### Summary

Extensions for [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32')

<a name='M-MarkSFrancis-Extensions-Numeric-IntExtensions-RoundToNearest-System-Int32,System-Int32-'></a>
### RoundToNearest(valueToRound,toNearest) `method` [#](#M-MarkSFrancis-Extensions-Numeric-IntExtensions-RoundToNearest-System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Round to the nearest value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToRound | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The value to be rounded |
| toNearest | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The value to round to |

<a name='M-MarkSFrancis-Extensions-Numeric-IntExtensions-ToString-System-Int32,System-Int32-'></a>
### ToString(number,minimumNumberOfDigitsToShow) `method` [#](#M-MarkSFrancis-Extensions-Numeric-IntExtensions-ToString-System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert the `number` to a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') with a minimum number of digits that should be shown (e.g on a digital clock, time displays like 03:15, so the minimum number of digits for hours and minutes is 2)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| number | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number to convert to a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |
| minimumNumberOfDigitsToShow | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |

<a name='T-MarkSFrancis-Extensions-Numeric-LongExtensions'></a>
## LongExtensions [#](#T-MarkSFrancis-Extensions-Numeric-LongExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Numeric

##### Summary

Extensions for [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64')

<a name='M-MarkSFrancis-Extensions-Numeric-LongExtensions-RoundToNearest-System-Int64,System-Int64-'></a>
### RoundToNearest(valueToRound,toNearest) `method` [#](#M-MarkSFrancis-Extensions-Numeric-LongExtensions-RoundToNearest-System-Int64,System-Int64- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Round to the nearest value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueToRound | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The value to be rounded |
| toNearest | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The value to round to |

<a name='M-MarkSFrancis-Extensions-Numeric-LongExtensions-ToString-System-Int64,System-Int32-'></a>
### ToString(number,minimumNumberOfDigitsToShow) `method` [#](#M-MarkSFrancis-Extensions-Numeric-LongExtensions-ToString-System-Int64,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert the `number` to a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') with a minimum number of digits that should be shown (e.g on a digital clock, time displays like 03:15, so the minimum number of digits for hours and minutes is 2)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| number | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The number to convert to a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |
| minimumNumberOfDigitsToShow | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |

<a name='T-MarkSFrancis-Extensions-ObjectExtensions'></a>
## ObjectExtensions [#](#T-MarkSFrancis-Extensions-ObjectExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions

##### Summary

Extensions for [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object')

<a name='M-MarkSFrancis-Extensions-ObjectExtensions-Chain``1-``0,System-Action{``0}-'></a>
### Chain\`\`1(t,action) `method` [#](#M-MarkSFrancis-Extensions-ObjectExtensions-Chain``1-``0,System-Action{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Allow an action to be chained onto this object. Useful for chaining methods all related to the same object onto a single line

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| t | [\`\`0](#T-``0 '``0') | The object to chain actions to |
| action | [System.Action{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``0}') | The action to perform in the chain |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of object to chain actions to |

<a name='M-MarkSFrancis-Extensions-ObjectExtensions-Is-System-Object,System-Type-'></a>
### Is(o,t) `method` [#](#M-MarkSFrancis-Extensions-ObjectExtensions-Is-System-Object,System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Check whether an object is assignable to a type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| o | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to check |
| t | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to check if the object is assinable to |

<a name='M-MarkSFrancis-Extensions-ObjectExtensions-Is-System-Type,System-Type-'></a>
### Is(childType,parentType) `method` [#](#M-MarkSFrancis-Extensions-ObjectExtensions-Is-System-Type,System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Check whether a type is assignable to a type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| childType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to check |
| parentType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to check if the object is assinable to |

<a name='M-MarkSFrancis-Extensions-ObjectExtensions-IsEqualTo``1-``0,``0-'></a>
### IsEqualTo\`\`1(me,other) `method` [#](#M-MarkSFrancis-Extensions-ObjectExtensions-IsEqualTo``1-``0,``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Uses [Default](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1.Default 'System.Collections.Generic.EqualityComparer`1.Default') to determine whether two objects are identical

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| me | [\`\`0](#T-``0 '``0') | The first object to check |
| other | [\`\`0](#T-``0 '``0') | The second object to check |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of objects to check |

<a name='M-MarkSFrancis-Extensions-ObjectExtensions-SingleToIEnumerable``1-``0-'></a>
### SingleToIEnumerable\`\`1(single) `method` [#](#M-MarkSFrancis-Extensions-ObjectExtensions-SingleToIEnumerable``1-``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a single object to an [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1') of length 1

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| single | [\`\`0](#T-``0 '``0') | The value to place in the collection |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1') to create |

<a name='T-MarkSFrancis-Extensions-StringExtensions'></a>
## StringExtensions [#](#T-MarkSFrancis-Extensions-StringExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions

##### Summary

Extensions for [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

<a name='M-MarkSFrancis-Extensions-StringExtensions-FromCamelAndPascalCase-System-String,System-Boolean-'></a>
### FromCamelAndPascalCase(str,startEachWordWithCapital) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-FromCamelAndPascalCase-System-String,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a camel case or pascal case formatted string to a normal string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| str | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to convert |
| startEachWordWithCapital | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to start each word with a capital letter, such as in a title |

<a name='M-MarkSFrancis-Extensions-StringExtensions-IsEmptyOrWhitespace-System-String-'></a>
### IsEmptyOrWhitespace(str) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-IsEmptyOrWhitespace-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get if this string is `null`, [Empty](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String.Empty 'System.String.Empty'), or whitespace

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| str | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to check |

<a name='M-MarkSFrancis-Extensions-StringExtensions-IsNullOrEmpty-System-String-'></a>
### IsNullOrEmpty(str) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-IsNullOrEmpty-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get if this string is `null`, [Empty](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String.Empty 'System.String.Empty')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| str | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to check |

<a name='M-MarkSFrancis-Extensions-StringExtensions-Join``1-System-Collections-Generic-IEnumerable{``0},System-String-'></a>
### Join\`\`1(separator,values) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-Join``1-System-Collections-Generic-IEnumerable{``0},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Concatenates the members of a collection, using the specified separator between each member

##### Returns

A string that consists of the members of `values` delimited by the `separator` string. If `values` has no members, the method returns [Empty](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String.Empty 'System.String.Empty')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| separator | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The string to use as a separator. The separator is only included in the returned string if `values` has more than one element |
| values | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A collection that contains the objects to concatenate |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the members of `values` |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `values` is null. |

<a name='M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Char[]-'></a>
### Remove(s,charsToRemove) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Char[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a series of characters from a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to remove the characters from |
| charsToRemove | [System.Char[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char[] 'System.Char[]') | The characters to remove |

<a name='M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Collections-Generic-IEnumerable{System-Char}-'></a>
### Remove(s,charsToRemove) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Collections-Generic-IEnumerable{System-Char}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a series of characters from a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to remove the characters from |
| charsToRemove | [System.Collections.Generic.IEnumerable{System.Char}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Char}') | The characters to remove |

<a name='M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-String-'></a>
### Remove(s,textToRemove) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a string from another string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to remove from |
| textToRemove | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to remove |

<a name='M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-String[]-'></a>
### Remove(s,textToRemove) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a series of strings from a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to remove the strings from |
| textToRemove | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The strings to remove |

<a name='M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Collections-Generic-IEnumerable{System-String}-'></a>
### Remove(s,textToRemove) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-Remove-System-String,System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a series of strings from a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to remove the strings from |
| textToRemove | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The strings to remove |

<a name='M-MarkSFrancis-Extensions-StringExtensions-ToCamelCase-System-String,System-Boolean-'></a>
### ToCamelCase(str,firstCharIsUpper) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-ToCamelCase-System-String,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a string to camel case

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| str | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to convert |
| firstCharIsUpper | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the first character should be upper case. Setting this to true is the same as [ToPascalCase](#M-MarkSFrancis-Extensions-StringExtensions-ToPascalCase-System-String- 'MarkSFrancis.Extensions.StringExtensions.ToPascalCase(System.String)') |

<a name='M-MarkSFrancis-Extensions-StringExtensions-ToPascalCase-System-String-'></a>
### ToPascalCase(str) `method` [#](#M-MarkSFrancis-Extensions-StringExtensions-ToPascalCase-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a string to camel case

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| str | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The string to convert |

<a name='T-MarkSFrancis-Extensions-Time-TimeComponents'></a>
## TimeComponents [#](#T-MarkSFrancis-Extensions-Time-TimeComponents 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Time

##### Summary

A collection of [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') components

<a name='T-MarkSFrancis-Extensions-Time-TimeSpanExtensions'></a>
## TimeSpanExtensions [#](#T-MarkSFrancis-Extensions-Time-TimeSpanExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions.Time

##### Summary

Extensions for [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan')

<a name='M-MarkSFrancis-Extensions-Time-TimeSpanExtensions-FromEpochTimeSpan-System-TimeSpan-'></a>
### FromEpochTimeSpan(span) `method` [#](#M-MarkSFrancis-Extensions-Time-TimeSpanExtensions-FromEpochTimeSpan-System-TimeSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') from a [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') after [Epoch](#F-MarkSFrancis-Extensions-Time-DateTimeExtensions-Epoch 'MarkSFrancis.Extensions.Time.DateTimeExtensions.Epoch')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| span | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The time difference between now an [Epoch](#F-MarkSFrancis-Extensions-Time-DateTimeExtensions-Epoch 'MarkSFrancis.Extensions.Time.DateTimeExtensions.Epoch') |

<a name='M-MarkSFrancis-Extensions-Time-TimeSpanExtensions-ToString-System-TimeSpan,MarkSFrancis-Extensions-Time-TimeComponents,System-Boolean-'></a>
### ToString(ts,tsComponents,longFormat) `method` [#](#M-MarkSFrancis-Extensions-Time-TimeSpanExtensions-ToString-System-TimeSpan,MarkSFrancis-Extensions-Time-TimeComponents,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Represent a [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') as a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String'), formatting it with only certain parts [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan'), such as "3 days 04:13:22"

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ts | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The [TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') to represent |
| tsComponents | [MarkSFrancis.Extensions.Time.TimeComponents](#T-MarkSFrancis-Extensions-Time-TimeComponents 'MarkSFrancis.Extensions.Time.TimeComponents') | The [TimeComponents](#T-MarkSFrancis-Extensions-Time-TimeComponents 'MarkSFrancis.Extensions.Time.TimeComponents') to include in the outputted string |
| longFormat | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to display an extended format (such as "3 hours, 5 minutes" or "03:05" |

<a name='T-MarkSFrancis-Extensions-TypeExtensions'></a>
## TypeExtensions [#](#T-MarkSFrancis-Extensions-TypeExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Extensions

##### Summary

Extensions for [Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type')

<a name='M-MarkSFrancis-Extensions-TypeExtensions-CreateInstance-System-Type,System-Object[]-'></a>
### CreateInstance(type,args) `method` [#](#M-MarkSFrancis-Extensions-TypeExtensions-CreateInstance-System-Type,System-Object[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an instance of the specified type using the constructor that best matches the specified parameters.

##### Returns

A reference to the newly created object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type of object to create. |
| args | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | An array of arguments that match in number, order, and type the parameters of the constructor to invoke. If args is an empty array or null, the constructor that takes no parameters (the default constructor) is invoked. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `type` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | `type` is not a RuntimeType. -or- `type` is an open generic type (that is, the [ContainsGenericParameters](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type.ContainsGenericParameters 'System.Type.ContainsGenericParameters') property returns true). |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | `type` cannot be a [TypeBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.Emit.TypeBuilder 'System.Reflection.Emit.TypeBuilder'). -or- Creation of [TypedReference](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TypedReference 'System.TypedReference'), [ArgIterator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgIterator 'System.ArgIterator'), [Void](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Void 'System.Void'), and [RuntimeArgumentHandle](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.RuntimeArgumentHandle 'System.RuntimeArgumentHandle') types, or arrays of those types, is not supported. -or- The assembly that contains `type` is a dynamic assembly that was created with [Save](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.Emit.AssemblyBuilderAccess.Save 'System.Reflection.Emit.AssemblyBuilderAccess.Save'). -or- The constructor that best matches `args` has varargs arguments. |
| [System.Reflection.TargetInvocationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetInvocationException 'System.Reflection.TargetInvocationException') | The constructor being called throws an exception. |
| [System.MethodAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MethodAccessException 'System.MethodAccessException') | The caller does not have permission to call this constructor. |
| [System.MemberAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MemberAccessException 'System.MemberAccessException') | Cannot create an instance of an abstract class, or this member was invoked with a late-binding mechanism. |
| [System.Runtime.InteropServices.InvalidComObjectException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.InteropServices.InvalidComObjectException 'System.Runtime.InteropServices.InvalidComObjectException') | The COM type was not obtained through [](#o-System-Type-GetTypeFromProgID 'System.Type.GetTypeFromProgID') or [](#o-System-Type-GetTypeFromCLSID 'System.Type.GetTypeFromCLSID'). |
| [System.MissingMethodException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MissingMethodException 'System.MissingMethodException') | In the [.NET for Windows Store apps](http://go.microsoft.com/fwlink/?LinkID=247912) or the [Portable Class Library](~/docs/standard/cross-platform/cross-platform-development-with-the-portable-class-library.md), catch the base class exception, [MissingMemberException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MissingMemberException 'System.MissingMemberException'), instead. No matching public constructor was found. |
| [System.Runtime.InteropServices.COMException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.InteropServices.COMException 'System.Runtime.InteropServices.COMException') | `type` is a COM object but the class identifier used to obtain the type is invalid, or the identified class is not registered. |
| [System.TypeLoadException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TypeLoadException 'System.TypeLoadException') | `type` is not a valid type. |
