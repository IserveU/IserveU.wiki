We follow the [PSR-2](http://www.php-fig.org/psr/psr-2/) coding standard and the PSR-4 autoloading standard.

### PHPDoc

Below is an example of a valid Laravel documentation block. Note that the @param attribute is followed by two spaces, the argument type, two more spaces, and finally the variable name:


    /**
    * Register a binding with the container.
    *
    * @param  string|array  $abstract
    * @param  \Closure|string|null  $concrete
    * @param  bool  $shared
    * @return void
    */
    public function bind($abstract, $concrete = null, $shared = false)
    {
        $aVariableName = "Thing";
        $aNewClassInstance = new ClassName;
    }
