# Create Validator

    <?php
        require_once 'vendor/autoload.php';
    
        use zimtis\arrayvalidation\Validator;
    
        $validator = new Validator;

# loading schema file

    $validator->addSchemaValidation('schema.json');

The above code creates a new Validation. You can later revere to it by the filename, 'schema' in this case. If you want to specify a name use:

    $validator->addSchemaValidation('schema.json', 'name');