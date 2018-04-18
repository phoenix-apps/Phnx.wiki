<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [BaseContextMetaService](#T-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService 'MarkSFrancis.AspNet.Windows.Context.BaseContextMetaService')
  - [Context](#P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Context 'MarkSFrancis.AspNet.Windows.Context.BaseContextMetaService.Context')
  - [Request](#P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Request 'MarkSFrancis.AspNet.Windows.Context.BaseContextMetaService.Request')
  - [Response](#P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Response 'MarkSFrancis.AspNet.Windows.Context.BaseContextMetaService.Response')
- [CachePolicyHelper](#T-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper 'MarkSFrancis.AspNet.Windows.Cache.CachePolicyHelper')
  - [MidnightTonight](#P-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-MidnightTonight 'MarkSFrancis.AspNet.Windows.Cache.CachePolicyHelper.MidnightTonight')
  - [Time(offset)](#M-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-Time-System-DateTimeOffset- 'MarkSFrancis.AspNet.Windows.Cache.CachePolicyHelper.Time(System.DateTimeOffset)')
  - [TimeAfterNow(time)](#M-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-TimeAfterNow-System-TimeSpan- 'MarkSFrancis.AspNet.Windows.Cache.CachePolicyHelper.TimeAfterNow(System.TimeSpan)')
- [CookiesService](#T-MarkSFrancis-AspNet-Windows-Context-CookiesService 'MarkSFrancis.AspNet.Windows.Context.CookiesService')
  - [RequestCookies](#P-MarkSFrancis-AspNet-Windows-Context-CookiesService-RequestCookies 'MarkSFrancis.AspNet.Windows.Context.CookiesService.RequestCookies')
  - [ResponseCookies](#P-MarkSFrancis-AspNet-Windows-Context-CookiesService-ResponseCookies 'MarkSFrancis.AspNet.Windows.Context.CookiesService.ResponseCookies')
  - [Append(cookie)](#M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Append-System-Web-HttpCookie- 'MarkSFrancis.AspNet.Windows.Context.CookiesService.Append(System.Web.HttpCookie)')
  - [Append(key,value)](#M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Append-System-String,System-String- 'MarkSFrancis.AspNet.Windows.Context.CookiesService.Append(System.String,System.String)')
  - [Get(key)](#M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Get-System-String- 'MarkSFrancis.AspNet.Windows.Context.CookiesService.Get(System.String)')
- [ErrorFactoryExtensions](#T-MarkSFrancis-AspNet-Windows-ErrorFactoryExtensions 'MarkSFrancis.AspNet.Windows.ErrorFactoryExtensions')
  - [HttpContextRequired(factory)](#M-MarkSFrancis-AspNet-Windows-ErrorFactoryExtensions-HttpContextRequired-MarkSFrancis-ErrorFactory- 'MarkSFrancis.AspNet.Windows.ErrorFactoryExtensions.HttpContextRequired(MarkSFrancis.ErrorFactory)')
- [HeadersService](#T-MarkSFrancis-AspNet-Windows-Context-HeadersService 'MarkSFrancis.AspNet.Windows.Context.HeadersService')
  - [RequestHeaders](#P-MarkSFrancis-AspNet-Windows-Context-HeadersService-RequestHeaders 'MarkSFrancis.AspNet.Windows.Context.HeadersService.RequestHeaders')
  - [ResponseHeaders](#P-MarkSFrancis-AspNet-Windows-Context-HeadersService-ResponseHeaders 'MarkSFrancis.AspNet.Windows.Context.HeadersService.ResponseHeaders')
  - [Get(key)](#M-MarkSFrancis-AspNet-Windows-Context-HeadersService-Get-System-String- 'MarkSFrancis.AspNet.Windows.Context.HeadersService.Get(System.String)')
  - [Set(key,value)](#M-MarkSFrancis-AspNet-Windows-Context-HeadersService-Set-System-String,System-String- 'MarkSFrancis.AspNet.Windows.Context.HeadersService.Set(System.String,System.String)')
- [ICacheEntry\`1](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry`1')
  - [Key](#P-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-Key 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry`1.Key')
  - [Policy](#P-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-Policy 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry`1.Policy')
  - [LoadFromExternalSource()](#M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-LoadFromExternalSource 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry`1.LoadFromExternalSource')
- [ICookiesService](#T-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ICookiesService')
  - [Append(cookie)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Append-System-Web-HttpCookie- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ICookiesService.Append(System.Web.HttpCookie)')
  - [Append(key,value)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Append-System-String,System-String- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ICookiesService.Append(System.String,System.String)')
  - [Get(key)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Get-System-String- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ICookiesService.Get(System.String)')
- [IHeadersService](#T-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService 'MarkSFrancis.AspNet.Windows.Context.Interfaces.IHeadersService')
  - [Get(key)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService-Get-System-String- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.IHeadersService.Get(System.String)')
  - [Set(key,value)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService-Set-System-String,System-String- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.IHeadersService.Set(System.String,System.String)')
- [ILazyMemoryCache](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ILazyMemoryCache')
  - [Get\`\`1(entry)](#M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache-Get``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ILazyMemoryCache.Get``1(MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0})')
  - [Load\`\`1(entry)](#M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache-Load``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ILazyMemoryCache.Load``1(MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0})')
- [ISessionService](#T-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ISessionService')
  - [Get\`\`1(key)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService-Get``1-System-String- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ISessionService.Get``1(System.String)')
  - [Set\`\`1(key,value)](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService-Set``1-System-String,``0- 'MarkSFrancis.AspNet.Windows.Context.Interfaces.ISessionService.Set``1(System.String,``0)')
- [LazyMemoryCache](#T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache')
  - [#ctor()](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-#ctor 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache.#ctor')
  - [#ctor(cache)](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-#ctor-System-Runtime-Caching-ObjectCache- 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache.#ctor(System.Runtime.Caching.ObjectCache)')
  - [Cache](#P-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Cache 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache.Cache')
  - [Get\`\`1(entry)](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Get``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache.Get``1(MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0})')
  - [Load\`\`1(entry)](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Load``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache.Load``1(MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0})')
  - [Set\`\`1(entry,value)](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Set``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0},``0- 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache.Set``1(MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0},``0)')
- [SessionService](#T-MarkSFrancis-AspNet-Windows-Context-SessionService 'MarkSFrancis.AspNet.Windows.Context.SessionService')
  - [Context](#P-MarkSFrancis-AspNet-Windows-Context-SessionService-Context 'MarkSFrancis.AspNet.Windows.Context.SessionService.Context')
  - [Session](#P-MarkSFrancis-AspNet-Windows-Context-SessionService-Session 'MarkSFrancis.AspNet.Windows.Context.SessionService.Session')
  - [Get\`\`1(key)](#M-MarkSFrancis-AspNet-Windows-Context-SessionService-Get``1-System-String- 'MarkSFrancis.AspNet.Windows.Context.SessionService.Get``1(System.String)')
  - [Set\`\`1(key,value)](#M-MarkSFrancis-AspNet-Windows-Context-SessionService-Set``1-System-String,``0- 'MarkSFrancis.AspNet.Windows.Context.SessionService.Set``1(System.String,``0)')
- [StringBuilderExtensions](#T-MarkSFrancis-AspNet-Windows-Extensions-StringBuilderExtensions 'MarkSFrancis.AspNet.Windows.Extensions.StringBuilderExtensions')
  - [ToHtmlString(stringBuilder)](#M-MarkSFrancis-AspNet-Windows-Extensions-StringBuilderExtensions-ToHtmlString-System-Text-StringBuilder- 'MarkSFrancis.AspNet.Windows.Extensions.StringBuilderExtensions.ToHtmlString(System.Text.StringBuilder)')
- [StringExtensions](#T-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions 'MarkSFrancis.AspNet.Windows.Extensions.StringExtensions')
  - [HtmlSanitise(textToSanitise)](#M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-HtmlSanitise-System-String- 'MarkSFrancis.AspNet.Windows.Extensions.StringExtensions.HtmlSanitise(System.String)')
  - [HtmlUnsanitise(textToDesanitise)](#M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-HtmlUnsanitise-System-String- 'MarkSFrancis.AspNet.Windows.Extensions.StringExtensions.HtmlUnsanitise(System.String)')
  - [ToHtmlString(text)](#M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-ToHtmlString-System-String- 'MarkSFrancis.AspNet.Windows.Extensions.StringExtensions.ToHtmlString(System.String)')
- [TagBuilderExtensions](#T-MarkSFrancis-AspNet-Windows-Extensions-TagBuilderExtensions 'MarkSFrancis.AspNet.Windows.Extensions.TagBuilderExtensions')
  - [ToMvcHtmlString(tag,renderMode)](#M-MarkSFrancis-AspNet-Windows-Extensions-TagBuilderExtensions-ToMvcHtmlString-System-Web-Mvc-TagBuilder,System-Web-Mvc-TagRenderMode- 'MarkSFrancis.AspNet.Windows.Extensions.TagBuilderExtensions.ToMvcHtmlString(System.Web.Mvc.TagBuilder,System.Web.Mvc.TagRenderMode)')

<a name='assembly'></a>
# MarkSFrancis.AspNet.Windows [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService'></a>
## BaseContextMetaService [#](#T-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context

##### Summary

A context meta service with helpers for access the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext'), response and request

<a name='P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Context'></a>
### Context `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Context 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext')

<a name='P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Request'></a>
### Request `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Request 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the current [Request](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext.Request 'System.Web.HttpContext.Request')

<a name='P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Response'></a>
### Response `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-BaseContextMetaService-Response 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the current [Response](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext.Response 'System.Web.HttpContext.Response')

<a name='T-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper'></a>
## CachePolicyHelper [#](#T-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Cache

##### Summary

A series of helpers for quickly generating cache storage policies

<a name='P-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-MidnightTonight'></a>
### MidnightTonight `property` [#](#P-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-MidnightTonight 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

A cache policy that specifies that the entry should expire at midnight tonight

<a name='M-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-Time-System-DateTimeOffset-'></a>
### Time(offset) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-Time-System-DateTimeOffset- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a cache policy that specifies that the entry should expire at a set time of day

##### Returns

A cache policy that specifies that the entry should expire at a set time of day

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| offset | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The time at which the cache entry should expire |

<a name='M-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-TimeAfterNow-System-TimeSpan-'></a>
### TimeAfterNow(time) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper-TimeAfterNow-System-TimeSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a cache policy that specifies that the entry should expire after a set amount of time

##### Returns

A cache policy that specifies that the entry should expire after a set amount of time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The lifetime of the cache entry |

<a name='T-MarkSFrancis-AspNet-Windows-Context-CookiesService'></a>
## CookiesService [#](#T-MarkSFrancis-AspNet-Windows-Context-CookiesService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context

##### Summary

A service for managing getting cookies from a request, and adding cookies to a response

<a name='P-MarkSFrancis-AspNet-Windows-Context-CookiesService-RequestCookies'></a>
### RequestCookies `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-CookiesService-RequestCookies 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The cookies contained within the request

<a name='P-MarkSFrancis-AspNet-Windows-Context-CookiesService-ResponseCookies'></a>
### ResponseCookies `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-CookiesService-ResponseCookies 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The cookies contained within the response

<a name='M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Append-System-Web-HttpCookie-'></a>
### Append(cookie) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Append-System-Web-HttpCookie- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cookie | [System.Web.HttpCookie](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpCookie 'System.Web.HttpCookie') | The cookie to append |

<a name='M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Append-System-String,System-String-'></a>
### Append(key,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Append-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie with a key to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to store the cookie with |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the cookie |

<a name='M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-CookiesService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a cookie by key from the request

##### Returns

The value of the specified cookie

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the cookie to get |

<a name='T-MarkSFrancis-AspNet-Windows-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-AspNet-Windows-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='M-MarkSFrancis-AspNet-Windows-ErrorFactoryExtensions-HttpContextRequired-MarkSFrancis-ErrorFactory-'></a>
### HttpContextRequired(factory) `method` [#](#M-MarkSFrancis-AspNet-Windows-ErrorFactoryExtensions-HttpContextRequired-MarkSFrancis-ErrorFactory- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a [NullReferenceException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NullReferenceException 'System.NullReferenceException') describing that the [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext') cannot be `null`

##### Returns

A [NullReferenceException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NullReferenceException 'System.NullReferenceException') describing that the [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext') cannot be `null`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') to extend |

<a name='T-MarkSFrancis-AspNet-Windows-Context-HeadersService'></a>
## HeadersService [#](#T-MarkSFrancis-AspNet-Windows-Context-HeadersService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context

##### Summary

A service for managing getting headers from a request, and setting headers in the response

<a name='P-MarkSFrancis-AspNet-Windows-Context-HeadersService-RequestHeaders'></a>
### RequestHeaders `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-HeadersService-RequestHeaders 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers contained within the request

<a name='P-MarkSFrancis-AspNet-Windows-Context-HeadersService-ResponseHeaders'></a>
### ResponseHeaders `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-HeadersService-ResponseHeaders 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers contained within the response

<a name='M-MarkSFrancis-AspNet-Windows-Context-HeadersService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-HeadersService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a header by key from the request

##### Returns

The value of the specified header

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to get |

<a name='M-MarkSFrancis-AspNet-Windows-Context-HeadersService-Set-System-String,System-String-'></a>
### Set(key,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-HeadersService-Set-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a header in the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to set |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the header |

<a name='T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1'></a>
## ICacheEntry\`1 [#](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Cache.Interfaces

##### Summary

A configured [LazyMemoryCache](#T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache') entry

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data represented by this cache entry |

<a name='P-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-Key'></a>
### Key `property` [#](#P-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-Key 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The unique name or key for this cache entry

<a name='P-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-Policy'></a>
### Policy `property` [#](#P-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-Policy 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The memory storage options for this cache entry. See [CachePolicyHelper](#T-MarkSFrancis-AspNet-Windows-Cache-CachePolicyHelper 'MarkSFrancis.AspNet.Windows.Cache.CachePolicyHelper') for easy configuration of options

<a name='M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-LoadFromExternalSource'></a>
### LoadFromExternalSource() `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry`1-LoadFromExternalSource 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The method used when loading the value for this cache entry from its external source

##### Returns

The value loaded from the cache

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService'></a>
## ICookiesService [#](#T-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context.Interfaces

##### Summary

A service for managing getting cookies from a request, and adding cookies to a response

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Append-System-Web-HttpCookie-'></a>
### Append(cookie) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Append-System-Web-HttpCookie- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cookie | [System.Web.HttpCookie](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpCookie 'System.Web.HttpCookie') | The cookie to append |

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Append-System-String,System-String-'></a>
### Append(key,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Append-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append a cookie with a key to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to store the cookie with |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the cookie |

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ICookiesService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a cookie by key from the request

##### Returns

The value of the specified cookie

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the cookie to get |

<a name='T-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService'></a>
## IHeadersService [#](#T-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context.Interfaces

##### Summary

A service for managing getting headers from a request, and setting headers in the response

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService-Get-System-String-'></a>
### Get(key) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a header by key from the request

##### Returns

The value of the specified header

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to get |

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService-Set-System-String,System-String-'></a>
### Set(key,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-IHeadersService-Set-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a header in the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the header to set |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value of the header |

<a name='T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache'></a>
## ILazyMemoryCache [#](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Cache.Interfaces

##### Summary

A memory cache with lazy loading features

<a name='M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache-Get``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Get\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache-Get``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a value from the cache, or load it from the external source if it is not yet loaded into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache-Load``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Load\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ILazyMemoryCache-Load``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Load a value into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='T-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService'></a>
## ISessionService [#](#T-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context.Interfaces

##### Summary

A service for managing the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext') session

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService-Get``1-System-String-'></a>
### Get\`\`1(key) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService-Get``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a session value by key from the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext')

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

<a name='M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService-Set``1-System-String,``0-'></a>
### Set\`\`1(key,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-Interfaces-ISessionService-Set``1-System-String,``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a session value by key to the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the session data to set |
| value | [\`\`0](#T-``0 '``0') | The value to set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the data to store in the session |

<a name='T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache'></a>
## LazyMemoryCache [#](#T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Cache

##### Summary

A memory cache with lazy loading features

<a name='M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [LazyMemoryCache](#T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache') using [Default](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Caching.MemoryCache.Default 'System.Runtime.Caching.MemoryCache.Default')

##### Parameters

This constructor has no parameters.

<a name='M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-#ctor-System-Runtime-Caching-ObjectCache-'></a>
### #ctor(cache) `constructor` [#](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-#ctor-System-Runtime-Caching-ObjectCache- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [LazyMemoryCache](#T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache') using an [ObjectCache](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Caching.ObjectCache 'System.Runtime.Caching.ObjectCache') for the cache storage

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cache | [System.Runtime.Caching.ObjectCache](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Caching.ObjectCache 'System.Runtime.Caching.ObjectCache') | The cache to load from and to |

<a name='P-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Cache'></a>
### Cache `property` [#](#P-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Cache 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The cache used by this [LazyMemoryCache](#T-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache 'MarkSFrancis.AspNet.Windows.Cache.LazyMemoryCache'), where values are cached after loading

<a name='M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Get``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Get\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Get``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a value from the cache, or load it from the external source if it is not yet loaded into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Load``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}-'></a>
### Load\`\`1(entry) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Load``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Load a value into the cache

##### Returns

The loaded value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data to load |

<a name='M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Set``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0},``0-'></a>
### Set\`\`1(entry,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Cache-LazyMemoryCache-Set``1-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0},``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a value to the cache

##### Returns

The value set to the cache

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{\`\`0}](#T-MarkSFrancis-AspNet-Windows-Cache-Interfaces-ICacheEntry{``0} 'MarkSFrancis.AspNet.Windows.Cache.Interfaces.ICacheEntry{``0}') | The cache entry containing the loading configuration |
| value | [\`\`0](#T-``0 '``0') | The value to set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of value to set |

<a name='T-MarkSFrancis-AspNet-Windows-Context-SessionService'></a>
## SessionService [#](#T-MarkSFrancis-AspNet-Windows-Context-SessionService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Context

##### Summary

A service for managing the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext') session

<a name='P-MarkSFrancis-AspNet-Windows-Context-SessionService-Context'></a>
### Context `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-SessionService-Context 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext')

<a name='P-MarkSFrancis-AspNet-Windows-Context-SessionService-Session'></a>
### Session `property` [#](#P-MarkSFrancis-AspNet-Windows-Context-SessionService-Session 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The current request's session

<a name='M-MarkSFrancis-AspNet-Windows-Context-SessionService-Get``1-System-String-'></a>
### Get\`\`1(key) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-SessionService-Get``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get a session value by key from the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext')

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

<a name='M-MarkSFrancis-AspNet-Windows-Context-SessionService-Set``1-System-String,``0-'></a>
### Set\`\`1(key,value) `method` [#](#M-MarkSFrancis-AspNet-Windows-Context-SessionService-Set``1-System-String,``0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set a session value by key to the current [HttpContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HttpContext 'System.Web.HttpContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key to the session data to set |
| value | [\`\`0](#T-``0 '``0') | The value to set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the data to store in the session |

<a name='T-MarkSFrancis-AspNet-Windows-Extensions-StringBuilderExtensions'></a>
## StringBuilderExtensions [#](#T-MarkSFrancis-AspNet-Windows-Extensions-StringBuilderExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Extensions

##### Summary

Extensions for [StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder')

<a name='M-MarkSFrancis-AspNet-Windows-Extensions-StringBuilderExtensions-ToHtmlString-System-Text-StringBuilder-'></a>
### ToHtmlString(stringBuilder) `method` [#](#M-MarkSFrancis-AspNet-Windows-Extensions-StringBuilderExtensions-ToHtmlString-System-Text-StringBuilder- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Export the value of this [StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder') as a [HtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HtmlString 'System.Web.HtmlString')

##### Returns

`stringBuilder` converted to a [HtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HtmlString 'System.Web.HtmlString')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stringBuilder | [System.Text.StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder') | The [StringBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.StringBuilder 'System.Text.StringBuilder') to convert |

<a name='T-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions'></a>
## StringExtensions [#](#T-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Extensions

##### Summary

Extensions for [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

<a name='M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-HtmlSanitise-System-String-'></a>
### HtmlSanitise(textToSanitise) `method` [#](#M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-HtmlSanitise-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitise a string for HTML

##### Returns

`textToSanitise` sanitised for HTML

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textToSanitise | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to sanitise |

<a name='M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-HtmlUnsanitise-System-String-'></a>
### HtmlUnsanitise(textToDesanitise) `method` [#](#M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-HtmlUnsanitise-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Desanitise a string encoded for HTML

##### Returns

The HTML encoded string `textToDesanitise` desanitised

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textToDesanitise | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to desanitise |

<a name='M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-ToHtmlString-System-String-'></a>
### ToHtmlString(text) `method` [#](#M-MarkSFrancis-AspNet-Windows-Extensions-StringExtensions-ToHtmlString-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this string to a [HtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HtmlString 'System.Web.HtmlString'), without sanitising its value

##### Returns

`text` converted to a [HtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HtmlString 'System.Web.HtmlString'), without sanitisation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text to convert to a [HtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.HtmlString 'System.Web.HtmlString') |

<a name='T-MarkSFrancis-AspNet-Windows-Extensions-TagBuilderExtensions'></a>
## TagBuilderExtensions [#](#T-MarkSFrancis-AspNet-Windows-Extensions-TagBuilderExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Windows.Extensions

##### Summary

Extensions for [TagBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagBuilder 'System.Web.Mvc.TagBuilder')

<a name='M-MarkSFrancis-AspNet-Windows-Extensions-TagBuilderExtensions-ToMvcHtmlString-System-Web-Mvc-TagBuilder,System-Web-Mvc-TagRenderMode-'></a>
### ToMvcHtmlString(tag,renderMode) `method` [#](#M-MarkSFrancis-AspNet-Windows-Extensions-TagBuilderExtensions-ToMvcHtmlString-System-Web-Mvc-TagBuilder,System-Web-Mvc-TagRenderMode- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Render the current [TagBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagBuilder 'System.Web.Mvc.TagBuilder') to a [MvcHtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.MvcHtmlString 'System.Web.Mvc.MvcHtmlString')

##### Returns

`tag` rendered to a [MvcHtmlString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.MvcHtmlString 'System.Web.Mvc.MvcHtmlString')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [System.Web.Mvc.TagBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagBuilder 'System.Web.Mvc.TagBuilder') | The [TagBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagBuilder 'System.Web.Mvc.TagBuilder') to render |
| renderMode | [System.Web.Mvc.TagRenderMode](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagRenderMode 'System.Web.Mvc.TagRenderMode') | The [TagRenderMode](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagRenderMode 'System.Web.Mvc.TagRenderMode') to use when rendering the current [TagBuilder](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Web.Mvc.TagBuilder 'System.Web.Mvc.TagBuilder') |
