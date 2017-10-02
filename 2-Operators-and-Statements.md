# Operator Precedence

1. Post-unary operators	(expression++ , expression--)
2. Pre-unary operators	(++ expression, --expression)
3. Other unary operators	(+, -, !)
4. Multiplication/Division/Modulus	(* , / , %)
5. Addition/Subtraction	(+ , -)
6. Shift operators	(≪, ≫, ≫>)
7. Relational operators	(< , > , <= , >= , instanceof)
8. Equal to/not equal to	(== , !=)
9. Logical operators	(& , ^ , |)
10. Short-circuit logical operators	(&& , ||)
11. Ternary operators	(boolean expression ? expression1 : expression2)
12. Assignment operators	(= , += , -= , *=, /=, %=, &=, ^=, !=, ≪=, ≫=, ≫>=)

# Numeric Promotion Rules

1. If two values have different data types, Java will automatically promote one of the values to the **larger** of the two data types.
2. If one of the values is integral and the other is floating-point, Java will automatically promote the integral value to the **floating-point** value's data type.
3. Smaller data types, namely byte, short, and char, are first promoted to int any time they're used with a Java binary arithmetic operator, even if neither of the operands is int.
After all promotion has occurred and the operands have the same data type, the resulting value will have the same data type as its promoted operands.

# Casting Primitive Values

- Casting primitives is required any time you are going from a larger numerical data type to a smaller numerical data type, or converting from a floating-point number to an integral value.
```
int x = (int)1.0;
short y = (short)1921222;  // Stored as 20678
int z = (int)9l;
long t = 192301398193810323L;
```
## Overflow and Underflow
The expressions in the previous example now compile, although there's a cost. The second value, 1,921,222, is too large to be stored as a short, so numeric overflow occurs and it becomes 20,678. Overflow is when a number is so large that it will no longer fit within the data type, so the system “wraps around” to the next lowest value and counts up from there. There's also an analogous underflow, when the number is too low to fit in the data type.
    
This is beyond the scope of the exam, but something to be careful of in your own code. For example, the following statement outputs a negative number:
```
System.out.print(2147483647+1);  // -2147483648
```
Since 2147483647 is the maximum int value, adding any strictly positive value to it will cause it to wrap to the next negative number.

# COMPOUND ASSIGNMENT OPERATOR
```
int x = 2, z = 3;
x = x * z;  // Simple assignment operator
x *= z;  // Compound assignment operator
```
Compound operators are useful for more than just shorthand—they can also save us from having to explicitly cast a value
```
long x = 10;
int y = 5;
y = y * x;  // DOES NOT COMPILE
```
Based on the last two sections, you should be able to spot the problem in the last line. This last line could be fixed with an explicit cast to (int), but there's a better way using the compound assignment operator:
```
long x = 10;
int y = 5;
y *= x;
```
The compound operator will first cast x to a long, apply the multiplication of two long values, and then cast the result to an int. Unlike the previous example, in which the compiler threw an exception, in this example we see that the compiler will automatically cast the resulting value to the data type of the value on the left-hand side of the compound operator.

# RELATIONAL OPERATORS

If the two numeric operands are not of the same data type, the smaller one is promoted in the manner as previously discussed

# Equality Operators

The equality operators are used in one of three scenarios:

- Comparing two numeric primitive types. If the numeric values are of different data types, the values are automatically promoted as previously described. For example, 5 == 5.00 returns true since the left side is promoted to a double.
- Comparing two boolean values.
- Comparing two objects, including null and String values.

# LOGICAL OPERATORS

The logical operators, (&), (|), and (^), may be applied to both numeric and boolean data types. When they're applied to boolean data types, they're referred to as logical operators. Alternatively, when they're applied to numeric data types, they're referred to as bitwise operators
    
Here are some tips to help remember this table:
- AND (x & y) is only true if both operands are true.
- Inclusive OR (x | y) is only false if both operands are false.
- **Exclusive OR (x ^ y) is only true if the operands are different.**

The short-circuit operators (&&, ||) are nearly identical to the logical operators, & and |, respectively, except that the right-hand side of the expression may never be evaluated if the final result can be determined by the left-hand side of the expression. if we used a logical &, then both sides would always be evaluated.Be wary of short-circuit behavior on the exam, as questions are known to alter a variable on the right-hand side of the expression that may never be reached.

# Ternary Operator

- The first operand must be a boolean expression, and the second and third can be any expression that returns a value
```
booleanExpression ? expression1 : expression2
```

# Switch

Data types supported by switch statements include the following:
- int and Integer
- byte and Byte
- short and Short
- char and Character
- int and Integer
- String
- enum values
For the exam, we recommend you memorize this list. Note that boolean and long, and their associated wrapper classes, are not supported by switch statements

- The values in each case statement must be compile-time constant values of the same data type as the switch value. This means you can use only literals, enum constants, or final constant variables of the same data type. By final constant, we mean that the variable must be marked with the final modifier and initialized with a literal value in the same expression in which it is declared.
- Another thing you might notice is that the default block is not at the end of the switch statement. There is no requirement that the case or default statements be in a particular order, unless you are going to have pathways that reach multiple sections of the switch block in a single execution.
- For example, given the following switch statement, notice which case statements will compile and which will not:
```
private int getSortOrder(String firstName, final String lastName) {
  String middleName = "Patricia";
  final String suffix = "JR";
  int id = 0;
  switch(firstName) {
    case "Test":
      return 52;
  case middleName:       // DOES NOT COMPILE
    id = 5;
      break;
  case suffix:
    id = 0;
      break;
  case lastName:  // DOES NOT COMPILE
    id = 8;
      break;
  case 5:  // DOES NOT COMPILE
    id = 7;
      break;
  case 'J':  // DOES NOT COMPILE
    id = 10;
      break;
  case java.time.DayOfWeek.SUNDAY:  // DOES NOT COMPILE
    id=15;
      break;
  }
    return id;
}
```
- It compiles:
```
int j = 0;
switch(j) {
}
```
cases and default are optional

# The for statement

Variables declared in the initialization block of a for loop have limited scope and are only accessible within the for loop. Be wary of any exam questions in which a variable declared within the initialization block of a for loop is available outside the loop. Alternatively, variables declared before the for loop and assigned a value in the initialization block may be used outside the for loop because their scope precedes the for loop creation.
    
Let's tackle some examples for illustrative purposes:
- Creating an Infinite Loop
```
for( ; ; ) {
  System.out.println("Hello World");}
```
it will in fact compile and run without issue
    
for( ; ) and for( ) will not compile.

- Adding Multiple Terms to the for Statement
```
int x = 0;
for(long y = 0, z = 4; x < 5 && y < 10; x++, y++) {
  System.out.print(y + " ");
}
System.out.print(x);
```
- Redeclaring a Variable in the Initialization Block
```
int x = 0;
for(long y = 0, x = 4; x < 5 && y < 10; x++, y++) {   // DOES NOT COMPILE
  System.out.print(x + " ");
}
```
it does not compile because of the initialization block

- Using Incompatible Data Types in the Initialization Block
```
for(long y = 0, int x = 4; x < 5 && y<10; x++, y++) {   // DOES NOT COMPILE
  System.out.print(x + " ");
}
```

# BREAK AND CONTINUE

- break statement transfers the flow of control out to the enclosing statement
- the continue statement transfers control to the boolean expression that determines if the loop should continue

# Notes for the OCA Exam

- For the OCA exam, though, you are not required to be able to take the modulus of a negative integer or a floating-point number.
- This is actually a trick question, as this code will not compile! As you may remember from Chapter 1, floating-point literals are assumed to be double, unless postfixed with an f, as in 2. 1f. If the value was set properly to 2. 1f, then the promotion would be similar to the last example, with both operands being promoted to a double, and the result would be a double value.
```
double x = 39.21;
float y = 2.1;
```
- Java will automatically promote from smaller to larger data types, as we saw in the previous section on arithmetic operators, but it will throw a compiler exception if it detects you are trying to convert from larger to smaller data types.
- The instanceof operator, while useful for determining whether an arbitrary object is a member of a particular class or interface, is out of scope for the OCA exam.
- One area that the exam writers will try to trip you up is on if-then statements without braces ({}). For example, take a look at this slightly modified form of our example:
```
if(hourOfDay < 11)
  System.out.println("Good Morning");
  morningGreetingCount++;
```
- Another common place the exam may try to lead you astray is by providing code where the boolean expression inside the if-then statement is not actually a boolean expression. For example, take a look at the following lines of code:
```
int x = 1;
if(x) {  // DOES NOT COMPILE
  …
}
```
- For the OCA exam, the only members of the Collections framework that you need to be aware of are List and ArrayList.
- When you see a for-each loop on the exam, make sure the right-hand side is an array or Iterable object and the left-hand side has a matching type

# Review Questions / Study

- Não compila, pela atribuição a String.
```
String message = x > 10 ? "Greater than" : false;
```
- São diferentes!
```
(byte) a + b
```
```
(byte) (a + b)
```
- * e % possuem a mesma ordem de precedência, portanto será da esquerda pra direita
- Resultado é "success"
```
3: int x1 = 50, x2 = 75;
4: boolean b = x1 >= x2;
5: if(b = true) System.out.println("Success");
6: else System.out.println("Failure");
```
- The variable y is declared within the body of the do-while statement, so it is out of scope on line 6. Line 6 generates a compiler error
```
3: do {
4:   int y = 1;
5:   System.out.print(y++ + " ");
6: } while(y <= 10);
```
