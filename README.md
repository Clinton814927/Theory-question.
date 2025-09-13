# Theory-question.


<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
  1. Difference Between var, let, and const:* - *var*: Function-scoped, can be
        redeclared & updated. Hoisted with undefined. - *let*: Block-scoped, can be
        updated but not redeclared. Safer than var. - *const*: Block-scoped, cannot
        be updated or redeclared. Used for constants. When to use: - Use let for
        variables that may change. - Use const for fixed values. - Avoid var in
        modern code. 
2. Five Primitive Data Types: 1. String Text data let name =
        "John"; 2. Number Integers or decimals let age = 25;
 3. Boolean true or
       false let isStudent = true; 4. Undefined Declared but not assigned let x; 5.
       Symbol Unique identifier let id = Symbol("id"); 3. Purpose of Symbol:* -
       Symbol is used to create unique identifiers. - Even if two symbols have the
       same description, they are not equal. - Useful for private object keys to
       avoid property name clashes. 

4.  Difference: undefined, null, NaN:* -
      *undefined*: Variable declared but not assigned. let x; console.log(x); -
      *null*: Intentionally empty value. let person = null;

    *NaN*: "Not a Number", result of invalid math.  
  let result = 5 / "hello";

  </body>
</html>
