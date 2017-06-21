#### **Pass_test_required Library** ####

This library is used to restrict access to authorized users if not pass test with method "test", redirects to "main" if restriction is false, but can configure. 

###### HOW TO USE ######

Load library in your controller, not load library in /application/config/autoload.php. Load library in the controllers needing.

in your controller

```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        // Load libray in "construct" function to use.
        $this->load->library("pass_test_required");
    }

    function hello()
    {
        // Restricts access view if no pass test
        $this->pass_test_required->test($this->_test());
        // put your code to view after this line
    }

    private function _test()
    {
        return TRUE;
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
        $this->load->library("pass_test_required");
    }

    function hello()
    {
        // Restricts access view if no pass test
        $this->pass_test_required->test($this->_test(), $redirect_to = "main_page");
        // put your code to view after this line
    }

    private function _test()
    {
        return TRUE;
    }
}
```