<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ApiClient](#T-MarkSFrancis-Web-Fluent-ApiClient 'MarkSFrancis.Web.Fluent.ApiClient')
  - [#ctor()](#M-MarkSFrancis-Web-Fluent-ApiClient-#ctor 'MarkSFrancis.Web.Fluent.ApiClient.#ctor')
  - [#ctor(apiRequestService)](#M-MarkSFrancis-Web-Fluent-ApiClient-#ctor-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService- 'MarkSFrancis.Web.Fluent.ApiClient.#ctor(MarkSFrancis.Web.Services.Interfaces.IHttpRequestService)')
  - [CreateRequest(url,urlSegments)](#M-MarkSFrancis-Web-Fluent-ApiClient-CreateRequest-System-String,System-String[]- 'MarkSFrancis.Web.Fluent.ApiClient.CreateRequest(System.String,System.String[])')
  - [CreateRequest(url,urlSegments)](#M-MarkSFrancis-Web-Fluent-ApiClient-CreateRequest-System-String,System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Web.Fluent.ApiClient.CreateRequest(System.String,System.Collections.Generic.IEnumerable{System.String})')
- [ApiJsonResponseMessage\`1](#T-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1')
  - [#ctor(msg)](#M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-#ctor-System-Net-Http-HttpResponseMessage- 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1.#ctor(System.Net.Http.HttpResponseMessage)')
  - [BodyDeserialized](#P-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-BodyDeserialized 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1.BodyDeserialized')
- [ApiRequestMessage](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage')
  - [Content](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Content 'MarkSFrancis.Web.Models.Request.ApiRequestMessage.Content')
  - [ContentType](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-ContentType 'MarkSFrancis.Web.Models.Request.ApiRequestMessage.ContentType')
  - [Headers](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Headers 'MarkSFrancis.Web.Models.Request.ApiRequestMessage.Headers')
  - [Method](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Method 'MarkSFrancis.Web.Models.Request.ApiRequestMessage.Method')
  - [Url](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Url 'MarkSFrancis.Web.Models.Request.ApiRequestMessage.Url')
  - [ToRequestMessage()](#M-MarkSFrancis-Web-Models-Request-ApiRequestMessage-ToRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage.ToRequestMessage')
- [ApiResponseMessage](#T-MarkSFrancis-Web-Models-Response-ApiResponseMessage 'MarkSFrancis.Web.Models.Response.ApiResponseMessage')
  - [#ctor(message)](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-#ctor-System-Net-Http-HttpResponseMessage- 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.#ctor(System.Net.Http.HttpResponseMessage)')
  - [Body](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Body 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.Body')
  - [Headers](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Headers 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.Headers')
  - [IsSuccessStatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.IsSuccessStatusCode')
  - [StatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.StatusCode')
  - [ThrowIfNotSuccessStatus()](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfNotSuccessStatus 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.ThrowIfNotSuccessStatus')
  - [ThrowIfStatusCodeIsNot(successCodes)](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Collections-Generic-IEnumerable{System-Net-HttpStatusCode}- 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.ThrowIfStatusCodeIsNot(System.Collections.Generic.IEnumerable{System.Net.HttpStatusCode})')
  - [ThrowIfStatusCodeIsNot(successCodes)](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Net-HttpStatusCode[]- 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.ThrowIfStatusCodeIsNot(System.Net.HttpStatusCode[])')
- [ContentType](#T-MarkSFrancis-Web-Models-ContentType 'MarkSFrancis.Web.Models.ContentType')
  - [Form](#F-MarkSFrancis-Web-Models-ContentType-Form 'MarkSFrancis.Web.Models.ContentType.Form')
  - [Json](#F-MarkSFrancis-Web-Models-ContentType-Json 'MarkSFrancis.Web.Models.ContentType.Json')
  - [Text](#F-MarkSFrancis-Web-Models-ContentType-Text 'MarkSFrancis.Web.Models.ContentType.Text')
- [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')
  - [AppendHeader(key,value)](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeader-System-String,System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.AppendHeader(System.String,System.String)')
  - [AppendHeaders(headers)](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}- 'MarkSFrancis.Web.Fluent.FluentRequest.AppendHeaders(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}})')
  - [Send(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-Net-Http-HttpMethod- 'MarkSFrancis.Web.Fluent.FluentRequest.Send(System.Net.Http.HttpMethod)')
  - [Send(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.Send(System.String)')
  - [SendWithJsonResponse\`\`1(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-Net-Http-HttpMethod- 'MarkSFrancis.Web.Fluent.FluentRequest.SendWithJsonResponse``1(System.Net.Http.HttpMethod)')
  - [SendWithJsonResponse\`\`1(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.SendWithJsonResponse``1(System.String)')
  - [UseHeaders(headers)](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseHeaders-System-Net-Http-Headers-HttpRequestHeaders- 'MarkSFrancis.Web.Fluent.FluentRequest.UseHeaders(System.Net.Http.Headers.HttpRequestHeaders)')
  - [UseHeaders(headers)](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}- 'MarkSFrancis.Web.Fluent.FluentRequest.UseHeaders(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}})')
  - [UseUrl(baseUrl,urlSegments)](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String,System-String[]- 'MarkSFrancis.Web.Fluent.FluentRequest.UseUrl(System.String,System.String[])')
  - [UseUrl(baseUrl,urlSegments)](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String,System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Web.Fluent.FluentRequest.UseUrl(System.String,System.Collections.Generic.IEnumerable{System.String})')
  - [WithBody(contentType,body)](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithBody-System-String,System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.WithBody(System.String,System.String)')
  - [WithJsonBody(body)](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithJsonBody-System-Object- 'MarkSFrancis.Web.Fluent.FluentRequest.WithJsonBody(System.Object)')
  - [WithPlainTextBody(body)](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithPlainTextBody-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.WithPlainTextBody(System.String)')
  - [WithQuery(queryString)](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithQuery-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.WithQuery(System.String)')
  - [WithQuery(query)](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithQuery-System-Object- 'MarkSFrancis.Web.Fluent.FluentRequest.WithQuery(System.Object)')
  - [WithUrlFormBody(body)](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithUrlFormBody-System-Object- 'MarkSFrancis.Web.Fluent.FluentRequest.WithUrlFormBody(System.Object)')
- [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService')
  - [HttpClient](#F-MarkSFrancis-Web-Services-HttpRequestService-HttpClient 'MarkSFrancis.Web.Services.HttpRequestService.HttpClient')
  - [SendAsync(request)](#M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-MarkSFrancis-Web-Models-Request-ApiRequestMessage- 'MarkSFrancis.Web.Services.HttpRequestService.SendAsync(MarkSFrancis.Web.Models.Request.ApiRequestMessage)')
- [IHttpRequestService](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService')
  - [SendAsync(request)](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-MarkSFrancis-Web-Models-Request-ApiRequestMessage- 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService.SendAsync(MarkSFrancis.Web.Models.Request.ApiRequestMessage)')
- [UrlBuilder](#T-MarkSFrancis-Web-Services-UrlBuilder 'MarkSFrancis.Web.Services.UrlBuilder')
  - [SetQueryString(url,queryString)](#M-MarkSFrancis-Web-Services-UrlBuilder-SetQueryString-System-String,System-String- 'MarkSFrancis.Web.Services.UrlBuilder.SetQueryString(System.String,System.String)')
  - [ToQueryString(query)](#M-MarkSFrancis-Web-Services-UrlBuilder-ToQueryString-System-Object- 'MarkSFrancis.Web.Services.UrlBuilder.ToQueryString(System.Object)')
  - [ToUrl(baseUrl,pathSegments)](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-String[]- 'MarkSFrancis.Web.Services.UrlBuilder.ToUrl(System.String,System.String[])')
  - [ToUrl(baseUrl,sanitisePathSegments,pathSegments)](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Boolean,System-String[]- 'MarkSFrancis.Web.Services.UrlBuilder.ToUrl(System.String,System.Boolean,System.String[])')
  - [ToUrl(baseUrl,pathSegments)](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Web.Services.UrlBuilder.ToUrl(System.String,System.Collections.Generic.IEnumerable{System.String})')
  - [ToUrl(baseUrl,sanitisePathSegments,pathSegments)](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Boolean,System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Web.Services.UrlBuilder.ToUrl(System.String,System.Boolean,System.Collections.Generic.IEnumerable{System.String})')

<a name='assembly'></a>
# MarkSFrancis.Web [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Web-Fluent-ApiClient'></a>
## ApiClient [#](#T-MarkSFrancis-Web-Fluent-ApiClient 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Fluent

##### Summary

An API client helper, used to generate requests

<a name='M-MarkSFrancis-Web-Fluent-ApiClient-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Web-Fluent-ApiClient-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [ApiClient](#T-MarkSFrancis-Web-Fluent-ApiClient 'MarkSFrancis.Web.Fluent.ApiClient') using [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService') to handle sending and recieving over HTTP

##### Parameters

This constructor has no parameters.

<a name='M-MarkSFrancis-Web-Fluent-ApiClient-#ctor-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-'></a>
### #ctor(apiRequestService) `constructor` [#](#M-MarkSFrancis-Web-Fluent-ApiClient-#ctor-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [ApiClient](#T-MarkSFrancis-Web-Fluent-ApiClient 'MarkSFrancis.Web.Fluent.ApiClient') with a custom or test implementation of [IHttpRequestService](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| apiRequestService | [MarkSFrancis.Web.Services.Interfaces.IHttpRequestService](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService') |  |

<a name='M-MarkSFrancis-Web-Fluent-ApiClient-CreateRequest-System-String,System-String[]-'></a>
### CreateRequest(url,urlSegments) `method` [#](#M-MarkSFrancis-Web-Fluent-ApiClient-CreateRequest-System-String,System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new API request

##### Returns

A fluent request builder

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The url to point the request to |
| urlSegments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | Any sub-url path segments. These are escaped and then joined onto the end of the url, with a "/" between each one |

<a name='M-MarkSFrancis-Web-Fluent-ApiClient-CreateRequest-System-String,System-Collections-Generic-IEnumerable{System-String}-'></a>
### CreateRequest(url,urlSegments) `method` [#](#M-MarkSFrancis-Web-Fluent-ApiClient-CreateRequest-System-String,System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new API request

##### Returns

A fluent request builder

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The url to point the request to |
| urlSegments | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | Any sub-url path segments. These are escaped and then joined onto the end of the url, with a "/" between each one |

<a name='T-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1'></a>
## ApiJsonResponseMessage\`1 [#](#T-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models.Response

##### Summary

Represents an [ApiResponseMessage](#T-MarkSFrancis-Web-Models-Response-ApiResponseMessage 'MarkSFrancis.Web.Models.Response.ApiResponseMessage') with a JSON format body content

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of data in the JSON body |

<a name='M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-#ctor-System-Net-Http-HttpResponseMessage-'></a>
### #ctor(msg) `constructor` [#](#M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-#ctor-System-Net-Http-HttpResponseMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a [ApiJsonResponseMessage\`1](#T-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1') from a [HttpResponseMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpResponseMessage 'System.Net.Http.HttpResponseMessage')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| msg | [System.Net.Http.HttpResponseMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpResponseMessage 'System.Net.Http.HttpResponseMessage') |  |

<a name='P-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-BodyDeserialized'></a>
### BodyDeserialized `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-BodyDeserialized 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Load and deserialize the body to `T`

<a name='T-MarkSFrancis-Web-Models-Request-ApiRequestMessage'></a>
## ApiRequestMessage [#](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models.Request

##### Summary

Represents the core features of an API request

<a name='P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Content'></a>
### Content `property` [#](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Content 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The body content

<a name='P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-ContentType'></a>
### ContentType `property` [#](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-ContentType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The body content type

<a name='P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Headers'></a>
### Headers `property` [#](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Headers 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers to use in this request

<a name='P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Method'></a>
### Method `property` [#](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Method 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [HttpMethod](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpMethod 'System.Net.Http.HttpMethod') to use when sending this request

##### Remarks

HTTP verbs are case sensitive.

<a name='P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Url'></a>
### Url `property` [#](#P-MarkSFrancis-Web-Models-Request-ApiRequestMessage-Url 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The URL to send this request to

<a name='M-MarkSFrancis-Web-Models-Request-ApiRequestMessage-ToRequestMessage'></a>
### ToRequestMessage() `method` [#](#M-MarkSFrancis-Web-Models-Request-ApiRequestMessage-ToRequestMessage 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert this object to a [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage')

##### Returns



##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Web-Models-Response-ApiResponseMessage'></a>
## ApiResponseMessage [#](#T-MarkSFrancis-Web-Models-Response-ApiResponseMessage 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models.Response

##### Summary

Represents an API response

<a name='M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-#ctor-System-Net-Http-HttpResponseMessage-'></a>
### #ctor(message) `constructor` [#](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-#ctor-System-Net-Http-HttpResponseMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [ApiResponseMessage](#T-MarkSFrancis-Web-Models-Response-ApiResponseMessage 'MarkSFrancis.Web.Models.Response.ApiResponseMessage') from a [HttpResponseMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpResponseMessage 'System.Net.Http.HttpResponseMessage'), copying the relevant values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Net.Http.HttpResponseMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpResponseMessage 'System.Net.Http.HttpResponseMessage') | The message to create the response from |

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Body'></a>
### Body `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Body 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The body of the response

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Headers'></a>
### Headers `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Headers 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers contained within the response

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode'></a>
### IsSuccessStatusCode `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the status code is a sucess status code (200-299)

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode'></a>
### StatusCode `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The status code of the response message

<a name='M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfNotSuccessStatus'></a>
### ThrowIfNotSuccessStatus() `method` [#](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfNotSuccessStatus 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Throw an exception if [IsSuccessStatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.IsSuccessStatusCode') is false

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Collections-Generic-IEnumerable{System-Net-HttpStatusCode}-'></a>
### ThrowIfStatusCodeIsNot(successCodes) `method` [#](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Collections-Generic-IEnumerable{System-Net-HttpStatusCode}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Throw an exception if the [StatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.StatusCode') is not one of a range of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| successCodes | [System.Collections.Generic.IEnumerable{System.Net.HttpStatusCode}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Net.HttpStatusCode}') | The range of values to check |

<a name='M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Net-HttpStatusCode[]-'></a>
### ThrowIfStatusCodeIsNot(successCodes) `method` [#](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Net-HttpStatusCode[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Throw an exception if the [StatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.StatusCode') is not one of a range of values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| successCodes | [System.Net.HttpStatusCode[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.HttpStatusCode[] 'System.Net.HttpStatusCode[]') | The range of values to check |

<a name='T-MarkSFrancis-Web-Models-ContentType'></a>
## ContentType [#](#T-MarkSFrancis-Web-Models-ContentType 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models

##### Summary

MIME type helpers

<a name='F-MarkSFrancis-Web-Models-ContentType-Form'></a>
### Form `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Form 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Form content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Json'></a>
### Json `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Json 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

JSON content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text'></a>
### Text `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Plaintext content type

<a name='T-MarkSFrancis-Web-Fluent-FluentRequest'></a>
## FluentRequest [#](#T-MarkSFrancis-Web-Fluent-FluentRequest 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Fluent

##### Summary

A fluent web request builder to help manage all the optional properties presented by an [ApiRequestMessage](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage')

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeader-System-String,System-String-'></a>
### AppendHeader(key,value) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeader-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a specified header

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The key for the header to append to the current headers in the request |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value for the header to append to the current headers in the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}-'></a>
### AppendHeaders(headers) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a specified collection of headers

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| headers | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}}') | The headers to append to the current headers in the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-Net-Http-HttpMethod-'></a>
### Send(method) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-Net-Http-HttpMethod- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the request

##### Returns

The response from the API in plaintext format

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| method | [System.Net.Http.HttpMethod](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpMethod 'System.Net.Http.HttpMethod') | The HTTP method to use when sending the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-String-'></a>
### Send(method) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the request

##### Returns

The response from the API in plaintext format

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| method | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The HTTP method to use when sending the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-Net-Http-HttpMethod-'></a>
### SendWithJsonResponse\`\`1(method) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-Net-Http-HttpMethod- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the request with a JSON format response

##### Returns

The response from the API in a format ready for JSON deserialization

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| method | [System.Net.Http.HttpMethod](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpMethod 'System.Net.Http.HttpMethod') | The HTTP method to use when sending the request |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResponse | The format of the data to send |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-String-'></a>
### SendWithJsonResponse\`\`1(method) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the request with a JSON format response

##### Returns

The response from the API in a format ready for JSON deserialization

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| method | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The HTTP method to use when sending the request |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResponse | The format of the data to send |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-UseHeaders-System-Net-Http-Headers-HttpRequestHeaders-'></a>
### UseHeaders(headers) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseHeaders-System-Net-Http-Headers-HttpRequestHeaders- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified collection of headers

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| headers | [System.Net.Http.Headers.HttpRequestHeaders](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.Headers.HttpRequestHeaders 'System.Net.Http.Headers.HttpRequestHeaders') | The headers to send with the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-UseHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}-'></a>
### UseHeaders(headers) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified collection of headers

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| headers | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}}') | The headers to send with the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String,System-String[]-'></a>
### UseUrl(baseUrl,urlSegments) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String,System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the url to send the request to

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base url to send to, or the full url |
| urlSegments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The URL path segments to add to the base url. These segments are escaped, and then joined with "/" |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String,System-Collections-Generic-IEnumerable{System-String}-'></a>
### UseUrl(baseUrl,urlSegments) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String,System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the url to send the request to

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base url to send to, or the full url |
| urlSegments | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The URL path segments to add to the base url. These segments are escaped, and then joined with "/" |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithBody-System-String,System-String-'></a>
### WithBody(contentType,body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithBody-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified content type, with a specified body

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| contentType | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The type of content to use |
| body | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithJsonBody-System-Object-'></a>
### WithJsonBody(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithJsonBody-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a JSON format body content, with a specified body

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithPlainTextBody-System-String-'></a>
### WithPlainTextBody(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithPlainTextBody-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a plaintext format body content, with a specified body

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithQuery-System-String-'></a>
### WithQuery(queryString) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithQuery-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified query string for the URL. This will replace any existing query string

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| queryString | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The query string to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithQuery-System-Object-'></a>
### WithQuery(query) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithQuery-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified query object for the URL. This will replace any existing query string

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| query | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to convert and use as the query string |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithUrlFormBody-System-Object-'></a>
### WithUrlFormBody(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithUrlFormBody-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use an url-encoded form format body content, with a specified body

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The data to send as body content |

<a name='T-MarkSFrancis-Web-Services-HttpRequestService'></a>
## HttpRequestService [#](#T-MarkSFrancis-Web-Services-HttpRequestService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services

##### Summary

The api request engine that manages sending web requests

<a name='F-MarkSFrancis-Web-Services-HttpRequestService-HttpClient'></a>
### HttpClient `constants` [#](#F-MarkSFrancis-Web-Services-HttpRequestService-HttpClient 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') responsible for sending requests. The default timeout is 120 seconds

##### Remarks

One instance of HttpClient per application ()

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-MarkSFrancis-Web-Models-Request-ApiRequestMessage-'></a>
### SendAsync(request) `method` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-MarkSFrancis-Web-Models-Request-ApiRequestMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the [ApiRequestMessage](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage') over HTTP

##### Returns

The response from the foreign URL

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [MarkSFrancis.Web.Models.Request.ApiRequestMessage](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage') | The request to send |

<a name='T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService'></a>
## IHttpRequestService [#](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services.Interfaces

##### Summary

The core API request engine responsible for sending web requests

<a name='M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-MarkSFrancis-Web-Models-Request-ApiRequestMessage-'></a>
### SendAsync(request) `method` [#](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-MarkSFrancis-Web-Models-Request-ApiRequestMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the [ApiRequestMessage](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage') over HTTP

##### Returns

The response from the foreign URL

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [MarkSFrancis.Web.Models.Request.ApiRequestMessage](#T-MarkSFrancis-Web-Models-Request-ApiRequestMessage 'MarkSFrancis.Web.Models.Request.ApiRequestMessage') | The request to send |

<a name='T-MarkSFrancis-Web-Services-UrlBuilder'></a>
## UrlBuilder [#](#T-MarkSFrancis-Web-Services-UrlBuilder 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services

##### Summary

Helps to build URLs from query strings and URL path segments

<a name='M-MarkSFrancis-Web-Services-UrlBuilder-SetQueryString-System-String,System-String-'></a>
### SetQueryString(url,queryString) `method` [#](#M-MarkSFrancis-Web-Services-UrlBuilder-SetQueryString-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the query string of a given url to a specified value, replacing the existing query string

##### Returns

The url with the query string set to `queryString`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The url to set the query string of |
| queryString | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The query string to set |

<a name='M-MarkSFrancis-Web-Services-UrlBuilder-ToQueryString-System-Object-'></a>
### ToQueryString(query) `method` [#](#M-MarkSFrancis-Web-Services-UrlBuilder-ToQueryString-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert an [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') to a query string

##### Returns

A query string representation version of the properties of `query`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| query | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') to convert |

<a name='M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-String[]-'></a>
### ToUrl(baseUrl,pathSegments) `method` [#](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Join url path segments together, sanitising their values to URL segments, and joining them up with "/" inbetween each

##### Returns

The fully qualified URL with all the path segments escaped and appended

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL to append to (e.g http://www.contoso.com) |
| pathSegments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The URL segments to append to the base URL |

<a name='M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Boolean,System-String[]-'></a>
### ToUrl(baseUrl,sanitisePathSegments,pathSegments) `method` [#](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Boolean,System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Join url path segments together, sanitising their values to URL segments, and joining them up with "/" inbetween each

##### Returns

The fully qualified URL with all the path segments escaped and appended

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL to append to (e.g http://www.contoso.com) |
| sanitisePathSegments | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to sanitise path segments |
| pathSegments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The URL segments to append to the base URL |

<a name='M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Collections-Generic-IEnumerable{System-String}-'></a>
### ToUrl(baseUrl,pathSegments) `method` [#](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Join url path segments together, sanitising their values to URL segments, and joining them up with "/" inbetween each

##### Returns

The fully qualified URL with all the path segments escaped and appended

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL to append to (e.g http://www.contoso.com) |
| pathSegments | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The URL segments to append to the base URL |

<a name='M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Boolean,System-Collections-Generic-IEnumerable{System-String}-'></a>
### ToUrl(baseUrl,sanitisePathSegments,pathSegments) `method` [#](#M-MarkSFrancis-Web-Services-UrlBuilder-ToUrl-System-String,System-Boolean,System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Join url path segments together, optionally sanitising their values to URL segments, and joining them up with "/" inbetween each

##### Returns

The fully qualified URL with all the path segments escaped and appended

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL to append to (e.g http://www.contoso.com) |
| sanitisePathSegments | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to sanitise path segments |
| pathSegments | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The URL segments to append to the base URL |
