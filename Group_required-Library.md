#### **Group_required Library** ####

This library is used to restrict access to authorized users if have not group or groups. Contain two methods **has_group** and **has_groups**; the first, restricts access if you have not group; the last, restricts access if you have not groups, one and more groups. The two methods redirects to **main** if restriction is false, but can configure. 

###### HOW TO USE ######

Load library in your controller, **not load library in /application/config/autoload.php**. Load library in the controllers needing.

in your controller

```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function to use.
        // $this->load->library("group_required");
    }

    function hello()
    {
        // The are evaluates group of table "auth_group"
        $this->group_required->has_group($group = "ADMIN");
        // or use "has_groups" to restrict access authenticated users have not groups (one and mores)
        // $groups = array("ADMIN", "group2");
        // $this->group_required->has_groups($groups);
        // put your code to view after this line
    }
}
```

user advanced

```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function to use.
        // $this->load->library("group_required");
    }

    function hello()
    {
        // The are evaluates group of table "auth_group"
        $this->group_required->has_group($group = "ADMIN", $redirect_to = "main_page");
        // or use "has_groups" to restrict access authenticated users have not groups (one and mores)
        // $groups = array("ADMIN", "group2");
        // $this->group_required->has_groups($groups, $redirect_to = "main_page");
        // put your code to view after this line
    }
}
```