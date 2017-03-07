Welcome to the scape wiki!

# Introduction

"scape" is a PHP framework for PHP artisans, created and maintained by [Narayan Bhandari](www.narayan.id.au). It is designed using OOP and I promise to follow this pattern for any future developments. 

## Where to start 

Looking at framework may look different at first but lets make it easy. Just remember:
### Every file has 'sc' prefix
I have tried to followed [PHP-Fig](www.php-fig.org/) and I love them what they say. Despite of their advise, I have put 'sc' prefix in all php files. for example scViewModel.php would have class ViewModel and class DatabaseHandler can be found in scDatabaseHandler.php

### scInit.php: what is this file contains?

Framework initialisation file is scInit in scape. It is located in /scape/ and contains vital information including autoloader and basic functions. 
* Change HOME_PATH value to location of framework. For example: if www.planetonnet.com/scape, then value would be http://planetonnet.com/SCAPE/
* Change title and copyright values to represent your ownership in your site.

