## How to include a language file
We covered in this article [[How to create or edit a Language file]], but what if we just created one and we want to include/add it to our project, controller or page? Just follow these steps:

1. Open any controller that you have created
2. Be sure that your controller extends from the parent class Controller
3. Load the language file calling `parent::loadLang` and providing a name as a parameter. See the example below.

```
class MyClass extends Controller
{
    /**
     * Constructor
     */
    public function __construct()
    {
        parent::__construct();

        // load Language
        parent::loadLang('my_language_file');
    }
}
```
Notice that you won't need to add _lang.php, that will be done for you. Just be sure that your file name matches the file that you created under application/languages. In this case **my_language_file**_lang.php

