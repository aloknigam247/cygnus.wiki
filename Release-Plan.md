# `Cygnus Release Plan`

## Cygnus 1.0

### Cygnus 1.0-beta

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