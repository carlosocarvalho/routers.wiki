##Use Route

`<?php `

 `require "vendor/autoload.php"; `

 `$router = new App\Router\Router($_SERVER["REQUEST_URI"]);`

 `$router->get('/',function(){`

   `echo 'home page';`

 `});`

 `$router->post('/posts/:id',function($id){`

   `print_r($_POST);`

`});`

`$router->run();`