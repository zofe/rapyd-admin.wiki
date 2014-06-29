# DataForm - creating custom fields

To use your custom field on DataForm/DataEdit you need to specify the class namespace
```php
$form->add('hexcolor','Color','\MyNameSpace\Fields\Colorpicker');
```
This class:
- must extend **\Zofe\Rapyd\DataForm\Field**
- this class must have at least a property "type" for example $type = 'colorpicker';
- in this class you should override _build()_ method  to fill _$this->output_   based on  field 'status'
(field status is a property that dataform share with fields,  it can be: "show,create,modify, hidden")
- you can override (if needed): _getValue()_ and _getNewValue()_ to fill _$this->value_  and _$this->new_value_  
by default _$this->value_  is filled by the value stored in the db  and _$this->new_value_ will be the new value on save (is a little more complicated but you get the idea).

Most of time if field is "simple" (doesn't require transformations) you need only to override build().
Like this one:
https://github.com/zofe/rapyd-laravel/blob/master/src/Zofe/Rapyd/DataForm/Field/Redactor.php
