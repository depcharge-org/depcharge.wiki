# The Trouble with MATLAB Packages

Packages are an essential way of [managing namespaces](https://www.mathworks.com/help/matlab/matlab_oop/namespaces.html) in MATLAB.





- Cannot change package directory structure without revising the code.  The entire package path must be used when referencing a function, and there are few exceptions to this. There are exceptions to this, but each has a disadvantage.  This is a major disadvantage of MATLAB packages as compared to other programming languages.

  - Package deficiencies
  - package import and :  Note that all of these require a definition within each function context that the shortcut is desired in. If you have many small functions, this may not be worth it.
    - Import statement. Needed peer function, and (used to) break find function definition
    - Create alias. Similar to import statement, but you can trace the definition this way.
    - Put static functions in a class.  If you make an instance of the class, you can use it to access these member functions without using the entire package path.

  

## Work arounds



### Calling functions in packages

package import and :  Note that all of these require a definition within each function context that the shortcut is desired in. If you have many small functions, this may not be worth it.

- Import statement. Needed peer function, and (used to) break find function definition
- Create alias. Similar to import statement, but you can trace the definition this way.
- Put static functions in a class.  If you make an instance of the class, you can use it to access these member functions without using the entire package path.
