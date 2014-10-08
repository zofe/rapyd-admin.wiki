DataForm is a form builder, you can add fields, rules and buttons.  
It will build a bootstrap form, on submit it  will check rules and if validation pass it'll store new entity.  

```php
//start with empty form to create new Article
$form = DataForm::source(new Article);
   
//or find a record to update some value
$form = DataForm::source(Article::find(1));

//add fields to the form
$form->add('title','Title', 'text'); //field name, label, type
$form->add('body','Body', 'textarea')->rule('required'); //validation
   
//some enhanced field (images, wysiwyg, autocomplete, etc..):
$form->add('photo','Photo', 'image')
     ->move('uploads/images/')
     ->preview(80,80);
$form->add('body','Body', 'redactor'); //wysiwyg editor
$form->add('author.fullname','Author','autocomplete')
      ->search(array('firstname','lastname'));
$form->add('categories.name','Categories','tags'); //tags field
   
//you can also use shorthand methods, add{Type}(...
$form->addText('title','Title'); //field name, label
$form->addTextarea('body','Body')->rule('required');

//you can also use smart syntax, ->{type}(... ): 
$form->textarea('title','Title'); 
$form->autocomplete('author.name','Author')
     ->search(array('firstname','lastname'));

//can also support readonly 
$form->addText('nickname','Nickname')->mode('readonly');

//then a submit button
$form->submit('Save');

//at the end you can use closure to add stuffs or redirect after save
$form->saved(function() use ($form)
{
    $form->message("ok record saved");
    $form->link("/another/url","Next Step");
});

return View::make('article', compact('form'));
//or 
return $form->view('article', compact('form'));
```

```php
   #article.blade.php
  {{ $form }}
```

 note: DataForm can also work without entity, just as Form builder, use __DataForm::create()__ instead of DataForm::source in this case:

```php
$form = DataForm::create();
$form->text('title','Title'); 
$form->textarea('body','Body')->rule('required');
$form->submit('Save');

$form->passed(function() use ($form)
{
    dd(Input::all());
});

return View::make('article', compact('form'));
```

### customize field position

you can group fields, change position  etc.. directly in the view:
https://github.com/zofe/rapyd-laravel/wiki/Custom-Form-Layout

### redirect on success

note: if you need a _redirect_ you should use $form->view method instead View::make.