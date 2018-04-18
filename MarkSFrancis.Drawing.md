<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [Circle](#T-MarkSFrancis-Drawing-Shapes-Circle 'MarkSFrancis.Drawing.Shapes.Circle')
  - [#ctor(centerPoint,radius)](#M-MarkSFrancis-Drawing-Shapes-Circle-#ctor-System-Drawing-Point,System-Double- 'MarkSFrancis.Drawing.Shapes.Circle.#ctor(System.Drawing.Point,System.Double)')
- [ColorExtensions](#T-MarkSFrancis-Drawing-Extensions-ColorExtensions 'MarkSFrancis.Drawing.Extensions.ColorExtensions')
  - [GetHex(color)](#M-MarkSFrancis-Drawing-Extensions-ColorExtensions-GetHex-System-Drawing-Color- 'MarkSFrancis.Drawing.Extensions.ColorExtensions.GetHex(System.Drawing.Color)')
- [Ellipse](#T-MarkSFrancis-Drawing-Shapes-Ellipse 'MarkSFrancis.Drawing.Shapes.Ellipse')
  - [#ctor(centerPoint,minorRadiusSize,majorRadiusSize,minorRadiusAngle)](#M-MarkSFrancis-Drawing-Shapes-Ellipse-#ctor-System-Drawing-Point,System-Double,System-Double,System-Double- 'MarkSFrancis.Drawing.Shapes.Ellipse.#ctor(System.Drawing.Point,System.Double,System.Double,System.Double)')
  - [Area](#P-MarkSFrancis-Drawing-Shapes-Ellipse-Area 'MarkSFrancis.Drawing.Shapes.Ellipse.Area')
  - [CenterPoint](#P-MarkSFrancis-Drawing-Shapes-Ellipse-CenterPoint 'MarkSFrancis.Drawing.Shapes.Ellipse.CenterPoint')
  - [MajorRadiusSize](#P-MarkSFrancis-Drawing-Shapes-Ellipse-MajorRadiusSize 'MarkSFrancis.Drawing.Shapes.Ellipse.MajorRadiusSize')
  - [MinorRadiusAngle](#P-MarkSFrancis-Drawing-Shapes-Ellipse-MinorRadiusAngle 'MarkSFrancis.Drawing.Shapes.Ellipse.MinorRadiusAngle')
  - [MinorRadiusSize](#P-MarkSFrancis-Drawing-Shapes-Ellipse-MinorRadiusSize 'MarkSFrancis.Drawing.Shapes.Ellipse.MinorRadiusSize')
- [Hexadecimal](#T-MarkSFrancis-Drawing-Hexadecimal 'MarkSFrancis.Drawing.Hexadecimal')
  - [#ctor(data)](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Char[]- 'MarkSFrancis.Drawing.Hexadecimal.#ctor(System.Char[])')
  - [#ctor(data)](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Byte- 'MarkSFrancis.Drawing.Hexadecimal.#ctor(System.Byte)')
  - [#ctor(data)](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Byte[]- 'MarkSFrancis.Drawing.Hexadecimal.#ctor(System.Byte[])')
  - [#ctor(data)](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-String- 'MarkSFrancis.Drawing.Hexadecimal.#ctor(System.String)')
  - [#ctor(color,includeAlpha)](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Drawing-Color,System-Boolean- 'MarkSFrancis.Drawing.Hexadecimal.#ctor(System.Drawing.Color,System.Boolean)')
  - [ColorHasAlpha](#P-MarkSFrancis-Drawing-Hexadecimal-ColorHasAlpha 'MarkSFrancis.Drawing.Hexadecimal.ColorHasAlpha')
  - [IsValidColor](#P-MarkSFrancis-Drawing-Hexadecimal-IsValidColor 'MarkSFrancis.Drawing.Hexadecimal.IsValidColor')
  - [ToBytes()](#M-MarkSFrancis-Drawing-Hexadecimal-ToBytes 'MarkSFrancis.Drawing.Hexadecimal.ToBytes')
  - [ToChars()](#M-MarkSFrancis-Drawing-Hexadecimal-ToChars 'MarkSFrancis.Drawing.Hexadecimal.ToChars')
  - [ToColor()](#M-MarkSFrancis-Drawing-Hexadecimal-ToColor 'MarkSFrancis.Drawing.Hexadecimal.ToColor')
  - [ToString()](#M-MarkSFrancis-Drawing-Hexadecimal-ToString 'MarkSFrancis.Drawing.Hexadecimal.ToString')
- [HexColorConverter](#T-MarkSFrancis-Drawing-HexColorConverter 'MarkSFrancis.Drawing.HexColorConverter')
  - [FromHexCode(hexCode)](#M-MarkSFrancis-Drawing-HexColorConverter-FromHexCode-System-String- 'MarkSFrancis.Drawing.HexColorConverter.FromHexCode(System.String)')
  - [GetHexCode(color)](#M-MarkSFrancis-Drawing-HexColorConverter-GetHexCode-System-Drawing-Color- 'MarkSFrancis.Drawing.HexColorConverter.GetHexCode(System.Drawing.Color)')
- [IShape](#T-MarkSFrancis-Drawing-Interfaces-IShape 'MarkSFrancis.Drawing.Interfaces.IShape')
  - [Area](#P-MarkSFrancis-Drawing-Interfaces-IShape-Area 'MarkSFrancis.Drawing.Interfaces.IShape.Area')
- [Polygon](#T-MarkSFrancis-Drawing-Shapes-Polygon 'MarkSFrancis.Drawing.Shapes.Polygon')
  - [#ctor(points)](#M-MarkSFrancis-Drawing-Shapes-Polygon-#ctor-System-Drawing-Point[]- 'MarkSFrancis.Drawing.Shapes.Polygon.#ctor(System.Drawing.Point[])')
  - [Area](#P-MarkSFrancis-Drawing-Shapes-Polygon-Area 'MarkSFrancis.Drawing.Shapes.Polygon.Area')
  - [Points](#P-MarkSFrancis-Drawing-Shapes-Polygon-Points 'MarkSFrancis.Drawing.Shapes.Polygon.Points')
  - [SidesCount](#P-MarkSFrancis-Drawing-Shapes-Polygon-SidesCount 'MarkSFrancis.Drawing.Shapes.Polygon.SidesCount')

<a name='assembly'></a>
# MarkSFrancis.Drawing [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Drawing-Shapes-Circle'></a>
## Circle [#](#T-MarkSFrancis-Drawing-Shapes-Circle 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing.Shapes

##### Summary

A circle shape

<a name='M-MarkSFrancis-Drawing-Shapes-Circle-#ctor-System-Drawing-Point,System-Double-'></a>
### #ctor(centerPoint,radius) `constructor` [#](#M-MarkSFrancis-Drawing-Shapes-Circle-#ctor-System-Drawing-Point,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new circle

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| centerPoint | [System.Drawing.Point](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Point 'System.Drawing.Point') | The center point of the circle |
| radius | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The radius of the circle |

<a name='T-MarkSFrancis-Drawing-Extensions-ColorExtensions'></a>
## ColorExtensions [#](#T-MarkSFrancis-Drawing-Extensions-ColorExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing.Extensions

##### Summary

Extensions for [Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color')

<a name='M-MarkSFrancis-Drawing-Extensions-ColorExtensions-GetHex-System-Drawing-Color-'></a>
### GetHex(color) `method` [#](#M-MarkSFrancis-Drawing-Extensions-ColorExtensions-GetHex-System-Drawing-Color- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the hex code for the color. Does not include a leading "#"

##### Returns

The hex code for the given color (e.g "FF0000" for red)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| color | [System.Drawing.Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') | The color to convert |

<a name='T-MarkSFrancis-Drawing-Shapes-Ellipse'></a>
## Ellipse [#](#T-MarkSFrancis-Drawing-Shapes-Ellipse 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing.Shapes

##### Summary

An ellipse shape

<a name='M-MarkSFrancis-Drawing-Shapes-Ellipse-#ctor-System-Drawing-Point,System-Double,System-Double,System-Double-'></a>
### #ctor(centerPoint,minorRadiusSize,majorRadiusSize,minorRadiusAngle) `constructor` [#](#M-MarkSFrancis-Drawing-Shapes-Ellipse-#ctor-System-Drawing-Point,System-Double,System-Double,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new ellipse

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| centerPoint | [System.Drawing.Point](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Point 'System.Drawing.Point') | The center of the ellipse |
| minorRadiusSize | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The smallest radius within the ellipse |
| majorRadiusSize | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The largest radius within the ellipse |
| minorRadiusAngle | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The angle at which the smallest radius occurs in degrees |

<a name='P-MarkSFrancis-Drawing-Shapes-Ellipse-Area'></a>
### Area `property` [#](#P-MarkSFrancis-Drawing-Shapes-Ellipse-Area 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The area of this [Ellipse](#T-MarkSFrancis-Drawing-Shapes-Ellipse 'MarkSFrancis.Drawing.Shapes.Ellipse')

<a name='P-MarkSFrancis-Drawing-Shapes-Ellipse-CenterPoint'></a>
### CenterPoint `property` [#](#P-MarkSFrancis-Drawing-Shapes-Ellipse-CenterPoint 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The center point of this [Ellipse](#T-MarkSFrancis-Drawing-Shapes-Ellipse 'MarkSFrancis.Drawing.Shapes.Ellipse')

<a name='P-MarkSFrancis-Drawing-Shapes-Ellipse-MajorRadiusSize'></a>
### MajorRadiusSize `property` [#](#P-MarkSFrancis-Drawing-Shapes-Ellipse-MajorRadiusSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The largest radius within this [Ellipse](#T-MarkSFrancis-Drawing-Shapes-Ellipse 'MarkSFrancis.Drawing.Shapes.Ellipse')

<a name='P-MarkSFrancis-Drawing-Shapes-Ellipse-MinorRadiusAngle'></a>
### MinorRadiusAngle `property` [#](#P-MarkSFrancis-Drawing-Shapes-Ellipse-MinorRadiusAngle 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The angle at which the smallest radius occurs in degrees

<a name='P-MarkSFrancis-Drawing-Shapes-Ellipse-MinorRadiusSize'></a>
### MinorRadiusSize `property` [#](#P-MarkSFrancis-Drawing-Shapes-Ellipse-MinorRadiusSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The smallest radius within this [Ellipse](#T-MarkSFrancis-Drawing-Shapes-Ellipse 'MarkSFrancis.Drawing.Shapes.Ellipse')

<a name='T-MarkSFrancis-Drawing-Hexadecimal'></a>
## Hexadecimal [#](#T-MarkSFrancis-Drawing-Hexadecimal 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing

##### Summary

A representation of a hexidecimal data structure

<a name='M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Char[]-'></a>
### #ctor(data) `constructor` [#](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Char[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a hex structre from a [char[]](#T-char[] 'char[]')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Char[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char[] 'System.Char[]') | The data to build the hex structure from |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.FormatException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.FormatException 'System.FormatException') | `data` contains one or more characters that are not a valid digit in hex |

<a name='M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Byte-'></a>
### #ctor(data) `constructor` [#](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Byte- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a hex structre from a [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') | The data to build the hex structure from |

<a name='M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Byte[]-'></a>
### #ctor(data) `constructor` [#](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a hex structre from a [byte[]](#T-byte[] 'byte[]')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to build the hex structure from |

<a name='M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-String-'></a>
### #ctor(data) `constructor` [#](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a hex structre from a [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to build the hex structure from |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.FormatException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.FormatException 'System.FormatException') | `data` contains one or more characters that are not a valid digit in hex |

<a name='M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Drawing-Color,System-Boolean-'></a>
### #ctor(color,includeAlpha) `constructor` [#](#M-MarkSFrancis-Drawing-Hexadecimal-#ctor-System-Drawing-Color,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a hex structre from a [Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| color | [System.Drawing.Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') | The color to build the hex structure from |
| includeAlpha | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the alpha property of the color should be included in the hex structure |

<a name='P-MarkSFrancis-Drawing-Hexadecimal-ColorHasAlpha'></a>
### ColorHasAlpha `property` [#](#P-MarkSFrancis-Drawing-Hexadecimal-ColorHasAlpha 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the color represented by this hex structure has a data segment that represents alpha

<a name='P-MarkSFrancis-Drawing-Hexadecimal-IsValidColor'></a>
### IsValidColor `property` [#](#P-MarkSFrancis-Drawing-Hexadecimal-IsValidColor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether this hex structure represents a valid hex color

<a name='M-MarkSFrancis-Drawing-Hexadecimal-ToBytes'></a>
### ToBytes() `method` [#](#M-MarkSFrancis-Drawing-Hexadecimal-ToBytes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts to a [byte[]](#T-byte[] 'byte[]')

##### Returns

A [byte[]](#T-byte[] 'byte[]') representation of the hex code

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Drawing-Hexadecimal-ToChars'></a>
### ToChars() `method` [#](#M-MarkSFrancis-Drawing-Hexadecimal-ToChars 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert to a hexidecimal char array

##### Returns

A [char[]](#T-char[] 'char[]') representation of the hex code

##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Drawing-Hexadecimal-ToColor'></a>
### ToColor() `method` [#](#M-MarkSFrancis-Drawing-Hexadecimal-ToColor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert to a color. The first byte is taken as the alpha if it is 4 bytes long. If it is 3, the alpha is presumed as opaque

##### Returns

A [Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') built from the components of the hex code

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidCastException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidCastException 'System.InvalidCastException') | The byte array is not 3 (no alpha) or 4 (with alpha) bytes long |

<a name='M-MarkSFrancis-Drawing-Hexadecimal-ToString'></a>
### ToString() `method` [#](#M-MarkSFrancis-Drawing-Hexadecimal-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Convert to a hexidecimal string

##### Returns

A [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') representation of the hex code

##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Drawing-HexColorConverter'></a>
## HexColorConverter [#](#T-MarkSFrancis-Drawing-HexColorConverter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing

##### Summary

Provides methods for converting to and from [Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') and hex

<a name='M-MarkSFrancis-Drawing-HexColorConverter-FromHexCode-System-String-'></a>
### FromHexCode(hexCode) `method` [#](#M-MarkSFrancis-Drawing-HexColorConverter-FromHexCode-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the color for a hex code

##### Returns

The color for the given hex code (e.g red for "FF0000")

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hexCode | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The hex code to convert |

<a name='M-MarkSFrancis-Drawing-HexColorConverter-GetHexCode-System-Drawing-Color-'></a>
### GetHexCode(color) `method` [#](#M-MarkSFrancis-Drawing-HexColorConverter-GetHexCode-System-Drawing-Color- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get the hex code for the color. Does not include a leading "#"

##### Returns

The hex code for the given color (e.g "FF0000" for red)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| color | [System.Drawing.Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') | The color to convert |

<a name='T-MarkSFrancis-Drawing-Interfaces-IShape'></a>
## IShape [#](#T-MarkSFrancis-Drawing-Interfaces-IShape 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing.Interfaces

##### Summary

Provides common properties and methods for two-dimensional shapes

<a name='P-MarkSFrancis-Drawing-Interfaces-IShape-Area'></a>
### Area `property` [#](#P-MarkSFrancis-Drawing-Interfaces-IShape-Area 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The area of this shape

<a name='T-MarkSFrancis-Drawing-Shapes-Polygon'></a>
## Polygon [#](#T-MarkSFrancis-Drawing-Shapes-Polygon 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Drawing.Shapes

##### Summary

A shape with an edge defined by a series of straight edges

<a name='M-MarkSFrancis-Drawing-Shapes-Polygon-#ctor-System-Drawing-Point[]-'></a>
### #ctor(points) `constructor` [#](#M-MarkSFrancis-Drawing-Shapes-Polygon-#ctor-System-Drawing-Point[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [Polygon](#T-MarkSFrancis-Drawing-Shapes-Polygon 'MarkSFrancis.Drawing.Shapes.Polygon') with a range of corners as [Point](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Point 'System.Drawing.Point')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| points | [System.Drawing.Point[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Point[] 'System.Drawing.Point[]') | The corners |

<a name='P-MarkSFrancis-Drawing-Shapes-Polygon-Area'></a>
### Area `property` [#](#P-MarkSFrancis-Drawing-Shapes-Polygon-Area 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The area of this [Polygon](#T-MarkSFrancis-Drawing-Shapes-Polygon 'MarkSFrancis.Drawing.Shapes.Polygon')

<a name='P-MarkSFrancis-Drawing-Shapes-Polygon-Points'></a>
### Points `property` [#](#P-MarkSFrancis-Drawing-Shapes-Polygon-Points 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The corners in this [Polygon](#T-MarkSFrancis-Drawing-Shapes-Polygon 'MarkSFrancis.Drawing.Shapes.Polygon')

<a name='P-MarkSFrancis-Drawing-Shapes-Polygon-SidesCount'></a>
### SidesCount `property` [#](#P-MarkSFrancis-Drawing-Shapes-Polygon-SidesCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of sides in this [Polygon](#T-MarkSFrancis-Drawing-Shapes-Polygon 'MarkSFrancis.Drawing.Shapes.Polygon')
