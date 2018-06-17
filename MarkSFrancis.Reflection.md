<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ErrorFactoryExtensions](#T-MarkSFrancis-Reflection-ErrorFactoryExtensions 'MarkSFrancis.Reflection.ErrorFactoryExtensions')
  - [ExpressionIsNotPropertyOrFieldAccess(factory,paramName)](#M-MarkSFrancis-Reflection-ErrorFactoryExtensions-ExpressionIsNotPropertyOrFieldAccess-MarkSFrancis-ErrorFactory,System-String- 'MarkSFrancis.Reflection.ErrorFactoryExtensions.ExpressionIsNotPropertyOrFieldAccess(MarkSFrancis.ErrorFactory,System.String)')
  - [MemberIsNotPropertyOrField(factory,paramName)](#M-MarkSFrancis-Reflection-ErrorFactoryExtensions-MemberIsNotPropertyOrField-MarkSFrancis-ErrorFactory,System-String- 'MarkSFrancis.Reflection.ErrorFactoryExtensions.MemberIsNotPropertyOrField(MarkSFrancis.ErrorFactory,System.String)')
- [MemberInfoExtensions](#T-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions 'MarkSFrancis.Reflection.Extensions.MemberInfoExtensions')
  - [GetAttribute\`\`1(member)](#M-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions-GetAttribute``1-System-Reflection-MemberInfo- 'MarkSFrancis.Reflection.Extensions.MemberInfoExtensions.GetAttribute``1(System.Reflection.MemberInfo)')
  - [GetDisplayName(member)](#M-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions-GetDisplayName-System-Reflection-MemberInfo- 'MarkSFrancis.Reflection.Extensions.MemberInfoExtensions.GetDisplayName(System.Reflection.MemberInfo)')
- [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo')
  - [#ctor()](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor 'MarkSFrancis.Reflection.PropertyFieldInfo.#ctor')
  - [#ctor(member)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-MemberInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo.#ctor(System.Reflection.MemberInfo)')
  - [#ctor(field)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-FieldInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo.#ctor(System.Reflection.FieldInfo)')
  - [#ctor(property)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-PropertyInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo.#ctor(System.Reflection.PropertyInfo)')
  - [CanGet](#P-MarkSFrancis-Reflection-PropertyFieldInfo-CanGet 'MarkSFrancis.Reflection.PropertyFieldInfo.CanGet')
  - [CanSet](#P-MarkSFrancis-Reflection-PropertyFieldInfo-CanSet 'MarkSFrancis.Reflection.PropertyFieldInfo.CanSet')
  - [Field](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Field 'MarkSFrancis.Reflection.PropertyFieldInfo.Field')
  - [IsProperty](#P-MarkSFrancis-Reflection-PropertyFieldInfo-IsProperty 'MarkSFrancis.Reflection.PropertyFieldInfo.IsProperty')
  - [Member](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Member 'MarkSFrancis.Reflection.PropertyFieldInfo.Member')
  - [Name](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Name 'MarkSFrancis.Reflection.PropertyFieldInfo.Name')
  - [Property](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Property 'MarkSFrancis.Reflection.PropertyFieldInfo.Property')
  - [Type](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Type 'MarkSFrancis.Reflection.PropertyFieldInfo.Type')
  - [GetValue(baseObject)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-GetValue-System-Object- 'MarkSFrancis.Reflection.PropertyFieldInfo.GetValue(System.Object)')
  - [LoadExpression\`\`2(expression)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-LoadExpression``2-System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'MarkSFrancis.Reflection.PropertyFieldInfo.LoadExpression``2(System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [LoadMember(member)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-LoadMember-System-Reflection-MemberInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo.LoadMember(System.Reflection.MemberInfo)')
  - [op_Explicit(propFieldInfo)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-PropertyInfo 'MarkSFrancis.Reflection.PropertyFieldInfo.op_Explicit(MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.PropertyInfo')
  - [op_Explicit(propFieldInfo)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-FieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo.op_Explicit(MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.FieldInfo')
  - [op_Explicit(propFieldInfo)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-MemberInfo 'MarkSFrancis.Reflection.PropertyFieldInfo.op_Explicit(MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.MemberInfo')
  - [SetValue(baseObject,valueToAssign)](#M-MarkSFrancis-Reflection-PropertyFieldInfo-SetValue-System-Object,System-Object- 'MarkSFrancis.Reflection.PropertyFieldInfo.SetValue(System.Object,System.Object)')
- [PropertyFieldInfo\`2](#T-MarkSFrancis-Reflection-PropertyFieldInfo`2 'MarkSFrancis.Reflection.PropertyFieldInfo`2')
  - [#ctor(expression)](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Linq-Expressions-Expression{System-Func{`0,`1}}- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.#ctor(System.Linq.Expressions.Expression{System.Func{`0,`1}})')
  - [#ctor(member)](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-MemberInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.#ctor(System.Reflection.MemberInfo)')
  - [#ctor(property)](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-PropertyInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.#ctor(System.Reflection.PropertyInfo)')
  - [#ctor(field)](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-FieldInfo- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.#ctor(System.Reflection.FieldInfo)')
  - [GetValue(baseObject)](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-GetValue-`0- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.GetValue(`0)')
  - [SetValue(baseObject,valueToAssign)](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-SetValue-`0,`1- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.SetValue(`0,`1)')
- [TypeExtensions](#T-MarkSFrancis-Reflection-Extensions-TypeExtensions 'MarkSFrancis.Reflection.Extensions.TypeExtensions')
  - [GetPropertyFieldInfos(tType,getProperties,getFields)](#M-MarkSFrancis-Reflection-Extensions-TypeExtensions-GetPropertyFieldInfos-System-Type,System-Boolean,System-Boolean- 'MarkSFrancis.Reflection.Extensions.TypeExtensions.GetPropertyFieldInfos(System.Type,System.Boolean,System.Boolean)')
  - [GetPropertyFieldInfos\`\`1(tType,getProperties,getFields)](#M-MarkSFrancis-Reflection-Extensions-TypeExtensions-GetPropertyFieldInfos``1-System-Type,System-Boolean,System-Boolean- 'MarkSFrancis.Reflection.Extensions.TypeExtensions.GetPropertyFieldInfos``1(System.Type,System.Boolean,System.Boolean)')

<a name='assembly'></a>
# MarkSFrancis.Reflection [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Reflection-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-Reflection-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Reflection

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='M-MarkSFrancis-Reflection-ErrorFactoryExtensions-ExpressionIsNotPropertyOrFieldAccess-MarkSFrancis-ErrorFactory,System-String-'></a>
### ExpressionIsNotPropertyOrFieldAccess(factory,paramName) `method` [#](#M-MarkSFrancis-Reflection-ErrorFactoryExtensions-ExpressionIsNotPropertyOrFieldAccess-MarkSFrancis-ErrorFactory,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

An error to describe that the [Expression](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression') does not point to a field or property

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The error factory that this method extends |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the [Expression](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression') parameter |

<a name='M-MarkSFrancis-Reflection-ErrorFactoryExtensions-MemberIsNotPropertyOrField-MarkSFrancis-ErrorFactory,System-String-'></a>
### MemberIsNotPropertyOrField(factory,paramName) `method` [#](#M-MarkSFrancis-Reflection-ErrorFactoryExtensions-MemberIsNotPropertyOrField-MarkSFrancis-ErrorFactory,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

An error to describe that the [MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') does not point to a field or property

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The error factory that this method extends |
| paramName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the [MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') parameter |

<a name='T-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions'></a>
## MemberInfoExtensions [#](#T-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Reflection.Extensions

##### Summary

Extensions for [MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo')

<a name='M-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions-GetAttribute``1-System-Reflection-MemberInfo-'></a>
### GetAttribute\`\`1(member) `method` [#](#M-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions-GetAttribute``1-System-Reflection-MemberInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Retrieves a custom attribute of a specified type that is applied to a specified member.

##### Returns

A custom attribute that matches the type, or null if no such attribute is found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| member | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member to inspect. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of attribute to search for. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `member` is null. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | `member` is not a constructor, method, property, event, type, or field. |
| [System.Reflection.AmbiguousMatchException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.AmbiguousMatchException 'System.Reflection.AmbiguousMatchException') | More than one of the requested attributes was found. |
| [System.TypeLoadException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TypeLoadException 'System.TypeLoadException') | A custom attribute type cannot be loaded. |

<a name='M-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions-GetDisplayName-System-Reflection-MemberInfo-'></a>
### GetDisplayName(member) `method` [#](#M-MarkSFrancis-Reflection-Extensions-MemberInfoExtensions-GetDisplayName-System-Reflection-MemberInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the display name for this member by looking for its [DisplayNameAttribute](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.DisplayNameAttribute 'System.ComponentModel.DisplayNameAttribute') and [DisplayAttribute](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.DataAnnotations.DisplayAttribute 'System.ComponentModel.DataAnnotations.DisplayAttribute')

##### Returns

The display name for this member

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| member | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member to get the display name of |

<a name='T-MarkSFrancis-Reflection-PropertyFieldInfo'></a>
## PropertyFieldInfo [#](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Reflection

##### Summary

Reflection options to group [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') and [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') under a common wrapper, as [GetValue](#M-MarkSFrancis-Reflection-PropertyFieldInfo-GetValue-System-Object- 'MarkSFrancis.Reflection.PropertyFieldInfo.GetValue(System.Object)'), [SetValue](#M-MarkSFrancis-Reflection-PropertyFieldInfo-SetValue-System-Object,System-Object- 'MarkSFrancis.Reflection.PropertyFieldInfo.SetValue(System.Object,System.Object)') and other options are shared

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new, unassigned [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo')

##### Parameters

This constructor has no parameters.

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-MemberInfo-'></a>
### #ctor(member) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-MemberInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a [MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| member | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The meber (must be either a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') or a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo')) |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The member is not a property or field |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-FieldInfo-'></a>
### #ctor(field) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-FieldInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | [System.Reflection.FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') | The field |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-PropertyInfo-'></a>
### #ctor(property) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-#ctor-System-Reflection-PropertyInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| property | [System.Reflection.PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') | The property |

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-CanGet'></a>
### CanGet `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-CanGet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether you can get the member's value

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-CanSet'></a>
### CanSet `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-CanSet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether you can set the member's value

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-Field'></a>
### Field `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Field 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') that this represents. If this represents a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo'), this is `null`

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-IsProperty'></a>
### IsProperty `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-IsProperty 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether this is a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo')

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-Member'></a>
### Member `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Member 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the [Member](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Member 'MarkSFrancis.Reflection.PropertyFieldInfo.Member') for this

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-Name'></a>
### Name `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Name 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the name of this member

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-Property'></a>
### Property `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Property 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') that this represents. If this represents a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo'), this is `null`

<a name='P-MarkSFrancis-Reflection-PropertyFieldInfo-Type'></a>
### Type `property` [#](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Type 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the type of this member

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-GetValue-System-Object-'></a>
### GetValue(baseObject) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-GetValue-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get this member's value from an object

##### Returns

The value of the member

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseObject | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The base object to get the member of |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The property's `get` accessor is not found |
| [System.Reflection.TargetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetException 'System.Reflection.TargetException') | In the .NET for Windows Store apps or the Portable Class Library, catch [Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') instead. The member is an instance member but `baseObject` is `null` |
| [System.MethodAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MethodAccessException 'System.MethodAccessException') | There was an illegal attempt to access a private or protected method inside a class |
| [System.Reflection.TargetInvocationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetInvocationException 'System.Reflection.TargetInvocationException') | An error occurred while retrieving the property value. The [InnerException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception.InnerException 'System.Exception.InnerException') property indicates the reason for the error |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-LoadExpression``2-System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### LoadExpression\`\`2(expression) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-LoadExpression``2-System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Loads an [Expression\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression`1 'System.Linq.Expressions.Expression`1') as a member access onto this

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| expression | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | The expression that points to a property/ field |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TObject | The object which member belongs to |
| TMember | The type of the member to load onto this |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The expression is not a property or field access |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-LoadMember-System-Reflection-MemberInfo-'></a>
### LoadMember(member) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-LoadMember-System-Reflection-MemberInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Loads a [MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') onto either [Property](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Property 'MarkSFrancis.Reflection.PropertyFieldInfo.Property') or [Field](#P-MarkSFrancis-Reflection-PropertyFieldInfo-Field 'MarkSFrancis.Reflection.PropertyFieldInfo.Field') depending on whichever it represents

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| member | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member to load |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The member is not a property or field |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-PropertyInfo'></a>
### op_Explicit(propFieldInfo) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-PropertyInfo 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') to a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| propFieldInfo | [MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.PropertyInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-PropertyInfo 'MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.PropertyInfo') | The [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') to convert |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidCastException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidCastException 'System.InvalidCastException') | The member was not a property |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-FieldInfo'></a>
### op_Explicit(propFieldInfo) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-FieldInfo 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') to a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| propFieldInfo | [MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.FieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-FieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.FieldInfo') | The [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') to convert |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidCastException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidCastException 'System.InvalidCastException') | The member was not a field |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-MemberInfo'></a>
### op_Explicit(propFieldInfo) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-op_Explicit-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-MemberInfo 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') to a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| propFieldInfo | [MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.MemberInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo-~System-Reflection-MemberInfo 'MarkSFrancis.Reflection.PropertyFieldInfo)~System.Reflection.MemberInfo') | The [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') to convert |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo-SetValue-System-Object,System-Object-'></a>
### SetValue(baseObject,valueToAssign) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo-SetValue-System-Object,System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set this member's value on an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseObject | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The base object to set the member of |
| valueToAssign | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The value to assign to the member |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The property's `set` accessor is not found |
| [System.Reflection.TargetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetException 'System.Reflection.TargetException') | The member is an instance member but `baseObject` is `null` |
| [System.MethodAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MethodAccessException 'System.MethodAccessException') | There was an illegal attempt to access a private or protected method inside a class |
| [System.Reflection.TargetInvocationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetInvocationException 'System.Reflection.TargetInvocationException') | An error occurred while setting the property value. The [InnerException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception.InnerException 'System.Exception.InnerException') property indicates the reason for the error |

<a name='T-MarkSFrancis-Reflection-PropertyFieldInfo`2'></a>
## PropertyFieldInfo\`2 [#](#T-MarkSFrancis-Reflection-PropertyFieldInfo`2 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Reflection

##### Summary

Reflection options to group [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') and [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') under a common wrapper, as [GetValue](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-GetValue-`0- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.GetValue(`0)'), [SetValue](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-SetValue-`0,`1- 'MarkSFrancis.Reflection.PropertyFieldInfo`2.SetValue(`0,`1)') and other options are shared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type that this [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') or [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') belongs to |
| U | The type of this [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') or [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Linq-Expressions-Expression{System-Func{`0,`1}}-'></a>
### #ctor(expression) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Linq-Expressions-Expression{System-Func{`0,`1}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a function expression

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| expression | [System.Linq.Expressions.Expression{System.Func{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{`0,`1}}') | The expression that points to a property/ field |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The expression is not a property or field access |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-MemberInfo-'></a>
### #ctor(member) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-MemberInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a [MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| member | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The meber (must be either a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') or a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo')) |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The member is not a property or field |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-PropertyInfo-'></a>
### #ctor(property) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-PropertyInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| property | [System.Reflection.PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') | The property |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-FieldInfo-'></a>
### #ctor(field) `constructor` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-#ctor-System-Reflection-FieldInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [PropertyFieldInfo](#T-MarkSFrancis-Reflection-PropertyFieldInfo 'MarkSFrancis.Reflection.PropertyFieldInfo') from a [FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | [System.Reflection.FieldInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.FieldInfo 'System.Reflection.FieldInfo') | The field |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo`2-GetValue-`0-'></a>
### GetValue(baseObject) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-GetValue-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get this member's value from an object

##### Returns

The value of the member

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseObject | [\`0](#T-`0 '`0') | The base object to get the member of |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The property's `get` accessor is not found |
| [System.Reflection.TargetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetException 'System.Reflection.TargetException') | In the .NET for Windows Store apps or the Portable Class Library, catch [Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') instead. The member is an instance member but `baseObject` is `null` |
| [System.MethodAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MethodAccessException 'System.MethodAccessException') | There was an illegal attempt to access a private or protected method inside a class |
| [System.Reflection.TargetInvocationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetInvocationException 'System.Reflection.TargetInvocationException') | An error occurred while retrieving the property value. The [InnerException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception.InnerException 'System.Exception.InnerException') property indicates the reason for the error |

<a name='M-MarkSFrancis-Reflection-PropertyFieldInfo`2-SetValue-`0,`1-'></a>
### SetValue(baseObject,valueToAssign) `method` [#](#M-MarkSFrancis-Reflection-PropertyFieldInfo`2-SetValue-`0,`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set this member's value on an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseObject | [\`0](#T-`0 '`0') | The base object to set the member of |
| valueToAssign | [\`1](#T-`1 '`1') | The value to assign to the member |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | The property's `set` accessor is not found |
| [System.Reflection.TargetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetException 'System.Reflection.TargetException') | The member is an instance member but `baseObject` is `null` |
| [System.MethodAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.MethodAccessException 'System.MethodAccessException') | There was an illegal attempt to access a private or protected method inside a class |
| [System.Reflection.TargetInvocationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.TargetInvocationException 'System.Reflection.TargetInvocationException') | An error occurred while setting the property value. The [InnerException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception.InnerException 'System.Exception.InnerException') property indicates the reason for the error |

<a name='T-MarkSFrancis-Reflection-Extensions-TypeExtensions'></a>
## TypeExtensions [#](#T-MarkSFrancis-Reflection-Extensions-TypeExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Reflection.Extensions

##### Summary

Extensions for [Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type')

<a name='M-MarkSFrancis-Reflection-Extensions-TypeExtensions-GetPropertyFieldInfos-System-Type,System-Boolean,System-Boolean-'></a>
### GetPropertyFieldInfos(tType,getProperties,getFields) `method` [#](#M-MarkSFrancis-Reflection-Extensions-TypeExtensions-GetPropertyFieldInfos-System-Type,System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get all public properties and fields for `tType`

##### Returns

All properties and fields for `tType`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to get all properties and fields of |
| getProperties | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to get all the properties of the given type |
| getFields | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to get all the fields of the given type |

<a name='M-MarkSFrancis-Reflection-Extensions-TypeExtensions-GetPropertyFieldInfos``1-System-Type,System-Boolean,System-Boolean-'></a>
### GetPropertyFieldInfos\`\`1(tType,getProperties,getFields) `method` [#](#M-MarkSFrancis-Reflection-Extensions-TypeExtensions-GetPropertyFieldInfos``1-System-Type,System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get all public properties and fields for `T`

##### Returns

All properties and fields for `T`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type to get all properties and fields of |
| getProperties | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to get all the properties of the given type |
| getFields | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to get all the fields of the given type |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type to get all properties and fields of |
