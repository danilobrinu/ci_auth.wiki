#### **Permission_required Library** ####

This library is used to restrict access to unauthorized users if have not permission or permissions. Contain two methods **has_permission** and **has_permissions**; the first, restricts access if you have not permission; the last, restricts access if you have not permissions, one and more permissions. The two methods redirects to **main** if restriction is false, but can configure. 

###### HOW TO USE ######

Load library in your controller, **not load library in /application/config/autoload.php**. Load library in the controllers needing.

in your controller

```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function, if your need restrict all views
        // $this->load->library("permission_required");
    }

    function hello()
    {
        // if your need restrict view
        $this->load->library("permission_required");
        // The are evaluates permission with field "codename" of table "auth_permission"
        // user "has_permission" to restrict access authenticated users have not permission (one)
        $this->permission_required->has_permission($permission = "add_user"); 
        // or use "has_permissions" to restrict access authenticated users have not permissions (one and mores)
        // $permissions = array("add_user", "change_user");
        // $this->permission_required->has_permissions($permissions);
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
        // Load libray in "construct" function to use.
        // $this->load->library("permission_required");
    }

    function hello()
    {
        // The are evaluates permission with field "codename" of table "auth_permission"
        $this->permission_required->has_permission($permission = "add_user", $redirect_to = "main_page");
        // or use "has_permissions" to restrict access authenticated users have not permissions (one and mores)
        // $permissions = array("add_user", "change_user");
        // $this->permission_required->has_permissions($permissions, $redirect_to = "main_page");
        // put your code to view after this line
    }
}
```