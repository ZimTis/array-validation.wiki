Here we want to create a schema that allows us to accept an ```array```. To recap, we look at a simple schema.
```json
{
   "name":{
      "type":"string"
   }
}
```
Again, we accept a ```string```. But know we also want to accept an ```array``` of ```strings```.
```json
{
   "name":{
      "type":"string"
   },
   "favorites":{
      "type":"array",
      "item":{
         "type":"string"
      }
   }
}
```
For the ```type``` ```array```, the property ```item``` is required. Item contains itself a ```type```. You can specify this type the same way you would every other. [Here](https://github.com/ZimTis/ArrayValidation/wiki/Properties) a list of all properties.