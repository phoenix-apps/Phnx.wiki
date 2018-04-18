<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ByteArrayExtensions](#T-MarkSFrancis-Windows-Extensions-Drawing-ByteArrayExtensions 'MarkSFrancis.Windows.Extensions.Drawing.ByteArrayExtensions')
  - [ToImage(imgAsBytes)](#M-MarkSFrancis-Windows-Extensions-Drawing-ByteArrayExtensions-ToImage-System-Byte[]- 'MarkSFrancis.Windows.Extensions.Drawing.ByteArrayExtensions.ToImage(System.Byte[])')
- [ImageExtensions](#T-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions 'MarkSFrancis.Windows.Extensions.Drawing.ImageExtensions')
  - [Scale(img,width,height,highQuality)](#M-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions-Scale-System-Drawing-Image,System-Int32,System-Int32,System-Boolean- 'MarkSFrancis.Windows.Extensions.Drawing.ImageExtensions.Scale(System.Drawing.Image,System.Int32,System.Int32,System.Boolean)')
  - [Scale(img,width,height,background,highQuality)](#M-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions-Scale-System-Drawing-Image,System-Int32,System-Int32,System-Drawing-Color,System-Boolean- 'MarkSFrancis.Windows.Extensions.Drawing.ImageExtensions.Scale(System.Drawing.Image,System.Int32,System.Int32,System.Drawing.Color,System.Boolean)')
- [PropertyInfoExtensions](#T-MarkSFrancis-Windows-Extensions-Reflection-PropertyInfoExtensions 'MarkSFrancis.Windows.Extensions.Reflection.PropertyInfoExtensions')
  - [IsAuto(property)](#M-MarkSFrancis-Windows-Extensions-Reflection-PropertyInfoExtensions-IsAuto-System-Reflection-PropertyInfo- 'MarkSFrancis.Windows.Extensions.Reflection.PropertyInfoExtensions.IsAuto(System.Reflection.PropertyInfo)')

<a name='assembly'></a>
# MarkSFrancis.Windows [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Windows-Extensions-Drawing-ByteArrayExtensions'></a>
## ByteArrayExtensions [#](#T-MarkSFrancis-Windows-Extensions-Drawing-ByteArrayExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Windows.Extensions.Drawing

##### Summary

Extensions for [byte[]](#T-byte[] 'byte[]')

<a name='M-MarkSFrancis-Windows-Extensions-Drawing-ByteArrayExtensions-ToImage-System-Byte[]-'></a>
### ToImage(imgAsBytes) `method` [#](#M-MarkSFrancis-Windows-Extensions-Drawing-ByteArrayExtensions-ToImage-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an image from a [byte[]](#T-byte[] 'byte[]')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| imgAsBytes | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The image in byte format |

<a name='T-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions'></a>
## ImageExtensions [#](#T-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Windows.Extensions.Drawing

##### Summary

Extensions for [Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image')

<a name='M-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions-Scale-System-Drawing-Image,System-Int32,System-Int32,System-Boolean-'></a>
### Scale(img,width,height,highQuality) `method` [#](#M-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions-Scale-System-Drawing-Image,System-Int32,System-Int32,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Stretch an image to a width and height

##### Returns

The image stretched to a width and height

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| img | [System.Drawing.Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image') | The iamge to stretch |
| width | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The width to stretch to |
| height | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The height to stretch to |
| highQuality | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to use higher quality scaling |

<a name='M-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions-Scale-System-Drawing-Image,System-Int32,System-Int32,System-Drawing-Color,System-Boolean-'></a>
### Scale(img,width,height,background,highQuality) `method` [#](#M-MarkSFrancis-Windows-Extensions-Drawing-ImageExtensions-Scale-System-Drawing-Image,System-Int32,System-Int32,System-Drawing-Color,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Scale an image to a width and height, maintaining the image's original aspect ratio

##### Returns

The image scaled to a width and height

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| img | [System.Drawing.Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image') | The image to scale |
| width | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum width to scale to |
| height | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum height to scale to |
| background | [System.Drawing.Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') | The color to fill the empty space around the edge with |
| highQuality | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to use higher quality scaling |

<a name='T-MarkSFrancis-Windows-Extensions-Reflection-PropertyInfoExtensions'></a>
## PropertyInfoExtensions [#](#T-MarkSFrancis-Windows-Extensions-Reflection-PropertyInfoExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Windows.Extensions.Reflection

##### Summary

Extensions for [PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo')

<a name='M-MarkSFrancis-Windows-Extensions-Reflection-PropertyInfoExtensions-IsAuto-System-Reflection-PropertyInfo-'></a>
### IsAuto(property) `method` [#](#M-MarkSFrancis-Windows-Extensions-Reflection-PropertyInfoExtensions-IsAuto-System-Reflection-PropertyInfo- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get whether this property is an auto property (e.g { get; set; })

##### Returns

Whether this property is an auto property

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| property | [System.Reflection.PropertyInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.PropertyInfo 'System.Reflection.PropertyInfo') | The property to check |
