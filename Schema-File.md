## Overview
The schema-file contains the structure and meta-data necessary to validate an array.
## Example
Some examples to showcase the schema file
### simple schema
``` json
{
   "name":{
      "type":"string"
   }
}
```
Every key needs a type, to specify the expected type, string is this case.
With this schema you expect an array with a key of 'name' and a string value.
```php
array('name' => 'Alice'); // this will validate against the above schema
array('name' => true);    // this will not validate against the above schema, since we expect a string, but a boolean is provided
array('name' => null);    // is also valid
array();                  // is valid as well
```
The last 2 arrays are valid, because by default a key can be null and is not required. However you can change the behavior. 
### specify the schema
You can further specify the expected value by using properties. There a 2 kinds of properties. Universal and specific properties.
Universal Properties can be used for every Type, specific only for ... specific ... types ^^'.<br>
[Here](https://github.com/ZimTis/ArrayValidation/wiki/Properties) a complete list of all properties.
``` json
{
   "name":{
      "type":"string",
      "required":true,
      "length":3
   }
}
```
``` php
array('name' => 'Alice'); // this will not validate, because now we expect a string that is exactly 3 characters long
array();                  // not valid as well, now the array must have a name key
array('name' => null);    // is still valid
```
### nested Schema
You can build a tree of Elements to validate complex structures.
// create a image
```json
{
   "name":{
      "type":"string"
   },
   "position":{
      "lat":{
         "type":"double"
      },
      "lng":{
         "type":"double"
      }
   }
}
```
```php
array('name' => 'Alice',
      'position' => array('lat' => 52.516269,
                          'lng' => 13.378205));
```
The above array is valid, according to the schema.
#### limitations
```json
{
   "name":{
      "type":"string"
   },
   "position":{
      "type":{
         "type":"double"
      }
   }
}
```
In this case, the position will not be a nested schema, since it contains a type-key. The type-key acts as a keyword to notate a KeyValidation