```php
    function get_variable_name(&$var, $scope = NULL) {
       if (NULL == $scope) {
          $scope = $GLOBALS;
       }
 
       $tmp  = $var;
 
       $var   = "tmp_exists_" . mt_rand();
 
       $name = array_search($var, $scope, TRUE);
 
       $var   = $tmp;
 
       return $name;
    }
```