#### **Auth Library** ####

This library contains three methods, these methods are ***authentication, login and logout***.

* The **authentication** method authenticates the user and returns an array of user data to be used in the session. 

> Note: **password is encrypt (sha1) and compare with password field of auth_user table, create user with password encrypt sha1**


* The **login** method creates a session with the data returned by the **authentication** method. Default redirects to **admin_site**, but can configure.


* The **logout** method destroy session created by the **login** method. Default redirects to **admin_site/login** , but can configure.


###### HOW TO USE ######

Load the **Auth** library in your controller or **/application/config/autoload.php**. I recommended load library in **/appplication/config/autoload.php** to use all time.

In your controller

```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class My_controller extends CI_Controller {
    
    function __construct() {
        parent::__construct();
        $this->load->library("auth");
    }
}
```

in /application/config/autoload.php


```php
<?php  if ( ! defined('BASEPATH')) exit('No direct script access allowed');
.....
$autoload["libraries"] = array("auth"); // line 55
....
}
```
Using "Auth" Library 


```php
<?php  if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class Auth_users extends CI_Controller {
    
    function __construct() 
    {
        parent::__construct();
        $this->load->library("auth");
    }

    function login()
    {
        if($_SERVER["REQUEST_METHOD"] == "POST")
        {
            $username = $this->input->post("username");
            $password = $this->input->post("password");
            
            $user = $this->auth->authenticate($username, $password);

            $this->auth->login($user);
        }
        else
        { 
            $this->load->view("form_login.html");
        } 
    }

    function logout()
    {
        $this->auth->logout();
    }
}
```

use advanced


```php
<?php  if ( ! defined('BASEPATH')) exit('No direct script access allowed');

class Auth_users extends CI_Controller {
    
    function __construct() 
    {
        parent::__construct();
        // if you load auth library in /application/config/autoload.php 
        // , not need this $this->load->library("auth"); 
        $this->load->helper("url");
    }

    function login()
    {
        if($_SERVER["REQUEST_METHOD"] == "POST")
        {
            $username = $this->input->post("username");
            $password = $this->input->post("password");
            
            $user = $this->auth->authenticate($username, $password, $others_parameters = array("msg" => "Hello World!."));

            // $user["username"], $user["is_active"], $user["is_staff"] and $user["is_superuser"] 
            // and others parameters passed.           

            if($user["is_active"] == TRUE)
            {
                $this->auth->login($user, $redirect_to = "user_page");
            }
            else
            {
                redirect($redirect_to = "login_page");
            }
        }
        else
        { 
            $this->load->view("form_login.html");
        } 
    }

    function logout()
    {
        $this->auth->logout($redirect_to = "logout_page");
    }
}
```
