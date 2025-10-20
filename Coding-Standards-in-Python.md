# CODE LAYOUT

## Indentation: Tabs or Spaces?

Spaces are preferred over tabs as the indentation method. Each indentation level should use **4 spaces**. Spaces and tabs should never be mixed in Python.

Only use tabs to maintain consistency with previously written code that already uses tabs. 


## Maximum Line Length

All lines should have a maximum length of **79 characters**. For verbose blocks of text like comments or docstrings, the limit should be 72 characters.

This is to ensure that default wrapping does not break the visual structure of the code, in the event that you have several files or file versions opened adjacently which reduces your window size.

For teams that require a longer line limit, they can increase it up to 99 characters, with comments and docstrings still being limited to 72.
To wrap long lines, you can use parentheses, brackets or braces to imply line continuation over multiple lines. The continued line should be indented accordingly.


## Line Break Before or After Binary Operator

You can break before or after a binary operator as long as the convention is consistent locally, but for better code readability, it is suggested to break lines **before** binary operators so that all operators appear on the same column on the screen.


## Blank Lines

Top-level function definitions and class definitions are surrounded by two blank lines.

Method definitions inside a class are surrounded by a single blank line.

Extra blank lines can be used sparingly inside functions to imply logical sections within them. You can also use blank lines to separate related functions into groups.


## Source File Encoding

Python code should always use UTF-8 encoding. No encoding declaration is needed.

All identifiers must use ASCII-only characters, and should use English words when possible.


## Imports

Imports should not be on the same line like this:
> **Wrong**:
> import sys, os

Rather they should be on separate lines:
> **Correct**:
> import os  
> import sys

However, this works as well:
> **Correct**:
> from subprocess import Popen, PIPE

Imports go at the top of the file, where they are preceded by only module comments and docstrings, and followed by module globals and constants. 

Each group of import should be separated by a single blank line in-between.

Absolute imports are preferred over explicit imports due to better readability and error message handling. However, explicit imports are also allowed in cases where absolute imports are too wordy.

Absolute import example:
> import mypkg.sibling  
> from mypkg import sibling  
> from mypkg.sibling import example  

Explicit import example:
> from . import sibling  
> from .sibling import example  


## String Quotes

Both single-quoted and double-quoted strings are usable in Python.
 
The suggestion is to pick one and stick to it for consistency.


## When to Use Trailing Commas

It is mandatory to use trailing commas when making a single-element tuple like this:  
FILES = ('setup.cfg',)  

Trailing commas are useful in version control systems where a list of values, arguments or imported items is mutable in size, i.e., can grow over time. Each element in the list goes on a line by itself followed by a trailing comma, and the closing parenthesis goes on the next line like this:  

    FILES = [  
        'setup.cfg',  
        'tox.ini',  
    ]  


## Comments

Comments should be kept up-to-date.

Comments should be clear, easily understandable and in complete sentences.
 
The case of identifiers (lower or upper case) should never be changed when mentioned in comments.

**Block Comments:**  
Block comments apply to the code that follows them, and should be at the same level of indentation as that code. Each line of text inside a block comment starts with a #, even paragraph-separating lines contain a single #. There is a single-space separation between the text and the starting # of each line.

**Inline Comments:**  
Inline comments, i.e. comments on the same line as a statement, are often unnecessary and distracting, and should be used sparingly. There should be at least two spaces between an inline comment and a statement, and the comment should start with a # followed by a single space.

**Documentation Strings:**  
All public modules, functions, classes and methods should have corresponding docstrings.  
While docstrings are not necessary for private/protected methods, there should be a comment right after the method definition line to describe the method’s functionality.  
For multi-line docstrings, the starting triple quotes are on the same line as the documentation text, while the ending triple quotes should be on a line alone without any text next to it.  
However, for single-line docstrings, the ending triple quotes should be on the same line. 

# Naming Conventions 

Naming Conventions include Override Principle,How to Write Descriptive Naming style,Which names to avoid,How to write package and module Names ,Class names , Variable Names,Function and method Arguments,also how to design inheritance

## Overriding Principle
Name should reflect how objects are used , not how they are implemented.internal Consistency is more important than strict adherence
Example : 

                  Good :  Name Describe purpose
                  total_student = 50 
                  
                  Bad : Name describe implementation details
                  counter_variable_for_students = 50

## Descriptive Naming Styles

 * single lowercase letter : b . Only use in small loops . 
   Example : for i in range(5)
 * single Uppercase letter : B .it is Rarely Used
 * lowercase words : use for variable names . 
   Example : count = 10
 * lower_case_with_underscores : Commonly used for function and variables . 
   Example : def get_value():
 * Uppercase words : used for short constant names .
   Example : PI = 3.14
 * Upper_case_with_underscores : used for constants . 
   Example : MAX_SPEED = 120
 * Capitalized words(pascal case) : used for Classes . 
   Example : class StudentRecord:
 * mixed case : Used only if existing code follows it . 
   Example : def getUserName():
 * _single_leading_underscore: Marks a name as internal use only.
   Example: _helper_function()
 * single_trailing_underscore_ : used in order to avoids keyword conflicts . 
   Example : class_ = "Math"
 * __double_leading_underscore : Name mangling for subclass protection . 
   Example : self.__private_var = 10
 * __double_leading_and_trailing__ : Reserved for Python system names . 
   Example :  __init__ , __str__

## Prescriptive Naming Conventions

### Names to avoid  
Single letter names like : 'l','o','I' should be avoid  as it may be confused with numbers
Example : 

                   Bad : l = 1 
                   letter 'l' is easily confused with 1 
                   
### Package and Module Names
Modules should have short, all-lowercase names. Underscores can be used in the module name if it improves readability. Python packages should also have short, all-lowercase names, although the use of underscores is discouraged.
Example : 
> import mymodule

> import datautils

### class Names 
Class names should normally use the CapWords(PascalCase) convention.The naming convention for functions may be used instead in cases where the interface is documented and used primarily as a callable.
Example : 

            class BankAccount : 
                       pass 
### Type Variable Names
Names of type variables should normally use CapWords preferring short names: T, AnyStr, Num. It is recommended to add suffixes _co or _contra to the variables used to declare covariant or contravariant behavior correspondingly:

                         from typing import TypeVar
                         VT_co = TypeVar('VT_co', covariant=True)
                         KT_contra = TypeVar('KT_contra', contravariant=True)

### Exception Names 
Because exceptions should be classes, the class naming convention applies here. However, we  should use the suffix “Error” on  exception names (if the exception actually is an error).
Example: 
 
          class InputError(Exception):
                 pass
### Global Variable Names
Use lower_case_with_underscores for global variables.Prefix with _ if the variable is meant for internal use only.Example :
          
                  MAX_USERS = 100      # Public constant
                  _cache = {}          # Internal use only

### Function and variable Names
Function names should be lowercase, with words separated by underscores as necessary to improve readability.Variable names follow the same convention as function names.
mixedCase is allowed only in contexts where that’s already the prevailing style (e.g. threading.py), to retain backwards compatibility.
Example : 

               def calculate_total(price_list):
                       total_sum = sum(price_list)
                       return total_sum

### Function and Method Arguments
self is used for the first argument to instance methods.cls is used for the first argument to class methods.If a function argument’s name clashes with a reserved keyword, it is generally better to append a single trailing underscore rather than use an abbreviation or spelling corruption. Thus class_ is better than clss. (Perhaps better is to avoid such clashes by using a synonym.)
Example : 

           class Student:
               def __init__(self, name, class_):
                   self.name = name
                   self.class_ = class_

### Method Names and Instance Variables

Function names should be written in all lowercase, with words separated by underscores to improve readability. A single leading underscore should be added for methods and instance variables that are intended to be non-public. When there is a need to prevent name clashes with subclasses, two leading underscores should be used to trigger Python’s name mangling mechanism. In such cases, Python automatically modifies the name by adding the class name before it. For example, if a class Foo has an attribute named __a, it cannot be accessed directly as Foo.__a, but it can still be reached as Foo._Foo__a. Generally, double leading underscores should only be applied when it is necessary to avoid name conflicts with attributes in classes that are designed to be subclassed.

### Constants

Constants are usually defined on a module level and written in all capital letters with underscores separating words. Examples include MAX_OVERFLOW and TOTAL.

### Designing for Inheritance
it to better to decide early which attributes are public or non-public.writing non public first is prefarable as it is easier to make it public later .

## public and internal interfaces

Backward compatibility guarantees apply only to public interfaces; therefore, it is essential that public and internal interfaces be clearly distinguishable. Documented interfaces are to be treated as public unless they are explicitly marked as provisional or internal. Any interface that is not documented should be regarded as internal by default.

To enhance support for introspection, each module should explicitly define the names included in its public API using the __all__ attribute. If __all__ is set to an empty list, it indicates that the module does not expose any public API.

Even when __all__ is properly defined, all internal interfaces—including packages, modules, classes, functions, attributes, or other names—should still be prefixed with a single leading underscore. An interface is also considered internal if it resides within a namespace (such as a package, module, or class) that is itself internal.

Imported names should be regarded as implementation details. Other modules must not depend on indirect access to these imported names unless such access is explicitly documented as part of the module’s public API, as seen in examples like os.path or a package’s __init__ module that deliberately exposes submodule functionality.




