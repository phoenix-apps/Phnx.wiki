<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [HtmlHelperExtensions](#T-MarkSFrancis-AspNet-Core-Modals-Extensions-HtmlHelperExtensions 'MarkSFrancis.AspNet.Core.Modals.Extensions.HtmlHelperExtensions')
  - [RenderModals\`\`1(helper,modalManager,partialViewName,clearModalsAfterRendering)](#M-MarkSFrancis-AspNet-Core-Modals-Extensions-HtmlHelperExtensions-RenderModals``1-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager{``0},System-String,System-Boolean- 'MarkSFrancis.AspNet.Core.Modals.Extensions.HtmlHelperExtensions.RenderModals``1(Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper,MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalManager{``0},System.String,System.Boolean)')
- [IModalManager\`1](#T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1 'MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalManager`1')
  - [Modals](#P-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1-Modals 'MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalManager`1.Modals')
  - [Clear()](#M-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1-Clear 'MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalManager`1.Clear')
- [IModalViewModel](#T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalViewModel 'MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalViewModel')
  - [Id](#P-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalViewModel-Id 'MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalViewModel.Id')
- [ModalManager\`1](#T-MarkSFrancis-AspNet-Core-Modals-ModalManager`1 'MarkSFrancis.AspNet.Core.Modals.ModalManager`1')
  - [#ctor(session)](#M-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-#ctor-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService- 'MarkSFrancis.AspNet.Core.Modals.ModalManager`1.#ctor(MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService)')
  - [SessionMessageKey](#F-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-SessionMessageKey 'MarkSFrancis.AspNet.Core.Modals.ModalManager`1.SessionMessageKey')
  - [Modals](#P-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-Modals 'MarkSFrancis.AspNet.Core.Modals.ModalManager`1.Modals')
  - [Clear()](#M-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-Clear 'MarkSFrancis.AspNet.Core.Modals.ModalManager`1.Clear')
- [ModalViewModel](#T-MarkSFrancis-AspNet-Core-Modals-ModalViewModel 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel')
  - [#ctor()](#M-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-#ctor 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.#ctor')
  - [Body](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Body 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.Body')
  - [Heading](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Heading 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.Heading')
  - [IconClass](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-IconClass 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.IconClass')
  - [IconColor](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-IconColor 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.IconColor')
  - [Id](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Id 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.Id')

<a name='assembly'></a>
# MarkSFrancis.AspNet.Core.Modals [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-AspNet-Core-Modals-Extensions-HtmlHelperExtensions'></a>
## HtmlHelperExtensions [#](#T-MarkSFrancis-AspNet-Core-Modals-Extensions-HtmlHelperExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Modals.Extensions

##### Summary

Extensions for [IHtmlHelper](#T-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper 'Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper') related to modals

<a name='M-MarkSFrancis-AspNet-Core-Modals-Extensions-HtmlHelperExtensions-RenderModals``1-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager{``0},System-String,System-Boolean-'></a>
### RenderModals\`\`1(helper,modalManager,partialViewName,clearModalsAfterRendering) `method` [#](#M-MarkSFrancis-AspNet-Core-Modals-Extensions-HtmlHelperExtensions-RenderModals``1-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager{``0},System-String,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Render all session modals using a partial view

##### Returns

All the modals rendered as HTML

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| helper | [Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper](#T-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper 'Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper') | The [IHtmlHelper](#T-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper 'Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper') to extend rendering |
| modalManager | [MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalManager{\`\`0}](#T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager{``0} 'MarkSFrancis.AspNet.Core.Modals.Interfaces.IModalManager{``0}') | The modal manager which contains all the modals to render |
| partialViewName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the partial view to use when rendering |
| clearModalsAfterRendering | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to clear the modals from the session after they have all been rendered |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TModal | The type of modal to render |

<a name='T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1'></a>
## IModalManager\`1 [#](#T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Modals.Interfaces

##### Summary

A manager hosting and retrieving a list of all the modals to render

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TModal | The type of modals that this manager hosts |

<a name='P-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1-Modals'></a>
### Modals `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1-Modals 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get all the modals currently stored in this session

<a name='M-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1-Clear'></a>
### Clear() `method` [#](#M-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalManager`1-Clear 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clear all the modals from the current session

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalViewModel'></a>
## IModalViewModel [#](#T-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalViewModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Modals.Interfaces

##### Summary

A view model describing a modal dialog

<a name='P-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalViewModel-Id'></a>
### Id `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-Interfaces-IModalViewModel-Id 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The unique ID for this modal

<a name='T-MarkSFrancis-AspNet-Core-Modals-ModalManager`1'></a>
## ModalManager\`1 [#](#T-MarkSFrancis-AspNet-Core-Modals-ModalManager`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Modals

##### Summary

A manager hosting and retrieving a list of all the modals to render

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TModal | The type of modals that this manager hosts |

<a name='M-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-#ctor-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService-'></a>
### #ctor(session) `constructor` [#](#M-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-#ctor-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [ModalManager\`1](#T-MarkSFrancis-AspNet-Core-Modals-ModalManager`1 'MarkSFrancis.AspNet.Core.Modals.ModalManager`1') using a [ISessionService](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService 'MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService') to hold the modal data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| session | [MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService](#T-MarkSFrancis-AspNet-Core-Context-Interfaces-ISessionService 'MarkSFrancis.AspNet.Core.Context.Interfaces.ISessionService') | The session storage in which all modals are stored |

<a name='F-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-SessionMessageKey'></a>
### SessionMessageKey `constants` [#](#F-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-SessionMessageKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The key to the part of the session which contains all the modal data

<a name='P-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-Modals'></a>
### Modals `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-Modals 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get or set all the modals currently stored in this session

<a name='M-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-Clear'></a>
### Clear() `method` [#](#M-MarkSFrancis-AspNet-Core-Modals-ModalManager`1-Clear 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clear all the modals from the current session

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-AspNet-Core-Modals-ModalViewModel'></a>
## ModalViewModel [#](#T-MarkSFrancis-AspNet-Core-Modals-ModalViewModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.AspNet.Core.Modals

##### Summary

A view model describing a modal dialog

<a name='M-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [ModalViewModel](#T-MarkSFrancis-AspNet-Core-Modals-ModalViewModel 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel') with a random [Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') as the [Id](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Id 'MarkSFrancis.AspNet.Core.Modals.ModalViewModel.Id')

##### Parameters

This constructor has no parameters.

<a name='P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Body'></a>
### Body `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Body 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The body content for the modal dialog

<a name='P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Heading'></a>
### Heading `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Heading 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The heading for the modal dialog

<a name='P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-IconClass'></a>
### IconClass `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-IconClass 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The icon tag's class e.g "fa fa-user-o"

<a name='P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-IconColor'></a>
### IconColor `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-IconColor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The icon's color

<a name='P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Id'></a>
### Id `property` [#](#P-MarkSFrancis-AspNet-Core-Modals-ModalViewModel-Id 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The unique ID for this modal dialog
