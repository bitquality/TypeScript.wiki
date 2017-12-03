Welcome to the TypeScript wiki!

TypeScript  is a syntactical superset of JavaScript that compiles to javascript. When the lines of code increases for enterprise applications TypeScript features help organize your project.

### Java Script:

JavaScript has a dynamic type system .

Advantages:

Variables can hold any type of objects.

Type are determined on the fly.

Implicit type conversion while comparing the objects. 

Disadvantages:

Difficult to ensure type safety while passing objects.

Code can be messy unless javascript patterns are used.


TypeScript features:


Supports standard javascript code.


provides encapsulation through classes and modules.

support for constructors , properties and modules.

define interfaces.

intellisense and syntax checking.

Type script extension: ts

Type script compiler : tsc firstscript.ts

TypeScript has Module/NameSpace -> Class/Interface -> Fields, Constrcutor, Properties, Functions.



In javascript Loose equality using ==, compares two values for equality, after converting both values to a common type. Please refer to the table at below link to see which operand is converted to what type :

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness


Strict equality === compares two values for equality. Neither value is implicitly converted to some other value before being compared. If the values have different types, the values are considered unequal. 

In javascript two different objects (even if they both have zero or the same exact properties) will never compare equally unless they both refer to same memory location.