##Invoke Params
*index.php*

    <?php
      require "vendor/autoload.php";
      $router = new App\Router\Router($_SERVER["REQUEST_URI"]);
      $router->get('/posts/:id','Blog#edit');
    ?>

*BlogController.php*
     
    <?php 
     
     namespace App;
     
     class BlogController{
     
       public function edit($id){
         echo  $id;
       }   
          
     }

*UrlAccess*
     
     localhost/site/posts/128