## Install in Laravel 4.* and 5.0

To `composer.json` add:  
`"zofe/rapyd": "1.3.*"` for Laravel 4 
`"zofe/rapyd": "2.0.*"` for Laravel 5 


In `app/config/app.php` (Laravel 4) or `config/app.php` (Laravel 5) add:  
`'Zofe\Rapyd\RapydServiceProvider',`

then run: `$ composer update zofe/rapyd`.


## Publish & override configuration and assets

You can quickly publish the configuration file (to override something) 
by running the following Artisan command.  

Laravel 4

    $ php artisan config:publish zofe/rapyd  
    $ php artisan asset:publish zofe/rapyd


Laravel 5

    $ php artisan vendor:publish  
    

You need also to add this to your views, to let rapyd add runtime assets:

```html
<head>
...
<link rel="stylesheet" href="//netdna.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
<script src="http://code.jquery.com/jquery-1.10.1.min.js"></script>
<script src="//netdna.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js"></script>

{{ Rapyd::head() }}  for L4   
{!! Rapyd::head() !!}  for L5

</head>
```
note: widget output is in standard with __Boostrap 3+__, and some widget need support of __JQuery 1.9+__
so be sure to include dependencies as above

A better choice is to split css and javascipts and move javascript at bottom, just before body to speedup the page,
you can do this with:

```html
<head>
  ...
<link rel="stylesheet" href="//netdna.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
{!! Rapyd::styles() !!} 
</head>
....

    <script src="http://code.jquery.com/jquery-1.10.1.min.js"></script>
    <script src="//netdna.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js"></script>
   {!! Rapyd::scripts() !!}
</body>
```


