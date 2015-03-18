DataForm/Edit supports insertValue() and updateValue() to prefill values on creation and modify.
there is also an "auto" field type  that works directly on model, without output.

```php
//default checked checkbox (on creation)
$edit->add('visible','Abilitato','checkbox')->insertValue(1); 

//default values for hidden fields
$edit->add('parent_id', '', 'hidden')->insertValue($parent_id);
$edit->add('updated', '', 'hidden')->updateValue(date());

//default values for auto fields
$edit->add('parent_id', '', 'auto')->insertValue($parent_id);

//set a value directly on model without using output
$edit->set('parent_id', $parent_id, $insert = true, $update = true)
```

