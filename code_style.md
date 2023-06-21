* Limit characters per line to 120
    * This is graphical software, so developers are bound to have a screen big enough for 120 characters, but more than that is too hard to read
* TABs for indentation. Where impossible, 4 spaces
    * Synfig's code tends to use TABs instead of spaces, and everyone agrees that consistency is best. However some languages, like Markdown, disallow TABs
* Allow last C++ ISO standard (C++ 20)
    * Allows to take advantage of new language features. Undesired features can just be restricted. Compiler extensions should not be used to avoid vendor lock-in
* Check for errors before running functional code
    * If an error is thrown, less functional code will have ran, and it will be easier to debug