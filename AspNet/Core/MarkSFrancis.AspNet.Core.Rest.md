<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ETagService](#T-MarkSFrancis-AspNet-Core-Rest-Services-ETagService 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService')
  - [#ctor(actionContext)](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-#ctor-Microsoft-AspNetCore-Mvc-Infrastructure-IActionContextAccessor- 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.#ctor(Microsoft.AspNetCore.Mvc.Infrastructure.IActionContextAccessor)')
  - [ETagHeaderKey](#F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-ETagHeaderKey 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.ETagHeaderKey')
  - [IfMatchKey](#F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-IfMatchKey 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.IfMatchKey')
  - [IfNoneMatchKey](#F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-IfNoneMatchKey 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.IfNoneMatchKey')
  - [AddETagToResponse(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-AddETagToResponse-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.AddETagToResponse(MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel)')
  - [CheckIfMatch(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CheckIfMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.CheckIfMatch(MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel)')
  - [CheckIfNoneMatch(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CheckIfNoneMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.CheckIfNoneMatch(MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel)')
  - [CreateDoNotMatchResponse()](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CreateDoNotMatchResponse 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.CreateDoNotMatchResponse')
  - [CreateMatchResponse()](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CreateMatchResponse 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService.CreateMatchResponse')
- [IETagService](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService')
  - [AddETagToResponse(resource)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-AddETagToResponse-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService.AddETagToResponse(MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel)')
  - [CheckIfMatch(resource)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CheckIfMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService.CheckIfMatch(MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel)')
  - [CheckIfNoneMatch(resource)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CheckIfNoneMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService.CheckIfNoneMatch(MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel)')
  - [CreateDoNotMatchResponse()](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CreateDoNotMatchResponse 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService.CreateDoNotMatchResponse')
  - [CreateMatchResponse()](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CreateMatchResponse 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService.CreateMatchResponse')
- [IHateoasDtoModel\`1](#T-MarkSFrancis-AspNet-Core-Rest-Models-IHateoasDtoModel`1 'MarkSFrancis.AspNet.Core.Rest.Models.IHateoasDtoModel`1')
  - [Links](#P-MarkSFrancis-AspNet-Core-Rest-Models-IHateoasDtoModel`1-Links 'MarkSFrancis.AspNet.Core.Rest.Models.IHateoasDtoModel`1.Links')
- [ILinksDtoModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-ILinksDtoModel 'MarkSFrancis.AspNet.Core.Rest.Models.ILinksDtoModel')
  - [Self](#P-MarkSFrancis-AspNet-Core-Rest-Models-ILinksDtoModel-Self 'MarkSFrancis.AspNet.Core.Rest.Models.ILinksDtoModel.Self')
- [IReadonlyResourceMapService\`3](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IReadonlyResourceMapService`3')
  - [MapToDto(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3-MapToDto-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IReadonlyResourceMapService`3.MapToDto(`0)')
  - [MapToDto(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3-MapToDto-System-Collections-Generic-IEnumerable{`0}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IReadonlyResourceMapService`3.MapToDto(System.Collections.Generic.IEnumerable{`0})')
- [IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel')
  - [RowVersion](#P-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-RowVersion 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel.RowVersion')
- [IResourceMapService\`4](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IResourceMapService`4')
  - [MapToData(dto)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4-MapToData-`1- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IResourceMapService`4.MapToData(`1)')
  - [PatchToData(patch,data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4-PatchToData-`3,`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IResourceMapService`4.PatchToData(`3,`0)')
- [IRestControllerHelperService\`4](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4')
  - [Mapper](#P-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-Mapper 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.Mapper')
  - [CreateData(dto,createDbEntry)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-CreateData-`1,System-Func{`0,System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.CreateData(`1,System.Func{`0,System.Threading.Tasks.Task})')
  - [DeleteData(dataCollection,deleteDbEntries)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-DeleteData-System-Collections-Generic-IEnumerable{`0},System-Func{System-Collections-Generic-IEnumerable{`0},System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.DeleteData(System.Collections.Generic.IEnumerable{`0},System.Func{System.Collections.Generic.IEnumerable{`0},System.Threading.Tasks.Task})')
  - [DeleteData(data,deleteDbEntry)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-DeleteData-`0,System-Func{`0,System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.DeleteData(`0,System.Func{`0,System.Threading.Tasks.Task})')
  - [NotFound(resourceTypeFriendlyName,resourceIdentifier)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-NotFound-System-String,System-String- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.NotFound(System.String,System.String)')
  - [RetrievedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.RetrievedData(System.Collections.Generic.IEnumerable{`0})')
  - [RetrievedData(data,resourceTypeFriendlyName,resourceId)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-RetrievedData-`0,System-String,System-String- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.RetrievedData(`0,System.String,System.String)')
  - [UpdateData(patch,data,resourceTypeFriendlyName,resourceId,updateDbEntry)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-UpdateData-`3,`0,System-String,System-String,System-Func{`0,System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestControllerHelperService`4.UpdateData(`3,`0,System.String,System.String,System.Func{`0,System.Threading.Tasks.Task})')
- [IRestRequestService\`1](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService`1')
  - [ShouldDelete(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldDelete-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService`1.ShouldDelete(`0)')
  - [ShouldGetSingle(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldGetSingle-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService`1.ShouldGetSingle(`0)')
  - [ShouldUpdate(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldUpdate-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService`1.ShouldUpdate(`0)')
- [IRestResponseService\`3](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3')
  - [CreatedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-CreatedData-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.CreatedData(`0)')
  - [DataHasChanged()](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DataHasChanged 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.DataHasChanged')
  - [DataHasNotChanged()](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DataHasNotChanged 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.DataHasNotChanged')
  - [DeletedData()](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DeletedData 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.DeletedData')
  - [NotFound(resourceTypeFriendlyName,resourceIdentifier)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-NotFound-System-String,System-String- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.NotFound(System.String,System.String)')
  - [RetrievedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.RetrievedData(System.Collections.Generic.IEnumerable{`0})')
  - [RetrievedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-RetrievedData-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.RetrievedData(`0)')
  - [UpdatedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-UpdatedData-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService`3.UpdatedData(`0)')
- [RestControllerHelperService\`4](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4')
  - [#ctor(mapper,restRequestService,restResponseService)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService{`0,`1,`2,`3},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService{`0},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService{`0,`1,`2}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.#ctor(MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IResourceMapService{`0,`1,`2,`3},MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService{`0},MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService{`0,`1,`2})')
  - [Mapper](#P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-Mapper 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.Mapper')
  - [RestRequestService](#P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RestRequestService 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.RestRequestService')
  - [RestResponseService](#P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RestResponseService 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.RestResponseService')
  - [CreateData(dto,createDbEntry)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-CreateData-`1,System-Func{`0,System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.CreateData(`1,System.Func{`0,System.Threading.Tasks.Task})')
  - [DeleteData(dataCollection,deleteDbEntries)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-DeleteData-System-Collections-Generic-IEnumerable{`0},System-Func{System-Collections-Generic-IEnumerable{`0},System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.DeleteData(System.Collections.Generic.IEnumerable{`0},System.Func{System.Collections.Generic.IEnumerable{`0},System.Threading.Tasks.Task})')
  - [DeleteData(data,deleteDbEntry)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-DeleteData-`0,System-Func{`0,System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.DeleteData(`0,System.Func{`0,System.Threading.Tasks.Task})')
  - [NotFound(resourceTypeFriendlyName,resourceIdentifier)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-NotFound-System-String,System-String- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.NotFound(System.String,System.String)')
  - [RetrievedData(data,resourceTypeFriendlyName,resourceId)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RetrievedData-`0,System-String,System-String- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.RetrievedData(`0,System.String,System.String)')
  - [RetrievedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.RetrievedData(System.Collections.Generic.IEnumerable{`0})')
  - [UpdateData(patch,data,resourceTypeFriendlyName,resourceId,updateDbEntry)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-UpdateData-`3,`0,System-String,System-String,System-Func{`0,System-Threading-Tasks-Task}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4.UpdateData(`3,`0,System.String,System.String,System.Func{`0,System.Threading.Tasks.Task})')
- [RestRequestService\`1](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1')
  - [#ctor(eTagService)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService- 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1.#ctor(MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService)')
  - [eTagService](#F-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-eTagService 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1.eTagService')
  - [ShouldDelete(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldDelete-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1.ShouldDelete(`0)')
  - [ShouldGetSingle(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldGetSingle-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1.ShouldGetSingle(`0)')
  - [ShouldUpdate(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldUpdate-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1.ShouldUpdate(`0)')
- [RestResponseService\`3](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3')
  - [#ctor(mapper,eTagService)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService{`0,`1,`2},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService- 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.#ctor(MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IReadonlyResourceMapService{`0,`1,`2},MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService)')
  - [CreatedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-CreatedData-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.CreatedData(`0)')
  - [DataHasChanged()](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DataHasChanged 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.DataHasChanged')
  - [DataHasNotChanged()](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DataHasNotChanged 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.DataHasNotChanged')
  - [DeletedData()](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DeletedData 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.DeletedData')
  - [NotFound(resourceTypeFriendlyName,resourceIdentifier)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-NotFound-System-String,System-String- 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.NotFound(System.String,System.String)')
  - [RetrievedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-RetrievedData-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.RetrievedData(`0)')
  - [RetrievedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.RetrievedData(System.Collections.Generic.IEnumerable{`0})')
  - [UpdatedData(data)](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-UpdatedData-`0- 'MarkSFrancis.AspNet.Core.Rest.Services.RestResponseService`3.UpdatedData(`0)')
- [RestServiceBuilder](#T-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilder 'MarkSFrancis.AspNet.Core.Rest.Setup.RestServiceBuilder')
  - [services](#F-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilder-services 'MarkSFrancis.AspNet.Core.Rest.Setup.RestServiceBuilder.services')
- [RestServiceBuilderExtensions](#T-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilderExtensions 'MarkSFrancis.AspNet.Core.Rest.Setup.RestServiceBuilderExtensions')
  - [RegisterRest(services)](#M-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilderExtensions-RegisterRest-Microsoft-Extensions-DependencyInjection-IServiceCollection- 'MarkSFrancis.AspNet.Core.Rest.Setup.RestServiceBuilderExtensions.RegisterRest(Microsoft.Extensions.DependencyInjection.IServiceCollection)')

<a name='assembly'></a>
# MarkSFrancis.AspNet.Core.Rest [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-ETagService'></a>
## ETagService [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-ETagService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services

##### Summary

Manages E-Tags and caching

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-#ctor-Microsoft-AspNetCore-Mvc-Infrastructure-IActionContextAccessor-'></a>
### #ctor(actionContext) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-#ctor-Microsoft-AspNetCore-Mvc-Infrastructure-IActionContextAccessor- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [ETagService](#T-MarkSFrancis-AspNet-Core-Rest-Services-ETagService 'MarkSFrancis.AspNet.Core.Rest.Services.ETagService') using a given [IActionContextAccessor](#T-Microsoft-AspNetCore-Mvc-Infrastructure-IActionContextAccessor 'Microsoft.AspNetCore.Mvc.Infrastructure.IActionContextAccessor')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| actionContext | [Microsoft.AspNetCore.Mvc.Infrastructure.IActionContextAccessor](#T-Microsoft-AspNetCore-Mvc-Infrastructure-IActionContextAccessor 'Microsoft.AspNetCore.Mvc.Infrastructure.IActionContextAccessor') |  |

<a name='F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-ETagHeaderKey'></a>
### ETagHeaderKey `constants` [#](#F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-ETagHeaderKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The ETag header's key

<a name='F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-IfMatchKey'></a>
### IfMatchKey `constants` [#](#F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-IfMatchKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The IfMatch header's key

<a name='F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-IfNoneMatchKey'></a>
### IfNoneMatchKey `constants` [#](#F-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-IfNoneMatchKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The IfNoneMatch header's key

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-AddETagToResponse-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-'></a>
### AddETagToResponse(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-AddETagToResponse-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append the relevant E-Tag for the data model to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel') | The data model for which to generate the E-Tag |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CheckIfMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-'></a>
### CheckIfMatch(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CheckIfMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Check whether a sent E-Tag matches a given data model using the If-Match header. Defaults to `true` if the header is not present

##### Returns

`true` if the resource is a match

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel') | The data model to compare the E-Tag against |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CheckIfNoneMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-'></a>
### CheckIfNoneMatch(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CheckIfNoneMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Check whether a sent E-Tag does not match a given data model using the If-None-Match header. Defaults to `true` if the header is not present

##### Returns

`true` if the resource is not a match

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel') | The data model to compare the E-Tag against |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CreateDoNotMatchResponse'></a>
### CreateDoNotMatchResponse() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CreateDoNotMatchResponse 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create the E-Tag response for a do not match

##### Returns

The E-Tag response for a do not match

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CreateMatchResponse'></a>
### CreateMatchResponse() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-ETagService-CreateMatchResponse 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create the E-Tag response for a match

##### Returns

The E-Tag response for a match

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService'></a>
## IETagService [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services.Interfaces

##### Summary

Provides an interface for managing E-Tags and caching

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-AddETagToResponse-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-'></a>
### AddETagToResponse(resource) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-AddETagToResponse-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Append the relevant E-Tag for the data model to the response

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resource | [MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel') | The data model for which to generate the E-Tag |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CheckIfMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-'></a>
### CheckIfMatch(resource) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CheckIfMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Check whether a sent E-Tag matches a given data model using the If-Match header

##### Returns

`true` if the resource is a match

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resource | [MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel') | The data model to compare the E-Tag against |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CheckIfNoneMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-'></a>
### CheckIfNoneMatch(resource) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CheckIfNoneMatch-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Check whether a sent E-Tag does not match a given data model using the If-None-Match header

##### Returns

`true` if the resource is not a match

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resource | [MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'MarkSFrancis.AspNet.Core.Rest.Models.IResourceDataModel') | The data model to compare the E-Tag against |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CreateDoNotMatchResponse'></a>
### CreateDoNotMatchResponse() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CreateDoNotMatchResponse 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create the E-Tag response for a do not match

##### Returns

The E-Tag response for a do not match

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CreateMatchResponse'></a>
### CreateMatchResponse() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-CreateMatchResponse 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create the E-Tag response for a match

##### Returns

The E-Tag response for a match

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-AspNet-Core-Rest-Models-IHateoasDtoModel`1'></a>
## IHateoasDtoModel\`1 [#](#T-MarkSFrancis-AspNet-Core-Rest-Models-IHateoasDtoModel`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Models

##### Summary

A HATEOAS compliant data transfer object, with a series of links contains within a `TLinks` object

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TLinks |  |

<a name='P-MarkSFrancis-AspNet-Core-Rest-Models-IHateoasDtoModel`1-Links'></a>
### Links `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Models-IHateoasDtoModel`1-Links 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The HATEOAS links for this object, including a link to itself, and related objects

<a name='T-MarkSFrancis-AspNet-Core-Rest-Models-ILinksDtoModel'></a>
## ILinksDtoModel [#](#T-MarkSFrancis-AspNet-Core-Rest-Models-ILinksDtoModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Models

##### Summary

An object containing all the hyperlinks related to this object. Each property name is the name of the link, and the value should be the link it points to

<a name='P-MarkSFrancis-AspNet-Core-Rest-Models-ILinksDtoModel-Self'></a>
### Self `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Models-ILinksDtoModel-Self 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The link to this HATEOAS object

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3'></a>
## IReadonlyResourceMapService\`3 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services.Interfaces

##### Summary

Provides an interface for mapping from a data model to a data transfer object

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The type of data model |
| TDtoModel | The type of data transfer object |
| TDtoLinksModel | The type of links contained within the data transfer object |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3-MapToDto-`0-'></a>
### MapToDto(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3-MapToDto-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Maps from the data model to a data transfer object

##### Returns

`data` mapped to a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to map |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3-MapToDto-System-Collections-Generic-IEnumerable{`0}-'></a>
### MapToDto(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService`3-MapToDto-System-Collections-Generic-IEnumerable{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Maps from a collection of data models to a collection of data transfer objects

##### Returns

`data` mapped to a collection of data transfer objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The data models to map |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel'></a>
## IResourceDataModel [#](#T-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Models

##### Summary

A data model that can be used with e-tags

<a name='P-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-RowVersion'></a>
### RowVersion `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Models-IResourceDataModel-RowVersion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The version number of this data model. This should be incremented each time the data is edited

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4'></a>
## IResourceMapService\`4 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services.Interfaces

##### Summary

Provides an interface for mapping between a data model and a data transfer object

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The type of data model |
| TDtoModel | The type of data transfer object |
| TDtoLinksModel | The type of links contained within the data transfer object |
| TPatchDtoModel | The type of data transfer object used when patching |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4-MapToData-`1-'></a>
### MapToData(dto) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4-MapToData-`1- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Maps from the data transfer object to a data model

##### Returns

`dto` mapped to a data model

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dto | [\`1](#T-`1 '`1') | The data transfer object to map |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4-PatchToData-`3,`0-'></a>
### PatchToData(patch,data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService`4-PatchToData-`3,`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Patches an existing data model using a patch data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| patch | [\`3](#T-`3 '`3') | The data transfer object to patch onto `data` |
| data | [\`0](#T-`0 '`0') | The data model to patch |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4'></a>
## IRestControllerHelperService\`4 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services.Interfaces

##### Summary

Provides an interface for helping create a rest controller, centralising all the pieces for REST

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The type of data model |
| TDtoModel | The type of data transfer object |
| TDtoLinksModel | The type of links contained within the data transfer object |
| TPatchDtoModel | The type of data transfer object used when patching |

<a name='P-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-Mapper'></a>
### Mapper `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-Mapper 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The mapper used to map between data models and data transfer objects

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-CreateData-`1,System-Func{`0,System-Threading-Tasks-Task}-'></a>
### CreateData(dto,createDbEntry) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-CreateData-`1,System-Func{`0,System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new database entry from a data transfer object

##### Returns

A REST compliant status code for a successful object creation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dto | [\`1](#T-`1 '`1') | The data transfer object representing the data to create |
| createDbEntry | [System.Func{\`0,System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Threading.Tasks.Task}') | The function that inserts the data to the database |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-DeleteData-System-Collections-Generic-IEnumerable{`0},System-Func{System-Collections-Generic-IEnumerable{`0},System-Threading-Tasks-Task}-'></a>
### DeleteData(dataCollection,deleteDbEntries) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-DeleteData-System-Collections-Generic-IEnumerable{`0},System-Func{System-Collections-Generic-IEnumerable{`0},System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Delete a collection of data

##### Returns

A 204 (No Content) status code, showing that the objects were successfully deleted

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dataCollection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of data to delete |
| deleteDbEntries | [System.Func{System.Collections.Generic.IEnumerable{\`0},System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Collections.Generic.IEnumerable{`0},System.Threading.Tasks.Task}') | The method to delete the values from the database |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-DeleteData-`0,System-Func{`0,System-Threading-Tasks-Task}-'></a>
### DeleteData(data,deleteDbEntry) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-DeleteData-`0,System-Func{`0,System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Delete a single data entry if the E-Tags are valid

##### Returns

A 204 (No Content) result if the delete is successful, or a 412 (Precondition Failed) if the E-Tag is not valid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data to delete |
| deleteDbEntry | [System.Func{\`0,System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Threading.Tasks.Task}') | The method to delete the value from the database |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-NotFound-System-String,System-String-'></a>
### NotFound(resourceTypeFriendlyName,resourceIdentifier) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-NotFound-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a REST NotFound response

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The friendly name for the resource that could not be found |
| resourceIdentifier | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The unique identifier for the resource that could not be found |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-RetrievedData-System-Collections-Generic-IEnumerable{`0}-'></a>
### RetrievedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a REST compliant response from a collection of data, mapping them to data transfer objects

##### Returns

A REST compliant response containing a collection of data transfer objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The data to return |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-RetrievedData-`0,System-String,System-String-'></a>
### RetrievedData(data,resourceTypeFriendlyName,resourceId) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-RetrievedData-`0,System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a REST compliant response from a single data entry, mapping it to a data transfer object

##### Returns

A REST compliant response containing either a 304 (Not Modified) if the E-Tag is valid, a 404 (Not Found) if `data` is `null`, or a 200 (OK) with the data in the response as a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data to place in the response. If this is null, a 404 (Not Found) is returned |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's friendly name, shown if the resource was not found |
| resourceId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's unique ID, shown if the resource was not found |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-UpdateData-`3,`0,System-String,System-String,System-Func{`0,System-Threading-Tasks-Task}-'></a>
### UpdateData(patch,data,resourceTypeFriendlyName,resourceId,updateDbEntry) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestControllerHelperService`4-UpdateData-`3,`0,System-String,System-String,System-Func{`0,System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Updates an entry in the database if a request is valid, and returns the relevant REST response

##### Returns

A REST compliant response containing either a 412 (Precondition Failed) if the E-Tag is not valid, a 404 (Not Found) if `data` is `null`, or a 200 (OK) with the patched data in the response as a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| patch | [\`3](#T-`3 '`3') | The model representing the data to patch onto `data` |
| data | [\`0](#T-`0 '`0') | The data model to be patched. If this is `null`, a 404 (Not Found) is returned |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's friendly name, shown if the resource was not found |
| resourceId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's unique ID, shown if the resource was not found |
| updateDbEntry | [System.Func{\`0,System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Threading.Tasks.Task}') | The method to call to update the database |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1'></a>
## IRestRequestService\`1 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services.Interfaces

##### Summary

Provides an interface for interpreting a REST request and taking according action

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The type of data subject to change |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldDelete-`0-'></a>
### ShouldDelete(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldDelete-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether a data model should be deleted

##### Returns

Whether the data model should be deleted

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to check |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldGetSingle-`0-'></a>
### ShouldGetSingle(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldGetSingle-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether a data model should be loaded

##### Returns

Whether the data model should be loaded

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to check |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldUpdate-`0-'></a>
### ShouldUpdate(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService`1-ShouldUpdate-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether a data model should be updated

##### Returns

Whether the data model should be updated

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to check |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3'></a>
## IRestResponseService\`3 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services.Interfaces

##### Summary

Provides methods for formulating various REST compliant responses

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The data model type |
| TDtoModel | The data transfer object type |
| TDtoLinksModel | The data transfer object type's HATEOAS links |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-CreatedData-`0-'></a>
### CreatedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-CreatedData-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data was successfully created

##### Returns

A response describing that the data was successfully created

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data that was created |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DataHasChanged'></a>
### DataHasChanged() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DataHasChanged 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data has been updated (ETag)

##### Returns

A response describing that the data has been updated

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DataHasNotChanged'></a>
### DataHasNotChanged() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DataHasNotChanged 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data has not been changed (ETag)

##### Returns

A response describing that the data has not been changed

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DeletedData'></a>
### DeletedData() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-DeletedData 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data has been deleted

##### Returns

A response describing that the data has been deleted

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-NotFound-System-String,System-String-'></a>
### NotFound(resourceTypeFriendlyName,resourceIdentifier) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-NotFound-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data could not be found

##### Returns

A response describing that the data could not be found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's friendly name |
| resourceIdentifier | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The unique identifier for the resource |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-RetrievedData-System-Collections-Generic-IEnumerable{`0}-'></a>
### RetrievedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response with a collection of retrieved data in, mapped to data transfer objects

##### Returns

A response with a collection of retrieved data in, mapped to data transfer objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The data that was retrieved |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-RetrievedData-`0-'></a>
### RetrievedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-RetrievedData-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response with retrieved data in, mapped to a data transfer object

##### Returns

A response with retrieved data in, mapped to a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data that was retrieved |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-UpdatedData-`0-'></a>
### UpdatedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService`3-UpdatedData-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response with updated data in, mapped to a data transfer object

##### Returns

A response with updated data in, mapped to a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data that was updated |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4'></a>
## RestControllerHelperService\`4 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services

##### Summary

Helps to create a rest controller, centralising all the pieces for REST

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The type of data model |
| TDtoModel | The type of data transfer object |
| TDtoLinksModel | The type of links contained within the data transfer object |
| TPatchDtoModel | The type of data transfer object used when patching |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService{`0,`1,`2,`3},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService{`0},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService{`0,`1,`2}-'></a>
### #ctor(mapper,restRequestService,restResponseService) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService{`0,`1,`2,`3},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService{`0},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService{`0,`1,`2}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [RestControllerHelperService\`4](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4 'MarkSFrancis.AspNet.Core.Rest.Services.RestControllerHelperService`4')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mapper | [MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IResourceMapService{\`0,\`1,\`2,\`3}](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IResourceMapService{`0,`1,`2,`3} 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IResourceMapService{`0,`1,`2,`3}') | The service to map between the data models and its various data transfer objects |
| restRequestService | [MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService{\`0}](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestRequestService{`0} 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestRequestService{`0}') | The REST request service to handle incoming requests |
| restResponseService | [MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService{\`0,\`1,\`2}](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IRestResponseService{`0,`1,`2} 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IRestResponseService{`0,`1,`2}') | The REST response service to handle outgoing responses |

<a name='P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-Mapper'></a>
### Mapper `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-Mapper 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The service to map between the data models and its various data transfer objects

<a name='P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RestRequestService'></a>
### RestRequestService `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RestRequestService 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The helper for REST Requests

<a name='P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RestResponseService'></a>
### RestResponseService `property` [#](#P-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RestResponseService 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The helper for REST Responses

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-CreateData-`1,System-Func{`0,System-Threading-Tasks-Task}-'></a>
### CreateData(dto,createDbEntry) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-CreateData-`1,System-Func{`0,System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new database entry from a data transfer object

##### Returns

A REST compliant status code for a successful object creation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dto | [\`1](#T-`1 '`1') | The data transfer object representing the data to create |
| createDbEntry | [System.Func{\`0,System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Threading.Tasks.Task}') | The function that inserts the data to the database |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-DeleteData-System-Collections-Generic-IEnumerable{`0},System-Func{System-Collections-Generic-IEnumerable{`0},System-Threading-Tasks-Task}-'></a>
### DeleteData(dataCollection,deleteDbEntries) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-DeleteData-System-Collections-Generic-IEnumerable{`0},System-Func{System-Collections-Generic-IEnumerable{`0},System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Delete a collection of data

##### Returns

A 204 (No Content) status code, showing that the objects were successfully deleted

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dataCollection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of data to delete |
| deleteDbEntries | [System.Func{System.Collections.Generic.IEnumerable{\`0},System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Collections.Generic.IEnumerable{`0},System.Threading.Tasks.Task}') | The method to delete the values from the database |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-DeleteData-`0,System-Func{`0,System-Threading-Tasks-Task}-'></a>
### DeleteData(data,deleteDbEntry) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-DeleteData-`0,System-Func{`0,System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Delete a single data entry if the E-Tags are valid

##### Returns

A 204 (No Content) result if the delete is successful, or a 412 (Precondition Failed) if the E-Tag is not valid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data to delete |
| deleteDbEntry | [System.Func{\`0,System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Threading.Tasks.Task}') | The method to delete the value from the database |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-NotFound-System-String,System-String-'></a>
### NotFound(resourceTypeFriendlyName,resourceIdentifier) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-NotFound-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a REST NotFound response

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The friendly name for the resource that could not be found |
| resourceIdentifier | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The unique identifier for the resource that could not be found |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RetrievedData-`0,System-String,System-String-'></a>
### RetrievedData(data,resourceTypeFriendlyName,resourceId) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RetrievedData-`0,System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a REST compliant response from a single data entry, mapping it to a data transfer object

##### Returns

A REST compliant response containing either a 304 (Not Modified) if the E-Tag is valid, a 404 (Not Found) if `data` is `null`, or a 200 (OK) with the data in the response as a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data to place in the response. If this is null, a 404 (Not Found) is returned |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's friendly name, shown if the resource was not found |
| resourceId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's unique ID, shown if the resource was not found |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RetrievedData-System-Collections-Generic-IEnumerable{`0}-'></a>
### RetrievedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a REST compliant response from a collection of data, mapping them to data transfer objects

##### Returns

A REST compliant response containing a collection of data transfer objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The data to return |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-UpdateData-`3,`0,System-String,System-String,System-Func{`0,System-Threading-Tasks-Task}-'></a>
### UpdateData(patch,data,resourceTypeFriendlyName,resourceId,updateDbEntry) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestControllerHelperService`4-UpdateData-`3,`0,System-String,System-String,System-Func{`0,System-Threading-Tasks-Task}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Updates an entry in the database if a request is valid, and returns the relevant REST response

##### Returns

A REST compliant response containing either a 412 (Precondition Failed) if the E-Tag is not valid, a 404 (Not Found) if `data` is `null`, or a 200 (OK) with the patched data in the response as a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| patch | [\`3](#T-`3 '`3') | The model representing the data to patch onto `data` |
| data | [\`0](#T-`0 '`0') | The data model to be patched. If this is `null`, a 404 (Not Found) is returned |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's friendly name, shown if the resource was not found |
| resourceId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's unique ID, shown if the resource was not found |
| updateDbEntry | [System.Func{\`0,System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Threading.Tasks.Task}') | The method to call to update the database |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1'></a>
## RestRequestService\`1 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services

##### Summary

Interprets a REST request

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The type of data subject to change |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-'></a>
### #ctor(eTagService) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [RestRequestService\`1](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1 'MarkSFrancis.AspNet.Core.Rest.Services.RestRequestService`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eTagService | [MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService') | The E-Tag reader |

<a name='F-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-eTagService'></a>
### eTagService `constants` [#](#F-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-eTagService 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The service for reading the E-Tags in the headers of the request

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldDelete-`0-'></a>
### ShouldDelete(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldDelete-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether a data model should be deleted

##### Returns

Whether the data model should be deleted

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to check |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldGetSingle-`0-'></a>
### ShouldGetSingle(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldGetSingle-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether a data model should be loaded

##### Returns

Whether the data model should be loaded

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to check |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldUpdate-`0-'></a>
### ShouldUpdate(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestRequestService`1-ShouldUpdate-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether a data model should be updated

##### Returns

Whether the data model should be updated

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data model to check |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3'></a>
## RestResponseService\`3 [#](#T-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Services

##### Summary

Formulates various REST compliant responses

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TDataModel | The data model type |
| TDtoModel | The data transfer object type |
| TDtoLinksModel | The data transfer object type's HATEOAS links |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService{`0,`1,`2},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService-'></a>
### #ctor(mapper,eTagService) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-#ctor-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService{`0,`1,`2},MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mapper | [MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IReadonlyResourceMapService{\`0,\`1,\`2}](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IReadonlyResourceMapService{`0,`1,`2} 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IReadonlyResourceMapService{`0,`1,`2}') |  |
| eTagService | [MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService](#T-MarkSFrancis-AspNet-Core-Rest-Services-Interfaces-IETagService 'MarkSFrancis.AspNet.Core.Rest.Services.Interfaces.IETagService') | The E-Tag writer |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-CreatedData-`0-'></a>
### CreatedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-CreatedData-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data was successfully created

##### Returns

A response describing that the data was successfully created

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data that was created |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DataHasChanged'></a>
### DataHasChanged() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DataHasChanged 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data has been updated (ETag)

##### Returns

A response describing that the data has been updated

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DataHasNotChanged'></a>
### DataHasNotChanged() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DataHasNotChanged 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data has not been changed (ETag)

##### Returns

A response describing that the data has not been changed

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DeletedData'></a>
### DeletedData() `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-DeletedData 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data has been deleted

##### Returns

A response describing that the data has been deleted

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-NotFound-System-String,System-String-'></a>
### NotFound(resourceTypeFriendlyName,resourceIdentifier) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-NotFound-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response describing that the data could not be found

##### Returns

A response describing that the data could not be found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resourceTypeFriendlyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The resource type's friendly name |
| resourceIdentifier | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The unique identifier for the resource |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-RetrievedData-`0-'></a>
### RetrievedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-RetrievedData-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response with retrieved data in, mapped to a data transfer object

##### Returns

A response with retrieved data in, mapped to a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data that was retrieved |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-RetrievedData-System-Collections-Generic-IEnumerable{`0}-'></a>
### RetrievedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-RetrievedData-System-Collections-Generic-IEnumerable{`0}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response with a collection of retrieved data in, mapped to data transfer objects

##### Returns

A response with a collection of retrieved data in, mapped to data transfer objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The data that was retrieved |

<a name='M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-UpdatedData-`0-'></a>
### UpdatedData(data) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Services-RestResponseService`3-UpdatedData-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a response with updated data in, mapped to a data transfer object

##### Returns

A response with updated data in, mapped to a data transfer object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [\`0](#T-`0 '`0') | The data that was updated |

<a name='T-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilder'></a>
## RestServiceBuilder [#](#T-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilder 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Setup

##### Summary

A service builder specifically for setting up [](#N-MarkSFrancis-AspNet-Core-Rest 'MarkSFrancis.AspNet.Core.Rest') for injection

<a name='F-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilder-services'></a>
### services `constants` [#](#F-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilder-services 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The service collection for dependancy injection

<a name='T-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilderExtensions'></a>
## RestServiceBuilderExtensions [#](#T-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilderExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Rest.Setup

##### Summary

Extentions for [IServiceCollection](#T-Microsoft-Extensions-DependencyInjection-IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection') related to [](#N-MarkSFrancis-AspNet-Core-Rest 'MarkSFrancis.AspNet.Core.Rest')

<a name='M-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilderExtensions-RegisterRest-Microsoft-Extensions-DependencyInjection-IServiceCollection-'></a>
### RegisterRest(services) `method` [#](#M-MarkSFrancis-AspNet-Core-Rest-Setup-RestServiceBuilderExtensions-RegisterRest-Microsoft-Extensions-DependencyInjection-IServiceCollection- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Setup all necessary components for [](#N-MarkSFrancis-AspNet-Core-Rest 'MarkSFrancis.AspNet.Core.Rest')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| services | [Microsoft.Extensions.DependencyInjection.IServiceCollection](#T-Microsoft-Extensions-DependencyInjection-IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection') | The service injector |
