#### **Login_required Library** ####

This library is used to restrict access to unauthenticated users, and the redirects to **main**. But, can configure.
If used to restrict views, in where need authentication. 

###### HOW TO USE ######

Load library in your controller, **not load library in /application/config/autoload.php**. Load library in the controllers needing.

in your controller


```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function, if your need restrict all views
        // $this->load->library("login_required");
    }

    function hello()
    {
        // if only need restrict view, load library in your view
        $this->load->library("login_required");
        // put your code to view after this line
    }
}
```
use advanced

```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function, if your need restrict all views
        // $config = array("redirect_to" => "login_page");
        // $this->load->library("login_required", $config);
    }

    function hello()
    {
        // if only need restrict view, load library in your view
        $config = array("redirect_to" => "login_page");
        $this->load->library("login_required", $config);
        // put your code to view after this line
    }
}
```