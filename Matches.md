##Use Matches in Params
    
     <?php 
     require "vendor/autoload.php";
     $router = new App\Router\Router($_SERVER["REQUEST_URI"]);
     $router->get('/posts/:id-:slug',function($id, $slug) use ($router){
        echo 'Matche '.$id.'-'.$slug;
     })->with('id','[0-9]+')->with('slug','([a-z\-0-9]+)');

