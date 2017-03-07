
Every property a type can wish for.

##universal properties

| proeprty | type | description | default | optional |
| --- | --- | --- | --- | --- |
| required | boolean | if set to true, the array must have this value | false | true |
| nullable | boolean | if set to true, this value can be null | true | true |
| callable | callable | provides a custom function for extra validation<br>for further information, see [callable](https://github.com/ZimTis/ArrayValidation/wiki/Callable) wiki-page | null | false |

##String

| proeprty | type | description | default | optional |
| --- | --- | --- | --- | --- |
| minLength | integer | sets the minimal length of the expected string<br>can't be used with length<br>must be smaller or equal than maxLength | \- | true |
| maxLength | integer | sets the maximal length of the expected string<br>can't be used with length<br>must be bigger or equal than minLength | \- | true |
| length | integer | sets the excat length of the expected string<br>can't be used with minLength or maxLength | \- | true |
| trimmed | boolean | true, the expected string must be trimmed | false | true |
| startWith | string | sets the expected first characters of the expected string | \- | true |
| endWith | string | sets the expected last characters of the expected string| \- | true |
| oneOf | string[] | sets excepted values<br> if set, it overrides every type specific property<br>must contain at least one item | \- | true |

**startWith** and **endWith** can't vialate the length restrictions set by **minLengt**, **maxLengt** or **length**. Also it doesn't overwrite the **trimmed** property.

##Integer

| proeprty | type | description | default | optional |
| --- | --- | --- | --- | --- |
| min | integer | sets the lower border for the expected integer<br>must be smaller than max | \- | true |
| max | integer | sets the upper border for the expected integer<br> must be bigger than min | \- | true |
| oneOf | integer[] | sets excepted values<br> if set, it overrides every type specific property<br>must contain at least one item | \- | true |

##Boolean

Booleans doesn't need properties.

##Float/Double

| proeprty | type | description | default | optional |
| --- | --- | --- | --- | --- |
| min | integer/float | sets the lower border for the expected float<br>must be smaller or equal than max | \- | true |
| max | integer/float | sets the upper border for the expected float<br> must be bigger or equal than min | \- | true |
| oneOf | float[]| sets excepted values<br> if set, it overrides every type specific property<br>must contain at least one item | \- | true |

##Array

| proeprty | type | description | default | optional |
| --- | --- | --- | --- | --- | 
| item | array | contains a description of allowed items of the array see array in wiki | \- | false |
| maxLength | integer | sets the upper border for allowed item count<br> must be bigger than minLength<br>must be bigger than 0<br>can't be used with length | \- | true |
| minLength | integer | sets the lower border for allowed item count<br> must be smaller than maxLength<br>must be bigger or equal 0<br>can't be used with length | \- | true |
| length | integer | sets the expected item count of the expected array<br>can't be used with minLength or maxLength<br>must be bigger than 0 | \- | true |