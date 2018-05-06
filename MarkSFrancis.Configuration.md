<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [Config](#T-MarkSFrancis-Configuration-Config 'MarkSFrancis.Configuration.Config')
  - [#ctor(appSettings,connectionStrings)](#M-MarkSFrancis-Configuration-Config-#ctor-System-Collections-Specialized-NameValueCollection,System-Configuration-ConnectionStringSettingsCollection- 'MarkSFrancis.Configuration.Config.#ctor(System.Collections.Specialized.NameValueCollection,System.Configuration.ConnectionStringSettingsCollection)')
  - [DefaultConnectionStringKey](#F-MarkSFrancis-Configuration-Config-DefaultConnectionStringKey 'MarkSFrancis.Configuration.Config.DefaultConnectionStringKey')
  - [AppSettings](#P-MarkSFrancis-Configuration-Config-AppSettings 'MarkSFrancis.Configuration.Config.AppSettings')
  - [ConnectionStrings](#P-MarkSFrancis-Configuration-Config-ConnectionStrings 'MarkSFrancis.Configuration.Config.ConnectionStrings')
  - [DefaultConnectionString](#P-MarkSFrancis-Configuration-Config-DefaultConnectionString 'MarkSFrancis.Configuration.Config.DefaultConnectionString')
  - [AppSettingsContainsKey(key)](#M-MarkSFrancis-Configuration-Config-AppSettingsContainsKey-System-String- 'MarkSFrancis.Configuration.Config.AppSettingsContainsKey(System.String)')
  - [Default()](#M-MarkSFrancis-Configuration-Config-Default 'MarkSFrancis.Configuration.Config.Default')
  - [GetAppSetting(key)](#M-MarkSFrancis-Configuration-Config-GetAppSetting-System-String- 'MarkSFrancis.Configuration.Config.GetAppSetting(System.String)')
  - [GetAppSetting\`\`1(key)](#M-MarkSFrancis-Configuration-Config-GetAppSetting``1-System-String- 'MarkSFrancis.Configuration.Config.GetAppSetting``1(System.String)')
  - [GetAppSetting\`\`1(key,converter)](#M-MarkSFrancis-Configuration-Config-GetAppSetting``1-System-String,System-Func{System-String,``0}- 'MarkSFrancis.Configuration.Config.GetAppSetting``1(System.String,System.Func{System.String,``0})')
  - [GetConnectionString(key)](#M-MarkSFrancis-Configuration-Config-GetConnectionString-System-String- 'MarkSFrancis.Configuration.Config.GetConnectionString(System.String)')
  - [TryGetAppSetting(key,value)](#M-MarkSFrancis-Configuration-Config-TryGetAppSetting-System-String,System-String@- 'MarkSFrancis.Configuration.Config.TryGetAppSetting(System.String,System.String@)')

<a name='assembly'></a>
# MarkSFrancis.Configuration [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Configuration-Config'></a>
## Config [#](#T-MarkSFrancis-Configuration-Config 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Configuration

##### Summary

Access this application's configuration

<a name='M-MarkSFrancis-Configuration-Config-#ctor-System-Collections-Specialized-NameValueCollection,System-Configuration-ConnectionStringSettingsCollection-'></a>
### #ctor(appSettings,connectionStrings) `constructor` [#](#M-MarkSFrancis-Configuration-Config-#ctor-System-Collections-Specialized-NameValueCollection,System-Configuration-ConnectionStringSettingsCollection- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new application configuration from a pair of collection readers (one for app settings, the other for connection strings)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| appSettings | [System.Collections.Specialized.NameValueCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NameValueCollection 'System.Collections.Specialized.NameValueCollection') | The [NameValueCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NameValueCollection 'System.Collections.Specialized.NameValueCollection') to use as the settings source |
| connectionStrings | [System.Configuration.ConnectionStringSettingsCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Configuration.ConnectionStringSettingsCollection 'System.Configuration.ConnectionStringSettingsCollection') | The [ConnectionStringSettingsCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Configuration.ConnectionStringSettingsCollection 'System.Configuration.ConnectionStringSettingsCollection') to use as the connection strings source |

<a name='F-MarkSFrancis-Configuration-Config-DefaultConnectionStringKey'></a>
### DefaultConnectionStringKey `constants` [#](#F-MarkSFrancis-Configuration-Config-DefaultConnectionStringKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The key for the [DefaultConnectionString](#P-MarkSFrancis-Configuration-Config-DefaultConnectionString 'MarkSFrancis.Configuration.Config.DefaultConnectionString')

<a name='P-MarkSFrancis-Configuration-Config-AppSettings'></a>
### AppSettings `property` [#](#P-MarkSFrancis-Configuration-Config-AppSettings 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The Application Settings collection

<a name='P-MarkSFrancis-Configuration-Config-ConnectionStrings'></a>
### ConnectionStrings `property` [#](#P-MarkSFrancis-Configuration-Config-ConnectionStrings 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The Connection Strings collection

<a name='P-MarkSFrancis-Configuration-Config-DefaultConnectionString'></a>
### DefaultConnectionString `property` [#](#P-MarkSFrancis-Configuration-Config-DefaultConnectionString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the default from the connection strings

<a name='M-MarkSFrancis-Configuration-Config-AppSettingsContainsKey-System-String-'></a>
### AppSettingsContainsKey(key) `method` [#](#M-MarkSFrancis-Configuration-Config-AppSettingsContainsKey-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether the Application Settings contains the given key

##### Returns

Whether the Application Settings contains the given key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to search for |

<a name='M-MarkSFrancis-Configuration-Config-Default'></a>
### Default() `method` [#](#M-MarkSFrancis-Configuration-Config-Default 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new application configuration reader from the app.config or web.config

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Configuration-Config-GetAppSetting-System-String-'></a>
### GetAppSetting(key) `method` [#](#M-MarkSFrancis-Configuration-Config-GetAppSetting-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a key's value from the application settings

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the connection string to retrieve |

<a name='M-MarkSFrancis-Configuration-Config-GetAppSetting``1-System-String-'></a>
### GetAppSetting\`\`1(key) `method` [#](#M-MarkSFrancis-Configuration-Config-GetAppSetting``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a key's value from the application settings, converting it from a string to the given type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the connection string to retrieve |

<a name='M-MarkSFrancis-Configuration-Config-GetAppSetting``1-System-String,System-Func{System-String,``0}-'></a>
### GetAppSetting\`\`1(key,converter) `method` [#](#M-MarkSFrancis-Configuration-Config-GetAppSetting``1-System-String,System-Func{System-String,``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a key's value from the application settings, converting it from a string to the given type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the connection string to retrieve |
| converter | [System.Func{System.String,\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.String,``0}') | The converter to use to convert from the loaded value to `T` |

<a name='M-MarkSFrancis-Configuration-Config-GetConnectionString-System-String-'></a>
### GetConnectionString(key) `method` [#](#M-MarkSFrancis-Configuration-Config-GetConnectionString-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a key's value from the connection strings

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the connection string to retrieve |

<a name='M-MarkSFrancis-Configuration-Config-TryGetAppSetting-System-String,System-String@-'></a>
### TryGetAppSetting(key,value) `method` [#](#M-MarkSFrancis-Configuration-Config-TryGetAppSetting-System-String,System-String@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the value that is associated with the specified key from the application settings

##### Returns

`true` if this contains an element that has the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to locate |
| value | [System.String@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String@ 'System.String@') | When this method returns `true`, the value associated with the specified key; otherwise `null` |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `key` is `null` |
