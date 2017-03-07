Welcome to the scape wiki!

# Introduction

"scape" is a PHP framework for PHP artisans, created and maintained by [Narayan Bhandari](http://www.narayan.id.au/). It is designed using OOP and I promise to follow this pattern for any future developments. 

## Where to start 

Looking at framework may look different at first but lets make it easy. Just remember:
### Every file has 'sc' prefix
I have tried to followed [PHP-Fig](www.php-fig.org/) and I love them what they say. Despite of their advise, I have put 'sc' prefix in all php files. for example scViewModel.php would have class ViewModel and class DatabaseHandler can be found in scDatabaseHandler.php

### scInit.php: what is this file contains?

Framework initialisation file is scInit in scape. It is located in /scape/ and contains vital information including autoloader and basic functions. 
* Change HOME_PATH value to location of framework. For example: if www.planetonnet.com/scape, then value would be http://planetonnet.com/scape/
* Change title and copyright values to represent your ownership in your site.

### Where should I start Developing

Development folder is app folder and have following environment for default load as an example. Further it can be edited to meet developer needs fulfilling url expectation. Read comment in .htaccess for more url formatting 

App: home
controller: HomeController extends BaseController, file scHomeController.php in "scape\app\controller" 
view:  HomeView extends View, file scHomeView.php in "scape\app\view\home"
model: HomeModel extends Model, file scHomeModel.php in "scape\app\model"

Do not like directory layout. Review Route, file scRoute.php in "scape/source/scape"
