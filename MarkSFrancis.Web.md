<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ApiJsonResponseMessage\`1](#T-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1')
  - [#ctor(message)](#M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-#ctor-System-Net-Http-HttpResponseMessage- 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1.#ctor(System.Net.Http.HttpResponseMessage)')
  - [GetBodyAsync()](#M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-GetBodyAsync 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1.GetBodyAsync')
- [ApiResponseMessage](#T-MarkSFrancis-Web-Models-Response-ApiResponseMessage 'MarkSFrancis.Web.Models.Response.ApiResponseMessage')
  - [#ctor(message)](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-#ctor-System-Net-Http-HttpResponseMessage- 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.#ctor(System.Net.Http.HttpResponseMessage)')
  - [Headers](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Headers 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.Headers')
  - [IsSuccessStatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.IsSuccessStatusCode')
  - [Message](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Message 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.Message')
  - [StatusCode](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.StatusCode')
  - [GetBodyAsStringAsync()](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-GetBodyAsStringAsync 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.GetBodyAsStringAsync')
  - [ThrowIfNotSuccessStatus()](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfNotSuccessStatus 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.ThrowIfNotSuccessStatus')
  - [ThrowIfStatusCodeIsNot(successCodes)](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Collections-Generic-IEnumerable{System-Net-HttpStatusCode}- 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.ThrowIfStatusCodeIsNot(System.Collections.Generic.IEnumerable{System.Net.HttpStatusCode})')
  - [ThrowIfStatusCodeIsNot(successCodes)](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-ThrowIfStatusCodeIsNot-System-Net-HttpStatusCode[]- 'MarkSFrancis.Web.Models.Response.ApiResponseMessage.ThrowIfStatusCodeIsNot(System.Net.HttpStatusCode[])')
- [Application](#T-MarkSFrancis-Web-Models-ContentType-Application 'MarkSFrancis.Web.Models.ContentType.Application')
  - [Form](#F-MarkSFrancis-Web-Models-ContentType-Application-Form 'MarkSFrancis.Web.Models.ContentType.Application.Form')
  - [Javascript](#F-MarkSFrancis-Web-Models-ContentType-Application-Javascript 'MarkSFrancis.Web.Models.ContentType.Application.Javascript')
  - [Json](#F-MarkSFrancis-Web-Models-ContentType-Application-Json 'MarkSFrancis.Web.Models.ContentType.Application.Json')
  - [Octet](#F-MarkSFrancis-Web-Models-ContentType-Application-Octet 'MarkSFrancis.Web.Models.ContentType.Application.Octet')
  - [Pdf](#F-MarkSFrancis-Web-Models-ContentType-Application-Pdf 'MarkSFrancis.Web.Models.ContentType.Application.Pdf')
  - [Rtf](#F-MarkSFrancis-Web-Models-ContentType-Application-Rtf 'MarkSFrancis.Web.Models.ContentType.Application.Rtf')
  - [Soap](#F-MarkSFrancis-Web-Models-ContentType-Application-Soap 'MarkSFrancis.Web.Models.ContentType.Application.Soap')
  - [Zip](#F-MarkSFrancis-Web-Models-ContentType-Application-Zip 'MarkSFrancis.Web.Models.ContentType.Application.Zip')
- [ContentType](#T-MarkSFrancis-Web-Models-ContentType 'MarkSFrancis.Web.Models.ContentType')
- [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')
  - [Request](#P-MarkSFrancis-Web-Fluent-FluentRequest-Request 'MarkSFrancis.Web.Fluent.FluentRequest.Request')
  - [AppendHeader(key,value)](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeader-System-String,System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.AppendHeader(System.String,System.String)')
  - [AppendHeaders(headers)](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Net-Http-Headers-HttpRequestHeaders- 'MarkSFrancis.Web.Fluent.FluentRequest.AppendHeaders(System.Net.Http.Headers.HttpRequestHeaders)')
  - [AppendHeaders(headers)](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{System-String,System-String}}- 'MarkSFrancis.Web.Fluent.FluentRequest.AppendHeaders(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}})')
  - [Send(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-Net-Http-HttpMethod- 'MarkSFrancis.Web.Fluent.FluentRequest.Send(System.Net.Http.HttpMethod)')
  - [Send(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-Send-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.Send(System.String)')
  - [SendWithJsonResponse\`\`1(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-Net-Http-HttpMethod- 'MarkSFrancis.Web.Fluent.FluentRequest.SendWithJsonResponse``1(System.Net.Http.HttpMethod)')
  - [SendWithJsonResponse\`\`1(method)](#M-MarkSFrancis-Web-Fluent-FluentRequest-SendWithJsonResponse``1-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.SendWithJsonResponse``1(System.String)')
  - [UseUrl(builder)](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-Action{MarkSFrancis-Web-Fluent-FluentRequestUrl}- 'MarkSFrancis.Web.Fluent.FluentRequest.UseUrl(System.Action{MarkSFrancis.Web.Fluent.FluentRequestUrl})')
  - [UseUrl(url)](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String- 'MarkSFrancis.Web.Fluent.FluentRequest.UseUrl(System.String)')
  - [WithBody()](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithBody 'MarkSFrancis.Web.Fluent.FluentRequest.WithBody')
- [FluentRequestBody](#T-MarkSFrancis-Web-Fluent-FluentRequestBody 'MarkSFrancis.Web.Fluent.FluentRequestBody')
  - [Custom(body)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-Net-Http-HttpContent- 'MarkSFrancis.Web.Fluent.FluentRequestBody.Custom(System.Net.Http.HttpContent)')
  - [Custom(contentType,body)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-String,System-String- 'MarkSFrancis.Web.Fluent.FluentRequestBody.Custom(System.String,System.String)')
  - [Custom(contentType,body,encoding)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-String,System-String,System-Text-Encoding- 'MarkSFrancis.Web.Fluent.FluentRequestBody.Custom(System.String,System.String,System.Text.Encoding)')
  - [Form(body)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Form-System-Object- 'MarkSFrancis.Web.Fluent.FluentRequestBody.Form(System.Object)')
  - [Form(body,encoding)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Form-System-Object,System-Text-Encoding- 'MarkSFrancis.Web.Fluent.FluentRequestBody.Form(System.Object,System.Text.Encoding)')
  - [Json(body)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Json-System-Object- 'MarkSFrancis.Web.Fluent.FluentRequestBody.Json(System.Object)')
  - [PlainText(body)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-PlainText-System-String- 'MarkSFrancis.Web.Fluent.FluentRequestBody.PlainText(System.String)')
  - [PlainText(body,encoding)](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-PlainText-System-String,System-Text-Encoding- 'MarkSFrancis.Web.Fluent.FluentRequestBody.PlainText(System.String,System.Text.Encoding)')
- [FluentRequestUrl](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'MarkSFrancis.Web.Fluent.FluentRequestUrl')
  - [Base(url)](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Base-System-String- 'MarkSFrancis.Web.Fluent.FluentRequestUrl.Base(System.String)')
  - [Build()](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Build 'MarkSFrancis.Web.Fluent.FluentRequestUrl.Build')
  - [Path(sanitiseSegments,pathSegments)](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Path-System-Boolean,System-String[]- 'MarkSFrancis.Web.Fluent.FluentRequestUrl.Path(System.Boolean,System.String[])')
  - [Path(sanitiseSegments,pathSegments)](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Path-System-Boolean,System-Collections-Generic-IEnumerable{System-String}- 'MarkSFrancis.Web.Fluent.FluentRequestUrl.Path(System.Boolean,System.Collections.Generic.IEnumerable{System.String})')
  - [Query(query)](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Query-System-String- 'MarkSFrancis.Web.Fluent.FluentRequestUrl.Query(System.String)')
  - [Query(query)](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Query-System-Object- 'MarkSFrancis.Web.Fluent.FluentRequestUrl.Query(System.Object)')
- [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService')
  - [#ctor()](#M-MarkSFrancis-Web-Services-HttpRequestService-#ctor 'MarkSFrancis.Web.Services.HttpRequestService.#ctor')
  - [#ctor(httpClient)](#M-MarkSFrancis-Web-Services-HttpRequestService-#ctor-System-Net-Http-HttpClient- 'MarkSFrancis.Web.Services.HttpRequestService.#ctor(System.Net.Http.HttpClient)')
  - [#ctor(options)](#M-MarkSFrancis-Web-Services-HttpRequestService-#ctor-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions- 'MarkSFrancis.Web.Services.HttpRequestService.#ctor(MarkSFrancis.Web.Services.Interfaces.IHttpRequestServiceOptions)')
  - [HttpClient](#P-MarkSFrancis-Web-Services-HttpRequestService-HttpClient 'MarkSFrancis.Web.Services.HttpRequestService.HttpClient')
  - [CreateRequest()](#M-MarkSFrancis-Web-Services-HttpRequestService-CreateRequest 'MarkSFrancis.Web.Services.HttpRequestService.CreateRequest')
  - [SendAsync(request)](#M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage- 'MarkSFrancis.Web.Services.HttpRequestService.SendAsync(System.Net.Http.HttpRequestMessage)')
  - [SendAsync(request,httpClient)](#M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage,System-Net-Http-HttpClient- 'MarkSFrancis.Web.Services.HttpRequestService.SendAsync(System.Net.Http.HttpRequestMessage,System.Net.Http.HttpClient)')
- [HttpRequestServiceOptions](#T-MarkSFrancis-Web-Services-HttpRequestServiceOptions 'MarkSFrancis.Web.Services.HttpRequestServiceOptions')
  - [HttpClient](#P-MarkSFrancis-Web-Services-HttpRequestServiceOptions-HttpClient 'MarkSFrancis.Web.Services.HttpRequestServiceOptions.HttpClient')
  - [SetDefaultHttpClient(client)](#M-MarkSFrancis-Web-Services-HttpRequestServiceOptions-SetDefaultHttpClient-System-Net-Http-HttpClient- 'MarkSFrancis.Web.Services.HttpRequestServiceOptions.SetDefaultHttpClient(System.Net.Http.HttpClient)')
- [IHttpRequestService](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService')
  - [HttpClient](#P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-HttpClient 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService.HttpClient')
  - [CreateRequest()](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-CreateRequest 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService.CreateRequest')
  - [SendAsync(request)](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage- 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService.SendAsync(System.Net.Http.HttpRequestMessage)')
  - [SendAsync(request,httpClient)](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage,System-Net-Http-HttpClient- 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService.SendAsync(System.Net.Http.HttpRequestMessage,System.Net.Http.HttpClient)')
- [IHttpRequestServiceOptions](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestServiceOptions')
  - [HttpClient](#P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-HttpClient 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestServiceOptions.HttpClient')
  - [SetDefaultHttpClient(client)](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-SetDefaultHttpClient-System-Net-Http-HttpClient- 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestServiceOptions.SetDefaultHttpClient(System.Net.Http.HttpClient)')
- [Image](#T-MarkSFrancis-Web-Models-ContentType-Image 'MarkSFrancis.Web.Models.ContentType.Image')
  - [Bmp](#F-MarkSFrancis-Web-Models-ContentType-Image-Bmp 'MarkSFrancis.Web.Models.ContentType.Image.Bmp')
  - [Gif](#F-MarkSFrancis-Web-Models-ContentType-Image-Gif 'MarkSFrancis.Web.Models.ContentType.Image.Gif')
  - [Icon](#F-MarkSFrancis-Web-Models-ContentType-Image-Icon 'MarkSFrancis.Web.Models.ContentType.Image.Icon')
  - [Jpeg](#F-MarkSFrancis-Web-Models-ContentType-Image-Jpeg 'MarkSFrancis.Web.Models.ContentType.Image.Jpeg')
  - [Png](#F-MarkSFrancis-Web-Models-ContentType-Image-Png 'MarkSFrancis.Web.Models.ContentType.Image.Png')
  - [Tiff](#F-MarkSFrancis-Web-Models-ContentType-Image-Tiff 'MarkSFrancis.Web.Models.ContentType.Image.Tiff')
- [Text](#T-MarkSFrancis-Web-Models-ContentType-Text 'MarkSFrancis.Web.Models.ContentType.Text')
  - [Calendar](#F-MarkSFrancis-Web-Models-ContentType-Text-Calendar 'MarkSFrancis.Web.Models.ContentType.Text.Calendar')
  - [Css](#F-MarkSFrancis-Web-Models-ContentType-Text-Css 'MarkSFrancis.Web.Models.ContentType.Text.Css')
  - [Csv](#F-MarkSFrancis-Web-Models-ContentType-Text-Csv 'MarkSFrancis.Web.Models.ContentType.Text.Csv')
  - [Html](#F-MarkSFrancis-Web-Models-ContentType-Text-Html 'MarkSFrancis.Web.Models.ContentType.Text.Html')
  - [Plain](#F-MarkSFrancis-Web-Models-ContentType-Text-Plain 'MarkSFrancis.Web.Models.ContentType.Text.Plain')
  - [RichText](#F-MarkSFrancis-Web-Models-ContentType-Text-RichText 'MarkSFrancis.Web.Models.ContentType.Text.RichText')
  - [Xml](#F-MarkSFrancis-Web-Models-ContentType-Text-Xml 'MarkSFrancis.Web.Models.ContentType.Text.Xml')
- [UrlSerializer](#T-MarkSFrancis-Web-Services-UrlSerializer 'MarkSFrancis.Web.Services.UrlSerializer')
  - [ToQueryString(query)](#M-MarkSFrancis-Web-Services-UrlSerializer-ToQueryString-System-Object- 'MarkSFrancis.Web.Services.UrlSerializer.ToQueryString(System.Object)')
  - [ToUrl(sanitisePathSegments,pathSegments)](#M-MarkSFrancis-Web-Services-UrlSerializer-ToUrl-System-Collections-Generic-IEnumerable{System-String},System-Boolean- 'MarkSFrancis.Web.Services.UrlSerializer.ToUrl(System.Collections.Generic.IEnumerable{System.String},System.Boolean)')

<a name='assembly'></a>
# MarkSFrancis.Web [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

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
### #ctor(message) `constructor` [#](#M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-#ctor-System-Net-Http-HttpResponseMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a [ApiJsonResponseMessage\`1](#T-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1 'MarkSFrancis.Web.Models.Response.ApiJsonResponseMessage`1') from a [HttpResponseMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpResponseMessage 'System.Net.Http.HttpResponseMessage')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Net.Http.HttpResponseMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpResponseMessage 'System.Net.Http.HttpResponseMessage') | The message to create the response from |

<a name='M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-GetBodyAsync'></a>
### GetBodyAsync() `method` [#](#M-MarkSFrancis-Web-Models-Response-ApiJsonResponseMessage`1-GetBodyAsync 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Load and deserialize the body to `T`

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

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Headers'></a>
### Headers `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Headers 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The headers contained within the response

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode'></a>
### IsSuccessStatusCode `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-IsSuccessStatusCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the status code is a sucess status code (200-299)

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Message'></a>
### Message `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-Message 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The HTTP response message

<a name='P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode'></a>
### StatusCode `property` [#](#P-MarkSFrancis-Web-Models-Response-ApiResponseMessage-StatusCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The status code of the response message

<a name='M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-GetBodyAsStringAsync'></a>
### GetBodyAsStringAsync() `method` [#](#M-MarkSFrancis-Web-Models-Response-ApiResponseMessage-GetBodyAsStringAsync 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the body of the response asyncronously

##### Parameters

This method has no parameters.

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

<a name='T-MarkSFrancis-Web-Models-ContentType-Application'></a>
## Application [#](#T-MarkSFrancis-Web-Models-ContentType-Application 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models.ContentType

##### Summary

Specifies the kind of application data

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Form'></a>
### Form `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Form 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Form content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Javascript'></a>
### Javascript `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Javascript 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Javascript content type (not JSON - for JSON see [Json](#F-MarkSFrancis-Web-Models-ContentType-Application-Json 'MarkSFrancis.Web.Models.ContentType.Application.Json')

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Json'></a>
### Json `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Json 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

JSON content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Octet'></a>
### Octet `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Octet 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Binary data content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Pdf'></a>
### Pdf `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Pdf 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

PDF content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Rtf'></a>
### Rtf `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Rtf 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Rich text format content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Soap'></a>
### Soap `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Soap 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

SOAP document (XML) content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Application-Zip'></a>
### Zip `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Application-Zip 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

ZIP compressed content type

<a name='T-MarkSFrancis-Web-Models-ContentType'></a>
## ContentType [#](#T-MarkSFrancis-Web-Models-ContentType 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models

##### Summary

MIME type helpers

<a name='T-MarkSFrancis-Web-Fluent-FluentRequest'></a>
## FluentRequest [#](#T-MarkSFrancis-Web-Fluent-FluentRequest 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Fluent

##### Summary

A fluent web request builder to help create a [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage')

<a name='P-MarkSFrancis-Web-Fluent-FluentRequest-Request'></a>
### Request `property` [#](#P-MarkSFrancis-Web-Fluent-FluentRequest-Request 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') being built by this fluent request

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

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Net-Http-Headers-HttpRequestHeaders-'></a>
### AppendHeaders(headers) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-AppendHeaders-System-Net-Http-Headers-HttpRequestHeaders- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a specified collection of headers

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| headers | [System.Net.Http.Headers.HttpRequestHeaders](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.Headers.HttpRequestHeaders 'System.Net.Http.Headers.HttpRequestHeaders') | The headers to append to the current headers in the request |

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

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-Action{MarkSFrancis-Web-Fluent-FluentRequestUrl}-'></a>
### UseUrl(builder) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-Action{MarkSFrancis-Web-Fluent-FluentRequestUrl}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the url to send the request to

##### Returns

A fluent request url builder

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| builder | [System.Action{MarkSFrancis.Web.Fluent.FluentRequestUrl}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{MarkSFrancis.Web.Fluent.FluentRequestUrl}') | The method to use to build the url |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String-'></a>
### UseUrl(url) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-UseUrl-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the url to send the request to

##### Returns

This [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The url to send the request to |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequest-WithBody'></a>
### WithBody() `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequest-WithBody 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified body for the request

##### Returns

A fluent request body builder

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Web-Fluent-FluentRequestBody'></a>
## FluentRequestBody [#](#T-MarkSFrancis-Web-Fluent-FluentRequestBody 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Fluent

##### Summary

A fluent request body builder to help with fluent web requests

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-Net-Http-HttpContent-'></a>
### Custom(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-Net-Http-HttpContent- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified content type, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.Net.Http.HttpContent](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpContent 'System.Net.Http.HttpContent') | The body of the request |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-String,System-String-'></a>
### Custom(contentType,body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified content type, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| contentType | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The MIME type of content to use. Use [ContentType](#T-MarkSFrancis-Web-Models-ContentType 'MarkSFrancis.Web.Models.ContentType') for a collection of helpers |
| body | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-String,System-String,System-Text-Encoding-'></a>
### Custom(contentType,body,encoding) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Custom-System-String,System-String,System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a specified content type, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| contentType | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The MIME type of content to use. Use [ContentType](#T-MarkSFrancis-Web-Models-ContentType 'MarkSFrancis.Web.Models.ContentType') for a collection of helpers |
| body | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to send as body content |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The text encoding to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-Form-System-Object-'></a>
### Form(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Form-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use an url-encoded form format body content, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-Form-System-Object,System-Text-Encoding-'></a>
### Form(body,encoding) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Form-System-Object,System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use an url-encoded form format body content, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The data to send as body content |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The text encoding to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-Json-System-Object-'></a>
### Json(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-Json-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a JSON format body content, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-PlainText-System-String-'></a>
### PlainText(body) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-PlainText-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a plaintext format body content, with a specified body with UTF-8 encoding

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to send as body content |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestBody-PlainText-System-String,System-Text-Encoding-'></a>
### PlainText(body,encoding) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestBody-PlainText-System-String,System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a plaintext format body content, with a specified body

##### Returns

The source [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| body | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to send as body content |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The text encoding to use |

<a name='T-MarkSFrancis-Web-Fluent-FluentRequestUrl'></a>
## FluentRequestUrl [#](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Fluent

##### Summary

A fluent request url builder to help with fluent web requests

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Base-System-String-'></a>
### Base(url) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Base-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a base url for the request

##### Returns

This [FluentRequestUrl](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'MarkSFrancis.Web.Fluent.FluentRequestUrl')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The url to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Build'></a>
### Build() `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Build 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Build the url together, and return to the [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Returns

The underlying [FluentRequest](#T-MarkSFrancis-Web-Fluent-FluentRequest 'MarkSFrancis.Web.Fluent.FluentRequest')

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Path-System-Boolean,System-String[]-'></a>
### Path(sanitiseSegments,pathSegments) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Path-System-Boolean,System-String[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a relative path for the request (does not replace any existing base url)

##### Returns

This [FluentRequestUrl](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'MarkSFrancis.Web.Fluent.FluentRequestUrl')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sanitiseSegments | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to Uri sanitise each of the path segments |
| pathSegments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The path segments to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Path-System-Boolean,System-Collections-Generic-IEnumerable{System-String}-'></a>
### Path(sanitiseSegments,pathSegments) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Path-System-Boolean,System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a relative path for the request (does not replace any existing base url)

##### Returns

This [FluentRequestUrl](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'MarkSFrancis.Web.Fluent.FluentRequestUrl')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sanitiseSegments | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to Uri sanitise each of the path segments |
| pathSegments | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The path segments to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Query-System-String-'></a>
### Query(query) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Query-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a query string for the request

##### Returns

This [FluentRequestUrl](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'MarkSFrancis.Web.Fluent.FluentRequestUrl')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| query | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The query string to use |

<a name='M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Query-System-Object-'></a>
### Query(query) `method` [#](#M-MarkSFrancis-Web-Fluent-FluentRequestUrl-Query-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use a query string for the request

##### Returns

This [FluentRequestUrl](#T-MarkSFrancis-Web-Fluent-FluentRequestUrl 'MarkSFrancis.Web.Fluent.FluentRequestUrl')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| query | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to convert and use as the query string |

<a name='T-MarkSFrancis-Web-Services-HttpRequestService'></a>
## HttpRequestService [#](#T-MarkSFrancis-Web-Services-HttpRequestService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services

##### Summary

The api request engine that manages sending web requests

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService') with a new, default [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient')

##### Parameters

This constructor has no parameters.

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-#ctor-System-Net-Http-HttpClient-'></a>
### #ctor(httpClient) `constructor` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-#ctor-System-Net-Http-HttpClient- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService') with a given [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpClient | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') |  |

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-#ctor-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-'></a>
### #ctor(options) `constructor` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-#ctor-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService') from given options

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [MarkSFrancis.Web.Services.Interfaces.IHttpRequestServiceOptions](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestServiceOptions') |  |

<a name='P-MarkSFrancis-Web-Services-HttpRequestService-HttpClient'></a>
### HttpClient `property` [#](#P-MarkSFrancis-Web-Services-HttpRequestService-HttpClient 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') responsible for sending requests

##### Remarks

One instance of HttpClient per application ()

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-CreateRequest'></a>
### CreateRequest() `method` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-CreateRequest 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new fluent HTTP request

##### Returns

A new fluent HTTP request

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage-'></a>
### SendAsync(request) `method` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') over HTTP

##### Returns

The response from the foreign URL

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [System.Net.Http.HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') | The request to send |

<a name='M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage,System-Net-Http-HttpClient-'></a>
### SendAsync(request,httpClient) `method` [#](#M-MarkSFrancis-Web-Services-HttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage,System-Net-Http-HttpClient- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') over HTTP, with a non-default [HttpClient](#P-MarkSFrancis-Web-Services-HttpRequestService-HttpClient 'MarkSFrancis.Web.Services.HttpRequestService.HttpClient')

##### Returns

The response from the foreign URL

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [System.Net.Http.HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') | The request to send |
| httpClient | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | The HTTP Client to use for the request |

<a name='T-MarkSFrancis-Web-Services-HttpRequestServiceOptions'></a>
## HttpRequestServiceOptions [#](#T-MarkSFrancis-Web-Services-HttpRequestServiceOptions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services

##### Summary

Options for the [HttpRequestService](#T-MarkSFrancis-Web-Services-HttpRequestService 'MarkSFrancis.Web.Services.HttpRequestService'), used for dependancy injection

<a name='P-MarkSFrancis-Web-Services-HttpRequestServiceOptions-HttpClient'></a>
### HttpClient `property` [#](#P-MarkSFrancis-Web-Services-HttpRequestServiceOptions-HttpClient 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') to use when formulating requests

<a name='M-MarkSFrancis-Web-Services-HttpRequestServiceOptions-SetDefaultHttpClient-System-Net-Http-HttpClient-'></a>
### SetDefaultHttpClient(client) `method` [#](#M-MarkSFrancis-Web-Services-HttpRequestServiceOptions-SetDefaultHttpClient-System-Net-Http-HttpClient- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the default [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | The client to use |

<a name='T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService'></a>
## IHttpRequestService [#](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services.Interfaces

##### Summary

The core API request engine responsible for sending web requests

<a name='P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-HttpClient'></a>
### HttpClient `property` [#](#P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-HttpClient 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') responsible for sending requests

##### Remarks

One instance of HttpClient per application ()

<a name='M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-CreateRequest'></a>
### CreateRequest() `method` [#](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-CreateRequest 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new fluent HTTP request

##### Returns

A new fluent HTTP request

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage-'></a>
### SendAsync(request) `method` [#](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') over HTTP

##### Returns

The response from the foreign URL

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [System.Net.Http.HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') | The request to send |

<a name='M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage,System-Net-Http-HttpClient-'></a>
### SendAsync(request,httpClient) `method` [#](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-SendAsync-System-Net-Http-HttpRequestMessage,System-Net-Http-HttpClient- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Send the [HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') over HTTP, with a non-default [HttpClient](#P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService-HttpClient 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService.HttpClient')

##### Returns

The response from the foreign URL

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [System.Net.Http.HttpRequestMessage](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpRequestMessage 'System.Net.Http.HttpRequestMessage') | The request to send |
| httpClient | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | The HTTP Client to use for the request |

<a name='T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions'></a>
## IHttpRequestServiceOptions [#](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services.Interfaces

##### Summary

Options for the [IHttpRequestService](#T-MarkSFrancis-Web-Services-Interfaces-IHttpRequestService 'MarkSFrancis.Web.Services.Interfaces.IHttpRequestService'), used for dependancy injection

<a name='P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-HttpClient'></a>
### HttpClient `property` [#](#P-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-HttpClient 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') to use when formulating requests

<a name='M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-SetDefaultHttpClient-System-Net-Http-HttpClient-'></a>
### SetDefaultHttpClient(client) `method` [#](#M-MarkSFrancis-Web-Services-Interfaces-IHttpRequestServiceOptions-SetDefaultHttpClient-System-Net-Http-HttpClient- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set the default [HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | The client to use |

<a name='T-MarkSFrancis-Web-Models-ContentType-Image'></a>
## Image [#](#T-MarkSFrancis-Web-Models-ContentType-Image 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models.ContentType

##### Summary

Specifies a type of image data

<a name='F-MarkSFrancis-Web-Models-ContentType-Image-Bmp'></a>
### Bmp `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Image-Bmp 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Bitmap image content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Image-Gif'></a>
### Gif `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Image-Gif 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

GIF content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Image-Icon'></a>
### Icon `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Image-Icon 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Icon (.ico) content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Image-Jpeg'></a>
### Jpeg `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Image-Jpeg 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

JPEG content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Image-Png'></a>
### Png `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Image-Png 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

PNG image content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Image-Tiff'></a>
### Tiff `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Image-Tiff 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

TIFF content type

<a name='T-MarkSFrancis-Web-Models-ContentType-Text'></a>
## Text [#](#T-MarkSFrancis-Web-Models-ContentType-Text 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Models.ContentType

##### Summary

Specifies a type of text data

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-Calendar'></a>
### Calendar `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-Calendar 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

iCalendar content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-Css'></a>
### Css `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-Css 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

CSS content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-Csv'></a>
### Csv `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-Csv 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

CSV content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-Html'></a>
### Html `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-Html 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

HTML content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-Plain'></a>
### Plain `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-Plain 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Plain text content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-RichText'></a>
### RichText `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-RichText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Rich text content type

<a name='F-MarkSFrancis-Web-Models-ContentType-Text-Xml'></a>
### Xml `constants` [#](#F-MarkSFrancis-Web-Models-ContentType-Text-Xml 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

XML content type

<a name='T-MarkSFrancis-Web-Services-UrlSerializer'></a>
## UrlSerializer [#](#T-MarkSFrancis-Web-Services-UrlSerializer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Web.Services

##### Summary

Helps to build URLs from query strings and URL path segments

<a name='M-MarkSFrancis-Web-Services-UrlSerializer-ToQueryString-System-Object-'></a>
### ToQueryString(query) `method` [#](#M-MarkSFrancis-Web-Services-UrlSerializer-ToQueryString-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert an [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') to a query string

##### Returns

A query string representation version of the properties of `query`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| query | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') to convert |

<a name='M-MarkSFrancis-Web-Services-UrlSerializer-ToUrl-System-Collections-Generic-IEnumerable{System-String},System-Boolean-'></a>
### ToUrl(sanitisePathSegments,pathSegments) `method` [#](#M-MarkSFrancis-Web-Services-UrlSerializer-ToUrl-System-Collections-Generic-IEnumerable{System-String},System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Join url path segments together, optionally sanitising their values to URL segments, and joining them up with "/" inbetween each

##### Returns

The fully qualified URL with all the path segments escaped and appended

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sanitisePathSegments | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | Whether to sanitise path segments |
| pathSegments | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | The URL segments to append to the base URL |
