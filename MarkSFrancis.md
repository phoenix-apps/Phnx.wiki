<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ApplicationConfiguration](#T-MarkSFrancis-ApplicationConfiguration 'MarkSFrancis.ApplicationConfiguration')
  - [#ctor(appSettings,connectionStrings)](#M-MarkSFrancis-ApplicationConfiguration-#ctor-System-Collections-Specialized-NameValueCollection,System-Configuration-ConnectionStringSettingsCollection- 'MarkSFrancis.ApplicationConfiguration.#ctor(System.Collections.Specialized.NameValueCollection,System.Configuration.ConnectionStringSettingsCollection)')
  - [DefaultConnectionStringKey](#F-MarkSFrancis-ApplicationConfiguration-DefaultConnectionStringKey 'MarkSFrancis.ApplicationConfiguration.DefaultConnectionStringKey')
  - [DefaultConnectionString](#P-MarkSFrancis-ApplicationConfiguration-DefaultConnectionString 'MarkSFrancis.ApplicationConfiguration.DefaultConnectionString')
  - [FromConfig()](#M-MarkSFrancis-ApplicationConfiguration-FromConfig 'MarkSFrancis.ApplicationConfiguration.FromConfig')
  - [Get(key)](#M-MarkSFrancis-ApplicationConfiguration-Get-System-String- 'MarkSFrancis.ApplicationConfiguration.Get(System.String)')
  - [GetConnectionString(key)](#M-MarkSFrancis-ApplicationConfiguration-GetConnectionString-System-String- 'MarkSFrancis.ApplicationConfiguration.GetConnectionString(System.String)')
- [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')
- [RandomHelper](#T-MarkSFrancis-RandomHelper 'MarkSFrancis.RandomHelper')
  - [Random](#P-MarkSFrancis-RandomHelper-Random 'MarkSFrancis.RandomHelper.Random')

<a name='assembly'></a>
# MarkSFrancis [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-ApplicationConfiguration'></a>
## ApplicationConfiguration [#](#T-MarkSFrancis-ApplicationConfiguration 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis

##### Summary

Access this application's configuration. To load this from a web.config or app.config, use [FromConfig](#M-MarkSFrancis-ApplicationConfiguration-FromConfig 'MarkSFrancis.ApplicationConfiguration.FromConfig'). Use the constructor for a custom settings source. Inherit from this class to provide your own custom key reading properties (like [DefaultConnectionString](#P-MarkSFrancis-ApplicationConfiguration-DefaultConnectionString 'MarkSFrancis.ApplicationConfiguration.DefaultConnectionString'))

<a name='M-MarkSFrancis-ApplicationConfiguration-#ctor-System-Collections-Specialized-NameValueCollection,System-Configuration-ConnectionStringSettingsCollection-'></a>
### #ctor(appSettings,connectionStrings) `constructor` [#](#M-MarkSFrancis-ApplicationConfiguration-#ctor-System-Collections-Specialized-NameValueCollection,System-Configuration-ConnectionStringSettingsCollection- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new application configuration from a given [NameValueCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NameValueCollection 'System.Collections.Specialized.NameValueCollection')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| appSettings | [System.Collections.Specialized.NameValueCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NameValueCollection 'System.Collections.Specialized.NameValueCollection') | The [NameValueCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NameValueCollection 'System.Collections.Specialized.NameValueCollection') to use as the settings source |
| connectionStrings | [System.Configuration.ConnectionStringSettingsCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Configuration.ConnectionStringSettingsCollection 'System.Configuration.ConnectionStringSettingsCollection') | The [ConnectionStringSettingsCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Configuration.ConnectionStringSettingsCollection 'System.Configuration.ConnectionStringSettingsCollection') to use as the connection strings source |

<a name='F-MarkSFrancis-ApplicationConfiguration-DefaultConnectionStringKey'></a>
### DefaultConnectionStringKey `constants` [#](#F-MarkSFrancis-ApplicationConfiguration-DefaultConnectionStringKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The key for the [DefaultConnectionString](#P-MarkSFrancis-ApplicationConfiguration-DefaultConnectionString 'MarkSFrancis.ApplicationConfiguration.DefaultConnectionString')

<a name='P-MarkSFrancis-ApplicationConfiguration-DefaultConnectionString'></a>
### DefaultConnectionString `property` [#](#P-MarkSFrancis-ApplicationConfiguration-DefaultConnectionString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the [DefaultConnectionString](#P-MarkSFrancis-ApplicationConfiguration-DefaultConnectionString 'MarkSFrancis.ApplicationConfiguration.DefaultConnectionString') from the connection strings

<a name='M-MarkSFrancis-ApplicationConfiguration-FromConfig'></a>
### FromConfig() `method` [#](#M-MarkSFrancis-ApplicationConfiguration-FromConfig 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new ApplicationConfiguration reader from the app.config or web.config

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-ApplicationConfiguration-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-ApplicationConfiguration-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a given key from the application settings

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the setting to retrieve |

<a name='M-MarkSFrancis-ApplicationConfiguration-GetConnectionString-System-String-'></a>
### GetConnectionString(key) `method` [#](#M-MarkSFrancis-ApplicationConfiguration-GetConnectionString-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a given key from the connection strings

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the connection string to retrieve |

<a name='T-MarkSFrancis-ErrorFactory'></a>
## ErrorFactory [#](#T-MarkSFrancis-ErrorFactory 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis

##### Summary

An exception factory which contains a series of common errors and messages

<a name='T-MarkSFrancis-RandomHelper'></a>
## RandomHelper [#](#T-MarkSFrancis-RandomHelper 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis

##### Summary

Contains helpers for generating random things (such as data)

<a name='P-MarkSFrancis-RandomHelper-Random'></a>
### Random `property` [#](#P-MarkSFrancis-RandomHelper-Random 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The static [Random](#P-MarkSFrancis-RandomHelper-Random 'MarkSFrancis.RandomHelper.Random') object. As this is created when the app opens, [Random](#P-MarkSFrancis-RandomHelper-Random 'MarkSFrancis.RandomHelper.Random') is better to use than recreating a new [Random](#P-MarkSFrancis-RandomHelper-Random 'MarkSFrancis.RandomHelper.Random') object each time you generate a value
