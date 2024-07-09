# The Trouble with MATLAB Packages

Packages are an essential way of [managing namespaces](https://www.mathworks.com/help/matlab/matlab_oop/namespaces.html) in MATLAB.





- Cannot change package directory structure without revising the code.  The entire package path must be used when referencing a function, and there are few exceptions to this. There are exceptions to this, but each has a disadvantage.  This is a major disadvantage of MATLAB packages as compared to other programming languages.

  - Package deficiencies
  - package import and :  Note that all of these require a definition within each function context that the shortcut is desired in. If you have many small functions, this may not be worth it.
    - Import statement. Needed peer function, and (used to) break find function definition
    - Create alias. Similar to import statement, but you can trace the definition this way.
    - Put static functions in a class.  If you make an instance of the class, you can use it to access these member functions without using the entire package path.




MATLAB Packages

**MATLAB**'s unique approach of requiring imports within each function makes it distinct from other languages where imports are typically file-wide or module-wide.

This approach can lead to more modular code but also to repetitive import statements.

The need to specify the full package path without imports can make code less readable if not managed properly.

**MATLAB lacks the ability for sibling functions and methods within the same file to call each other without specifying the full namespace unless an import statement is used within each local context.**

- **Comment**: This is relatively unique to MATLAB. In other languages like Java, Python, C++, and C#, sibling functions and methods within the same package or module can typically call each other directly without the need for specifying the full namespace or package path.



Comment on Uniqueness:

- **Unique to MATLAB**: The need for imports within each local context or the use of full package paths is relatively unique to MATLAB. Other languages allow sibling functions and methods within the same package, module, or namespace to call each other directly without such requirements. This difference can impact the structure and readability of MATLAB code compared to code written in languages like Java, Python, C++, or C#.



Even in the case of methods of the same class, referencing another static method would require the full package path in every call

```
+myPackage
  @MyClass
    MyClass.m
```

```MATLAB
classdef MyClass
    methods (Static)
        function method1()
            disp('Static Method 1 called');
            % Calling another static method in the same class
            myPackage.MyClass.method2();
        end

        function method2()
            disp('Static Method 2 called');
        end
    end
end

```







## Work arounds



### Calling functions in packages

package import and :  Note that all of these require a definition within each function context that the shortcut is desired in. If you have many small functions, this may not be worth it.

- Import statement. Needed in every function, and (used to) break find function definition
- Create function alias. Similar to import statement, but you can trace the definition this way.
- Put static functions in a class.  If you make an instance of the class, you can use it to access these member functions without using the entire package path.
- This is more of a hack, but could counter the requirement to import in every function context.  If functions are part of a class, and that class has member variables which are either function aliases or a class object, it could allow any number of class methods to access methods of a class in another namespace.  The implementation must avoid accidental recursion. It is a bit of a hack. However, it is perhaps the only way of setting the namespace path ONCE in a file, and using it in an unlimited number of functions.
