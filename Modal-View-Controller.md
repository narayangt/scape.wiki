# Modal-View-Controller

As many other framework, scape use MVC and suggest developer to use following steps carefully.

## Modal
Any developer may define their model ClassNameModel extend Modal and filed scClassNameModel.php and place them in "scape/app/model"
In scape Model is unaware of neither view nor controller. But has method $model->getDataModel(): DataModel, which controller can access and pass to view. 
## View
Any developer may define their view ClassNameView extend View and filed scClassNameView.php and place them in "scape/app/view/appName" where appName is same name as controller. 
In scape view is unaware of neither controller nor model. But has method $view->render(DataModel $data), which controller can call and pass DataModel from Model. 

## Controller
Any developer may define their controller ClassNameController extend BaseController and filed scClassNameController.php and place them in "scape/app/controller/" where ClassName becomes app name and should create dir className in "scape/app/view/className" and contains all the view including default view ClassNameView as file scClassNameView.php. 
In scape, Controller initialise it's own model  and get DataModel by invoking $controller->getDataModel():DataModel{}.


## Route

Route class take all request and depending on request it initialises controller (controller initialises it's corresponding model) and view. If error occurred during view and controller initialisation, request will be redirected to /error/error404, which is default error page.

## index.php

All request are directed to index from .htaccess file. Index use Route to navigate through the user request.
---
    <?php
    /**
     * Created by PhpStorm.
     * User: narayanbhandari
     * Date: 8/2/17
     * Time: 5:08 PM
     */

    include_once("SCAPE/scInit.php");
    use SCAPE\source\scape\Route;

    $controller =request("controller","get","home");   // module ie: HomeController name
    $view       =request("view","get",$controller);    // view name to render output
    $action     =request("action","get");              // action to call on controller otherwise nothing will called
    $run= new Route($controller,$view);                // initialisation complete, if failed redirected to /error/error404
    $run->call($action);                               // call $controller->$action() if exist otherwise nothing to execute
    $run->render();                                    // call view passing DataModel, a object containing [$key=>$value]

---

Done, create MVC and everything will happen as magic. 
Review app Home and Error provided to learn how to impliment MVC

