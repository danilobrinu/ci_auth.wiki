#### **Login_required Library** ####

This library is used to restrict access to unauthenticated users, and the redirects to **main**. But, can configure.
If used to restrict views, in where need authentication. 

###### HOW TO USE ######

Load library in your controller, **not load library in /application/config/autoload.php**. Load library in the controllers needing.

in your controller


```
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

```
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function, if your need restrict all views
        // $this->load->library("login_required", $redirect_to = "login_page");
    }

    function hello()
    {
        // if only need restrict view, load library in your view
        $this->load->library("login_required", $redirect_to = "login_page");
        // put your code to view after this line
    }
}
```
