# Create Validator
``` php
<?php
    require_once 'vendor/autoload.php';
    
    use zimtis\arrayvalidation\Validator;
    
    $validator = new Validator;
```
# loading schema file

Note, the path to the JSON file starts from the root of you project, not the location of your script.
``` php
$validator->addSchemaValidation('schema.json');
```
The above code creates a new Validation. You can later revere to it by the filename, 'schema' in this case. If you want to specify a name use:
``` php
$validator->addSchemaValidation('schema.json', 'name');
```