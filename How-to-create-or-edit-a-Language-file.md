To create or edit a language file you must follow certain steps

1. Navigate through your project to find the directory application/languages
1. Then determine the specific language folder wether it could be Spanish, English or any other language.
1. In that directory you can create a new language file or edit one of the provided. To create a new language file set its name with the following format {name_that_you_want}_lang.php Ex.: **overview_lang.php**
Language files must always follow this format
```
<?php
$lang = [
    // a comment 
    'language_line' => 'This is a language line',
    'two_dimensional_langs' => [
        'line_one' => 'Line one',
        'line_two' => 'Second line',
    ],
];

/* end of my_language_lang.php */
```
Always start your files with **<?php** and end them with a comment specifying the language name and an empty line


This document is valid as of: **30 October 2019**  
Valid as of: **v3.1.0 Beta 3**  
Last update: **19 August 2020**  