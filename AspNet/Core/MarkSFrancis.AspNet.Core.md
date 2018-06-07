<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [BaseContextMetaService](#T-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService 'MarkSFrancis.AspNet.Core.Context.BaseContextMetaService')
  - [#ctor(httpContextAccessor)](#M-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'MarkSFrancis.AspNet.Core.Context.BaseContextMetaService.#ctor(Microsoft.AspNetCore.Http.IHttpContextAccessor)')
  - [Context](#P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Context 'MarkSFrancis.AspNet.Core.Context.BaseContextMetaService.Context')
  - [Request](#P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Request 'MarkSFrancis.AspNet.Core.Context.BaseContextMetaService.Request')
  - [Response](#P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Response 'MarkSFrancis.AspNet.Core.Context.BaseContextMetaService.Response')
- [CacheEntryOptionsHelper](#T-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper 'MarkSFrancis.AspNet.Core.Cache.CacheEntryOptionsHelper')
  - [MidnightTonight](#P-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-MidnightTonight 'MarkSFrancis.AspNet.Core.Cache.CacheEntryOptionsHelper.MidnightTonight')
  - [Time(offset)](#M-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-Time-System-DateTimeOffset- 'MarkSFrancis.AspNet.Core.Cache.CacheEntryOptionsHelper.Time(System.DateTimeOffset)')
  - [TimeAfterNow(time)](#M-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-TimeAfterNow-System-TimeSpan- 'MarkSFrancis.AspNet.Core.Cache.CacheEntryOptionsHelper.TimeAfterNow(System.TimeSpan)')
- [CookiesService](#T-MarkSFrancis-AspNet-Core-Context-CookiesService 'MarkSFrancis.AspNet.Core.Context.CookiesService')
  - [#ctor(httpContextAccessor)](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'MarkSFrancis.AspNet.Core.Context.CookiesService.#ctor(Microsoft.AspNetCore.Http.IHttpContextAccessor)')
  - [RequestCookies](#P-MarkSFrancis-AspNet-Core-Context-CookiesService-RequestCookies 'MarkSFrancis.AspNet.Core.Context.CookiesService.RequestCookies')
  - [ResponseCookies](#P-MarkSFrancis-AspNet-Core-Context-CookiesService-ResponseCookies 'MarkSFrancis.AspNet.Core.Context.CookiesService.ResponseCookies')
  - [Append(key,value)](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-Append-System-String,System-String- 'MarkSFrancis.AspNet.Core.Context.CookiesService.Append(System.String,System.String)')
  - [Append(key,value,options)](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-Append-System-String,System-String,Microsoft-AspNetCore-Http-CookieOptions- 'MarkSFrancis.AspNet.Core.Context.CookiesService.Append(System.String,System.String,Microsoft.AspNetCore.Http.CookieOptions)')
  - [Get(key)](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-Get-System-String- 'MarkSFrancis.AspNet.Core.Context.CookiesService.Get(System.String)')
- [ErrorFactoryExtensions](#T-MarkSFrancis-AspNet-Core-ErrorFactoryExtensions 'MarkSFrancis.AspNet.Core.ErrorFactoryExtensions')
  - [HttpContextRequired(factory)](#M-MarkSFrancis-AspNet-Core-ErrorFactoryExtensions-HttpContextRequired-MarkSFrancis-ErrorFactory- 'MarkSFrancis.AspNet.Core.ErrorFactoryExtensions.HttpContextRequired(MarkSFrancis.ErrorFactory)')
- [HeadersService](#T-MarkSFrancis-AspNet-Core-Context-HeadersService 'MarkSFrancis.AspNet.Core.Context.HeadersService')
  - [#ctor(httpContextAccessor)](#M-MarkSFrancis-AspNet-Core-Context-HeadersService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'MarkSFrancis.AspNet.Core.Context.HeadersService.#ctor(Microsoft.AspNetCore.Http.IHttpContextAccessor)')
  - [RequestHeaders](#P-MarkSFrancis-AspNet-Core-Context-HeadersService-RequestHeaders 'MarkSFrancis.AspNet.Core.Context.HeadersService.RequestHeaders')
  - [ResponseHeaders](#P-MarkSFrancis-AspNet-Core-Context-HeadersService-ResponseHeaders 'MarkSFrancis.AspNet.Core.Context.HeadersService.ResponseHeaders')
  - [Get(key)](#M-MarkSFrancis-AspNet-Core-Context-HeadersService-Get-System-String- 'MarkSFrancis.AspNet.Core.Context.HeadersService.Get(System.String)')
  - [Set(key,value)](#M-MarkSFrancis-AspNet-Core-Context-HeadersService-Set-System-String,System-String- 'MarkSFrancis.AspNet.Core.Context.HeadersService.Set(System.String,System.String)')
- [ICacheEntry\`1](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry`1')
  - [Key](#P-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-Key 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry`1.Key')
  - [Options](#P-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-Options 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry`1.Options')
  - [LoadFromExternalSource()](#M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-LoadFromExternalSource 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry`1.LoadFromExternalSource')
- [ICookiesService](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService 'MarkSFrancis.AspNet.Core.Context.Interfaces.ICookiesService')
  - [Append(key,value)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Append-System-String,System-String- 'MarkSFrancis.AspNet.Core.Context.Interfaces.ICookiesService.Append(System.String,System.String)')
  - [Append(key,value,options)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Append-System-String,System-String,Microsoft-AspNetCore-Http-CookieOptions- 'MarkSFrancis.AspNet.Core.Context.Interfaces.ICookiesService.Append(System.String,System.String,Microsoft.AspNetCore.Http.CookieOptions)')
  - [Get(key)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Get-System-String- 'MarkSFrancis.AspNet.Core.Context.Interfaces.ICookiesService.Get(System.String)')
- [IHeadersService](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService 'MarkSFrancis.AspNet.Core.Context.Interfaces.IHeadersService')
  - [Get(key)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService-Get-System-String- 'MarkSFrancis.AspNet.Core.Context.Interfaces.IHeadersService.Get(System.String)')
  - [Set(key,value)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService-Set-System-String,System-String- 'MarkSFrancis.AspNet.Core.Context.Interfaces.IHeadersService.Set(System.String,System.String)')
- [ILazyMemoryCache](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ILazyMemoryCache')
  - [Get\`\`1(entry)](#M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache-Get``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ILazyMemoryCache.Get``1(MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0})')
  - [Load\`\`1(entry)](#M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache-Load``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ILazyMemoryCache.Load``1(MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0})')
- [ISessionService](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService 'MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService')
  - [Get\`\`1(key)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-Get``1-System-String- 'MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService.Get``1(System.String)')
  - [Set\`\`1(key,value)](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-Set``1-System-String,``0- 'MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService.Set``1(System.String,``0)')
- [LazyMemoryCache](#T-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache')
  - [#ctor(cache)](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-#ctor-Microsoft-Extensions-Caching-Memory-IMemoryCache- 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache.#ctor(Microsoft.Extensions.Caching.Memory.IMemoryCache)')
  - [Cache](#P-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Cache 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache.Cache')
  - [Get\`\`1(entry)](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Get``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache.Get``1(MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0})')
  - [Load\`\`1(entry)](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Load``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache.Load``1(MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0})')
  - [Set\`\`1(entry,value)](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Set``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0},``0- 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache.Set``1(MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0},``0)')
- [SessionService](#T-MarkSFrancis-AspNet-Core-Context-SessionService 'MarkSFrancis.AspNet.Core.Context.SessionService')
  - [#ctor(httpContextAccessor)](#M-MarkSFrancis-AspNet-Core-Context-SessionService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'MarkSFrancis.AspNet.Core.Context.SessionService.#ctor(Microsoft.AspNetCore.Http.IHttpContextAccessor)')
  - [Context](#P-MarkSFrancis-AspNet-Core-Context-SessionService-Context 'MarkSFrancis.AspNet.Core.Context.SessionService.Context')
  - [Session](#P-MarkSFrancis-AspNet-Core-Context-SessionService-Session 'MarkSFrancis.AspNet.Core.Context.SessionService.Session')
  - [Get\`\`1(key)](#M-MarkSFrancis-AspNet-Core-Context-SessionService-Get``1-System-String- 'MarkSFrancis.AspNet.Core.Context.SessionService.Get``1(System.String)')
  - [Set\`\`1(key,value)](#M-MarkSFrancis-AspNet-Core-Context-SessionService-Set``1-System-String,``0- 'MarkSFrancis.AspNet.Core.Context.SessionService.Set``1(System.String,``0)')
- [StringBuilderExtensions](#T-MarkSFrancis-AspNet-Core-Extensions-StringBuilderExtensions 'MarkSFrancis.AspNet.Core.Extensions.StringBuilderExtensions')
  - [ToHtmlString(stringBuilder)](#M-MarkSFrancis-AspNet-Core-Extensions-StringBuilderExtensions-ToHtmlString-System-Text-StringBuilder- 'MarkSFrancis.AspNet.Core.Extensions.StringBuilderExtensions.ToHtmlString(System.Text.StringBuilder)')
- [StringExtensions](#T-MarkSFrancis-AspNet-Core-Extensions-StringExtensions 'MarkSFrancis.AspNet.Core.Extensions.StringExtensions')
  - [HtmlSanitise(textToSanitise)](#M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-HtmlSanitise-System-String- 'MarkSFrancis.AspNet.Core.Extensions.StringExtensions.HtmlSanitise(System.String)')
  - [HtmlUnsanitise(textToDesanitise)](#M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-HtmlUnsanitise-System-String- 'MarkSFrancis.AspNet.Core.Extensions.StringExtensions.HtmlUnsanitise(System.String)')
  - [ToHtmlString(text)](#M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-ToHtmlString-System-String- 'MarkSFrancis.AspNet.Core.Extensions.StringExtensions.ToHtmlString(System.String)')

<a name='assembly'></a>
# MarkSFrancis.AspNet.Core [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService'></a>
## BaseContextMetaService [#](#T-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context

##### Summary

A context meta service with helpers for access the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext'), response and request

<a name='M-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor-'></a>
### #ctor(httpContextAccessor) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [BaseContextMetaService](#T-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService 'MarkSFrancis.AspNet.Core.Context.BaseContextMetaService') using a [IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') to get the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpContextAccessor | [Microsoft.AspNetCore.Http.IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') |  |

<a name='P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Context'></a>
### Context `property` [#](#P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Context 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

<a name='P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Request'></a>
### Request `property` [#](#P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Request 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the current [Request](#P-Microsoft-AspNetCore-Http-HttpContext-Request 'Microsoft.AspNetCore.Http.HttpContext.Request')

<a name='P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Response'></a>
### Response `property` [#](#P-MarkSFrancis-AspNet-Core-Context-BaseContextMetaService-Response 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the current [Response](#P-Microsoft-AspNetCore-Http-HttpContext-Response 'Microsoft.AspNetCore.Http.HttpContext.Response')

<a name='T-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper'></a>
## CacheEntryOptionsHelper [#](#T-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Cache

##### Summary

A series of helpers for quickly generating cache storage options

<a name='P-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-MidnightTonight'></a>
### MidnightTonight `property` [#](#P-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-MidnightTonight 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

A cache entry option that specifies that the entry should expire at midnight tonight

<a name='M-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-Time-System-DateTimeOffset-'></a>
### Time(offset) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-Time-System-DateTimeOffset- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a cache entry option that specifies that the entry should expire at a set time of day

##### Returns

A cache entry option that specifies that the entry should expire at a set time of day

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| offset | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The time at which the cache entry should expire |

<a name='M-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-TimeAfterNow-System-TimeSpan-'></a>
### TimeAfterNow(time) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper-TimeAfterNow-System-TimeSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a cache entry option that specifies that the entry should expire after a set amount of time

##### Returns

A cache entry option that specifies that the entry should expire after a set amount of time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The lifetime of the cache entry |

<a name='T-MarkSFrancis-AspNet-Core-Context-CookiesService'></a>
## CookiesService [#](#T-MarkSFrancis-AspNet-Core-Context-CookiesService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context

##### Summary

A service for managing getting cookies from a request, and adding cookies to a response

<a name='M-MarkSFrancis-AspNet-Core-Context-CookiesService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor-'></a>
### #ctor(httpContextAccessor) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [CookiesService](#T-MarkSFrancis-AspNet-Core-Context-CookiesService 'MarkSFrancis.AspNet.Core.Context.CookiesService') using a [IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') to access the request and response cookies

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpContextAccessor | [Microsoft.AspNetCore.Http.IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') | The accessor for the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |

<a name='P-MarkSFrancis-AspNet-Core-Context-CookiesService-RequestCookies'></a>
### RequestCookies `property` [#](#P-MarkSFrancis-AspNet-Core-Context-CookiesService-RequestCookies 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The cookies contained within the request

<a name='P-MarkSFrancis-AspNet-Core-Context-CookiesService-ResponseCookies'></a>
### ResponseCookies `property` [#](#P-MarkSFrancis-AspNet-Core-Context-CookiesService-ResponseCookies 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The cookies contained within the response

<a name='M-MarkSFrancis-AspNet-Core-Context-CookiesService-Append-System-String,System-String-'></a>
### Append(key,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-Append-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie with a key to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to store the cookie with |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the cookie |

<a name='M-MarkSFrancis-AspNet-Core-Context-CookiesService-Append-System-String,System-String,Microsoft-AspNetCore-Http-CookieOptions-'></a>
### Append(key,value,options) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-Append-System-String,System-String,Microsoft-AspNetCore-Http-CookieOptions- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie with a key to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to store the cookie with |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the cookie |
| options | [Microsoft.AspNetCore.Http.CookieOptions](#T-Microsoft-AspNetCore-Http-CookieOptions 'Microsoft.AspNetCore.Http.CookieOptions') | The storage (such as expiration) options for the cookie |

<a name='M-MarkSFrancis-AspNet-Core-Context-CookiesService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-CookiesService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a cookie by key from the request

##### Returns

The value of the specified cookie

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the cookie to get |

<a name='T-MarkSFrancis-AspNet-Core-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-AspNet-Core-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='M-MarkSFrancis-AspNet-Core-ErrorFactoryExtensions-HttpContextRequired-MarkSFrancis-ErrorFactory-'></a>
### HttpContextRequired(factory) `method` [#](#M-MarkSFrancis-AspNet-Core-ErrorFactoryExtensions-HttpContextRequired-MarkSFrancis-ErrorFactory- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a [NullReferenceException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NullReferenceException 'System.NullReferenceException') describing that the [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') cannot be `null`

##### Returns

A [NullReferenceException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NullReferenceException 'System.NullReferenceException') describing that the [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') cannot be `null`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') to extend |

<a name='T-MarkSFrancis-AspNet-Core-Context-HeadersService'></a>
## HeadersService [#](#T-MarkSFrancis-AspNet-Core-Context-HeadersService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context

##### Summary

A service for managing getting headers from a request, and setting headers in the response

<a name='M-MarkSFrancis-AspNet-Core-Context-HeadersService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor-'></a>
### #ctor(httpContextAccessor) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Context-HeadersService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [HeadersService](#T-MarkSFrancis-AspNet-Core-Context-HeadersService 'MarkSFrancis.AspNet.Core.Context.HeadersService') using a [IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') to access the request and response headers

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpContextAccessor | [Microsoft.AspNetCore.Http.IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') | The accessor for the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |

<a name='P-MarkSFrancis-AspNet-Core-Context-HeadersService-RequestHeaders'></a>
### RequestHeaders `property` [#](#P-MarkSFrancis-AspNet-Core-Context-HeadersService-RequestHeaders 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers contained within the request

<a name='P-MarkSFrancis-AspNet-Core-Context-HeadersService-ResponseHeaders'></a>
### ResponseHeaders `property` [#](#P-MarkSFrancis-AspNet-Core-Context-HeadersService-ResponseHeaders 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers contained within the response

<a name='M-MarkSFrancis-AspNet-Core-Context-HeadersService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-HeadersService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a header by key from the request

##### Returns

The value of the specified header

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to get |

<a name='M-MarkSFrancis-AspNet-Core-Context-HeadersService-Set-System-String,System-String-'></a>
### Set(key,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-HeadersService-Set-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a header in the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to set |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the header |

<a name='T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1'></a>
## ICacheEntry\`1 [#](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Cache.Interfaces

##### Summary

A configured [LazyMemoryCache](#T-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache') entry

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data represented by this cache entry |

<a name='P-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-Key'></a>
### Key `property` [#](#P-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-Key 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The unique name or key for this cache entry

<a name='P-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-Options'></a>
### Options `property` [#](#P-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-Options 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The memory storage options for this cache entry. See [CacheEntryOptionsHelper](#T-MarkSFrancis-AspNet-Core-Cache-CacheEntryOptionsHelper 'MarkSFrancis.AspNet.Core.Cache.CacheEntryOptionsHelper') for easy configuration of options

<a name='M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-LoadFromExternalSource'></a>
### LoadFromExternalSource() `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry`1-LoadFromExternalSource 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The method used when loading the value for this cache entry from its external source

##### Returns

The value loaded from the cache

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService'></a>
## ICookiesService [#](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context.Interfaces

##### Summary

A service for managing getting cookies from a request, and adding cookies to a response

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Append-System-String,System-String-'></a>
### Append(key,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Append-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie with a key to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to store the cookie with |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the cookie |

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Append-System-String,System-String,Microsoft-AspNetCore-Http-CookieOptions-'></a>
### Append(key,value,options) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Append-System-String,System-String,Microsoft-AspNetCore-Http-CookieOptions- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie with a key to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to store the cookie with |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the cookie |
| options | [Microsoft.AspNetCore.Http.CookieOptions](#T-Microsoft-AspNetCore-Http-CookieOptions 'Microsoft.AspNetCore.Http.CookieOptions') | The storage (such as expiration) options for the cookie |

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ICookiesService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a cookie by key from the request

##### Returns

The value of the specified cookie

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the cookie to get |

<a name='T-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService'></a>
## IHeadersService [#](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context.Interfaces

##### Summary

A service for managing getting headers from a request, and setting headers in the response

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a header by key from the request

##### Returns

The value of the specified header

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to get |

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService-Set-System-String,System-String-'></a>
### Set(key,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-IHeadersService-Set-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a header in the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to set |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the header |

<a name='T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache'></a>
## ILazyMemoryCache [#](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Cache.Interfaces

##### Summary

A memory cache with lazy loading features

<a name='M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache-Get``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Get\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache-Get``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a value from the cache, or load it from the external source if it is not yet loaded into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache-Load``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Load\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-Interfaces-ILazyMemoryCache-Load``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Load a value into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='T-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService'></a>
## ISessionService [#](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context.Interfaces

##### Summary

A service for managing the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') session

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-Get``1-System-String-'></a>
### Get\`\`1(key) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-Get``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a session value by key from the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

##### Returns

The value of the specified data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the session data to get |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the data stored in this session slot |

<a name='M-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-Set``1-System-String,``0-'></a>
### Set\`\`1(key,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-Set``1-System-String,``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a session value by key to the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the session data to set |
| value | [\`\`0](#T-``0 '``0') | The value to set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the data to store in the session |

<a name='T-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache'></a>
## LazyMemoryCache [#](#T-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Cache

##### Summary

A memory cache with lazy loading features

<a name='M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-#ctor-Microsoft-Extensions-Caching-Memory-IMemoryCache-'></a>
### #ctor(cache) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-#ctor-Microsoft-Extensions-Caching-Memory-IMemoryCache- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [LazyMemoryCache](#T-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache') using an [IMemoryCache](#T-Microsoft-Extensions-Caching-Memory-IMemoryCache 'Microsoft.Extensions.Caching.Memory.IMemoryCache') for the cache storage

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cache | [Microsoft.Extensions.Caching.Memory.IMemoryCache](#T-Microsoft-Extensions-Caching-Memory-IMemoryCache 'Microsoft.Extensions.Caching.Memory.IMemoryCache') |  |

<a name='P-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Cache'></a>
### Cache `property` [#](#P-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Cache 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The cache used by this [LazyMemoryCache](#T-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Core.Cache.LazyMemoryCache'), where values are cached after loading

<a name='M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Get``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Get\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Get``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a value from the cache, or load it from the external source if it is not yet loaded into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Load``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Load\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Load``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Load a value into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Set``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0},``0-'></a>
### Set\`\`1(entry,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Cache-LazyMemoryCache-Set``1-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0},``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a value to the cache

##### Returns

The value set to the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Core-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Core.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |
| value | [\`\`0](#T-``0 '``0') | The value to set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to set |

<a name='T-MarkSFrancis-AspNet-Core-Context-SessionService'></a>
## SessionService [#](#T-MarkSFrancis-AspNet-Core-Context-SessionService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Context

##### Summary

A service for managing the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') session

<a name='M-MarkSFrancis-AspNet-Core-Context-SessionService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor-'></a>
### #ctor(httpContextAccessor) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Context-SessionService-#ctor-Microsoft-AspNetCore-Http-IHttpContextAccessor- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [SessionService](#T-MarkSFrancis-AspNet-Core-Context-SessionService 'MarkSFrancis.AspNet.Core.Context.SessionService') using a [IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') to access the current session

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpContextAccessor | [Microsoft.AspNetCore.Http.IHttpContextAccessor](#T-Microsoft-AspNetCore-Http-IHttpContextAccessor 'Microsoft.AspNetCore.Http.IHttpContextAccessor') | The accessor for the current [Context](#P-MarkSFrancis-AspNet-Core-Context-SessionService-Context 'MarkSFrancis.AspNet.Core.Context.SessionService.Context') |

<a name='P-MarkSFrancis-AspNet-Core-Context-SessionService-Context'></a>
### Context `property` [#](#P-MarkSFrancis-AspNet-Core-Context-SessionService-Context 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

<a name='P-MarkSFrancis-AspNet-Core-Context-SessionService-Session'></a>
### Session `property` [#](#P-MarkSFrancis-AspNet-Core-Context-SessionService-Session 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The current request's [ISession](#T-Microsoft-AspNetCore-Http-ISession 'Microsoft.AspNetCore.Http.ISession')

<a name='M-MarkSFrancis-AspNet-Core-Context-SessionService-Get``1-System-String-'></a>
### Get\`\`1(key) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-SessionService-Get``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a session value by key from the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

##### Returns

The value of the specified data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the session data to get |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the data stored in this session slot |

<a name='M-MarkSFrancis-AspNet-Core-Context-SessionService-Set``1-System-String,``0-'></a>
### Set\`\`1(key,value) `method` [#](#M-MarkSFrancis-AspNet-Core-Context-SessionService-Set``1-System-String,``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a session value by key to the current [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the session data to set |
| value | [\`\`0](#T-``0 '``0') | The value to set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the data to store in the session |

<a name='T-MarkSFrancis-AspNet-Core-Extensions-StringBuilderExtensions'></a>
## StringBuilderExtensions [#](#T-MarkSFrancis-AspNet-Core-Extensions-StringBuilderExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Extensions

##### Summary

Extensions for [StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder')

<a name='M-MarkSFrancis-AspNet-Core-Extensions-StringBuilderExtensions-ToHtmlString-System-Text-StringBuilder-'></a>
### ToHtmlString(stringBuilder) `method` [#](#M-MarkSFrancis-AspNet-Core-Extensions-StringBuilderExtensions-ToHtmlString-System-Text-StringBuilder- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Export the value of this [StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder') as a [HtmlString](#T-Microsoft-AspNetCore-Html-HtmlString 'Microsoft.AspNetCore.Html.HtmlString')

##### Returns

`stringBuilder` converted to a [HtmlString](#T-Microsoft-AspNetCore-Html-HtmlString 'Microsoft.AspNetCore.Html.HtmlString')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stringBuilder | [System.Text.StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder') | The [StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder') to convert |

<a name='T-MarkSFrancis-AspNet-Core-Extensions-StringExtensions'></a>
## StringExtensions [#](#T-MarkSFrancis-AspNet-Core-Extensions-StringExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Extensions

##### Summary

Extensions for [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

<a name='M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-HtmlSanitise-System-String-'></a>
### HtmlSanitise(textToSanitise) `method` [#](#M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-HtmlSanitise-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitise a string for HTML

##### Returns

`textToSanitise` sanitised for HTML

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textToSanitise | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to sanitise |

<a name='M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-HtmlUnsanitise-System-String-'></a>
### HtmlUnsanitise(textToDesanitise) `method` [#](#M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-HtmlUnsanitise-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Desanitise a string encoded for HTML

##### Returns

The HTML encoded string `textToDesanitise` desanitised

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textToDesanitise | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to desanitise |

<a name='M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-ToHtmlString-System-String-'></a>
### ToHtmlString(text) `method` [#](#M-MarkSFrancis-AspNet-Core-Extensions-StringExtensions-ToHtmlString-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this string to a [HtmlString](#T-Microsoft-AspNetCore-Html-HtmlString 'Microsoft.AspNetCore.Html.HtmlString'), without sanitising its value

##### Returns

`text` converted to a [HtmlString](#T-Microsoft-AspNetCore-Html-HtmlString 'Microsoft.AspNetCore.Html.HtmlString'), without sanitisation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to convert to a [HtmlString](#T-Microsoft-AspNetCore-Html-HtmlString 'Microsoft.AspNetCore.Html.HtmlString') |
