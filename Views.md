# Views
Views are structured HTML pages, that are used to render what end-user sees.\
**Every view uses twig as template engine and must be structured accordingly to twig standards.**

### Example
```php
/* app/controllers/IndexController.php */
public function index() {
  // First parameter which view to load, second is optional data array
  $this->view('index', ['title' => 'My title', 'content' => 'Lorem ipsum ...']);
}


/* resources/views/index.php */
<html>
  <head>
  <title>{{ title }}</title>
  </head>
  <body>
    <p>{{ content }}</p>
  </body>
</htm>
```

***


# Twig documentation
[Twig designer documentation](https://twig.symfony.com/doc/1.x/templates.html)


***
