# `Cygnus Release Plan`

## Cygnus 1.0
This is a stable release.
* Release on Ubuntu store.
* Documentation is ready to publish.
* Performance comparisons with flex, bison and cscope.
* Support for advanced regex.
* Dedicated logo and UI theme.

### Cygnus 1.0-beta
This beta release has advanced features of alpha release with better testing and performance comparisons. It set the stage for the final release.
* Negative testing covered
* Performance stats for comparisons between commits.
* Unit Under Test ability to specify which unit is tested in which test case.
* Parsing now implemented for other parsers like SLR, CLR, LALR, GLR etc.
* Database optimisations
* Shell-like query language support which provides minimal operations like name matching.
* Grammars can be now read from files.

### Cygnus 1.0-alpha
This is a basic POC release which implements the very basic functionality of Cygnus.
* Inbuilt lexer that supports regex operators: ?, . ,*
* Inbuilt parser is written based on LR(0) grammar.
* Text-based database that contains information in the simplest format possible.
* It prints the database on the console with the file name and line number only.
* Supports only C type declarations whose grammar is hardcoded in the source code.
* Basic documentation needed for documentation is provided in source code.
* Testing includes
  * Unit testing
  * Functional testing
  * Code coverage testing
  * Memory leaks testing
  * Basic source code styling testing
  * Documentation testing
  * Static lint testing
* CI produces basic information on the testing status.