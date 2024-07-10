# The Trouble with MATLAB Packages

MATLAB packages are essential for [managing namespaces](https://www.mathworks.com/help/matlab/matlab_oop/namespaces.html), but they come with several unique challenges that set them apart from package implementations in languages like Python, Java, C++, and C#.



#### Key Deficiencies

1. **Local Import Requirements**:
   - Import statements are needed within each function context where a shortcut is desired.
   - This approach leads to repetitive import statements, especially in files with many small functions.

2. **Limited Sibling Function Access**:
   - Sibling functions and methods within the same file cannot call each other without specifying the full namespace, unless an import statement is used within each local context.
   - This applies even to methods within the same class, particularly when referencing static methods.

3. **Reduced Code Readability**:
   - The need to specify full package paths without imports can make code less readable if not managed properly.
4. **Rigid Directory Structure**: 
   - As a consequence of these unique deficiencies, changing the package directory structure requires revising the code.
   - The entire package path must be used when referencing a function, with few exceptions.





- Cannot change package directory structure without revising the code.  The entire package path must be used when referencing a function, and there are few exceptions to this. There are exceptions to this, but each has a disadvantage.  This is a major disadvantage of MATLAB packages as compared to other programming languages.





## Uniqueness of MATLAB's Approach

MATLAB's approach to packages and imports is distinct from most other programming languages:

- Other languages typically allow sibling functions and methods within the same package, module, or namespace to call each other directly without such requirements.
- Imports are required within each function context, rather than being file-wide or module-wide.
- This leads to repetition and potential readability issues.
- 





**MATLAB**'s unique approach of requiring imports within each function makes it distinct from other languages where imports are typically file-wide or module-wide.





**MATLAB lacks the ability for sibling functions and methods within the same file to call each other without specifying the full namespace unless an import statement is used within each local context.**

- **Comment**: This is relatively unique to MATLAB. In other languages like Java, Python, C++, and C#, sibling functions and methods within the same package or module can typically call each other directly without the need for specifying the full namespace or package path.



Comment on Uniqueness:

- **Unique to MATLAB**: The need for imports within each local context or the use of full package paths is relatively unique to MATLAB. Other languages allow sibling functions and methods within the same package, module, or namespace to call each other directly without such requirements. This difference can impact the structure and readability of MATLAB code compared to code written in languages like Java, Python, C++, or C#.

  



Even in the case of methods of the same class, referencing another static method would require the full package path in every call

```
+myPackage
  +utilities
    @MyClass
      MyClass.m
```


```matlab
classdef MyClass
    methods
        function method1(obj)
            disp('Method 1 called');
			% Calling another method in the same class
			obj.method2();
			% Calling a static method in the same class
			myPackage.utilities.MyClass.method3()
        end

        function method2(obj)
            disp('Method 2 called');
        end        
    end
    
    methods (Static)
    	function method3()
    		disp('Static Method 3 called');
    	end
    
    end
end
```







## Workarounds

### 1. Import Statements
```matlab
import myPackage.utilities.*
```
- Pros: Allows use of short function names.
- Cons: Needed in every function context; may interfere with "Find Function" features.

### 2. Function Aliases
```matlab
myFunc = @myPackage.utilities.myFunction;
```
- Pros: Similar to import statement but allows tracing of the definition.
- Cons: Still requires definition in each function context.

### 3. Class-based Static Functions
```matlab
classdef MyUtilities
    methods (Static)
        function result = myFunction(arg)
            % Function implementation
        end
    end
end

% Usage
utils = myPackage.utilities.MyUtilities;
result = utils.myFunction(arg);
```
- Pros: Allows access to functions without using the entire package path.
- Cons: Requires instantiation of the class.

### 4. Class Member Variables as Function Aliases
```matlab
classdef MyClass
    properties
        utilFunc
    end
    
    methods
        function obj = MyClass()
            obj.utilFunc = @myPackage.utilities.myFunction;
        end
        
        function useFunction(obj)
            result = obj.utilFunc(arg);
        end
    end
end
```
- Pros: Sets the namespace path once in a file, usable in multiple methods.
- Cons: Somewhat of a hack; must avoid accidental recursion.



## Conclusion

While MATLAB packages provide namespace management, their implementation presents unique challenges not typically found in other programming languages. The workarounds presented here can help mitigate some of these issues, but they each come with their own trade-offs.
