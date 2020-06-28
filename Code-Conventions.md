Code convention rules (proposal):
* No single-statement if's/for's spanning multiple lines!!
* camelCase for arguments, local variables and member fields, PascalCase for class- and method-names
* * properties are PascalCase? (ie. Coord.cs)
* * private fields are prefixed with underscore
* Member variables at top of class, static ones at very top
* Interface's are prefixed with I (ie. IDog)
* no requirement to document with xml-comments


VS options (use defaults):
* Indent is 4 spaces (vs default)
* * Breaking a statement into multiple lines adds 2 indents (vs default)
* * * Except if its ie. is an array, then it only adds 1 indent (vs default) **highlighted as a possible change?**
* curly-brackets appear on next line (vs default)
 * As a result, writing 'else' takes 3 lines (vs default)
