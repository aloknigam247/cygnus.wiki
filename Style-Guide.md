# Style Guide
## Class Design
* Naming and order of access specifier should be like this   
```c++
class <Name> {
    /* forward declaration of private types */
    public:
    var      /* public variables without any trailing or starting _ */
    protected:
    _var     /* protected variable starts with _ */
    private:
    __var    /* private variable starts with __ */
};
```

## Command Name
* Command names and command options should have - as sep

## Comments
* Comment style should match
```c++
/* Preferred single line comment */

// Works for small comments  

/* Multiple lines  
   comments */

/***************************************
* Decorated comments for large sections*
* Or rectangular shape decriptions     *
***************************************/
```

## File Names
The filenames should be descriptive on their own.
* **Directories:** directories name should be _ separated
* **Script files:**
  * script files should not have extensions if they are used as commands
  * script files that are included should have extensions
* **Source code files:** Source code includes c++ compilable and header files
  * compiled files should have .cpp
  * .cpp filename should be descriptive for its content, prefer to name it on Class name it has
  * header files should have .h
  * header filename should same as compiled file name
* **README:** Readme should be in ALL CAPS
* **Makefile:**
  * default makefile should be Makefile
  * other makefile filenames should end with .mk

## Function
* Function name should be camel case with first letter in lower case like `functionName`
* setter and getter method for variable var should be like this
```c++
void set_variable(<value_type>);
<return_type> get_variable() const;
```

## Header
* One header for one each cpp, with main.cpp as an exception
* Include guard is must in the header
  * MACRO should be in CAPS and starts with _
* Order of header file should be
  * header file of the module
  * system header files by <>
  * project header files by ""
* Header files should be in sorted order by name
* Name for internal headers should end wiht _p.h

## Indentation
* Line length should not be more than 100
* Spaces should be used in place of a tab
* Tab width should be 4
* Braces style
```c++
class SampleClass {
};

if(condition) {
}
else {
}

void function() {
}
```

## MISC
use const where possible, obviously with pi_  
prefer c++ cast

## Namespace
* Namespace name should be in lower case
* No indentation advancement for namespaces

## Type Names
* Class, Enum, Union should be in camel case with first upper case letter
* Pointers and references should be with a type like `type* type&`

## Variable Names
* variables names should be in snake_case
* parameter name should start with p and indicate in/out behaviour like this `pi_var, po_var, pio_var`
* constant/macro/enums should be in ALL_CAPS and _ as separator _
* static var should end with _ like `static int var_;`

***

## _Readable code is better than compact code_