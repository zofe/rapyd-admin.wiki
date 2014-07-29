There is not only {{ $form }} to show your form.
If you need to customize something, wrap fields, grouping elements etc..
you can use partial rendering. See below


### customize form in view

 There is not only {{ $form }} to show a form, if you need to customize something: wrap fields, grouping elements etc..
 Simply call build method:
 ```php
     ...
     $form->build();
     View::make('article', compact('form'))
 ```
 then in the view you can use something like this:
 
```php
   #article.blade.php
    {{ $form->header }}

        {{ $form->message }} <br />

        @if(!$form->message)
        
            Title:  {{ $form->field('title') }}<br /> 
            Body:  {{ $form->field('body') }}
            ...
            
        @endif

    {{ $form->footer }}
```

| Attribute or method            | Output or content                                           |
| ---------------------------    | ----------------------------------------------------------- |
| $form->header                  | form open and header buttons                                |
| $form->footer                  | footer buttons and form close                               |
| $form->message                 | show if present a succes/confirmation message               |
| $form->fields                  | array of fields  (to do a @foreach)                         |
| $form->field('fieldname')      | field instance, used without property it show field output  |
| $form->error                   | error string containing all errors                          |
| ..field('fieldname')->messages | array of error messages for current field                   |
| ..field('fieldname')->message  | string with all error messages for current field            |
|                                |                                                             |
| $form->open                    |  form open (it's contained in "header")                     |
| $form->close                   |  form close (it's contained in "footer")                    |
| $form->button_container        |  array of buttons (it's contained in both header & footer)  |

A full demo
http://www.rapyd.com/rapyd-demo/styledform