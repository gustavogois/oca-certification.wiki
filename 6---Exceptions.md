# Understanding Exception Types

Object <- Throwable <- Exception <- RuntimeException
Throwable <- Error

- Error means something went so horribly wrong that your program should not attempt to recover from it. For example, the disk drive “disappeared.” These are abnormal conditions that you aren't likely to encounter.
- A runtime exception is defined as the RuntimeException class and its subclasses. Runtime exceptions tend to be unexpected but not necessarily fatal. For example, accessing an invalid array index is unexpected. Runtime exceptions are also known as unchecked exceptions.
- A checked exception includes Exception and all subclasses that do not extend RuntimeException. Checked exceptions tend to be more anticipated—for example, trying to read a file that doesn't exist. Checked exceptions? What are we checking? Java has a rule called the handle or declare rule. For checked exceptions, Java requires the code to either handle them or declare them in the method signature.

# Throwing an Exception

- The OCA exam is limited to exceptions that someone else has created.
- On the OCA exam, the vast majority of questions have a choice about not compiling and about throwing an exception. Pay special attention to code that calls a method on a null or that references an invalid array or ArrayList index. If you spot this, you know the correct answer is that the code throws an exception.
- The second way for code to result in an exception is to explicitly request Java to throw one. 
- The throw keyword tells Java you want some other part of the code to deal with the exception.
- When creating an exception, you can usually pass a String parameter with a message or you can pass no parameters and use the defaults
- These rules are very important:
<table>
<tr><td>Type<td> How to recognize </td><td>Okay for program to catch? </td><td>Is program required to handle or declare? </td></tr>
<tr><td>Runtime exception</td><td> Subclass of RuntimeException </td><td>Yes </td><td>No</td></tr>
<tr><td>Checked exception </td><td>Subclass of Exception but not subclass of RuntimeException </td><td>Yes </td><td>Yes </td></tr>
<tr><td>Error </td><td>Subclass of Error </td><td>No </td><td>No </td></tr>
</table>

- The code in the try block is run normally. If any of the statements throw an exception that can be caught by the exception type listed in the catch block, the try block stops running and execution goes to the catch statement. If none of the statements in the try block throw an exception that can be caught, the catch clause is not run.
    
You probably noticed the words “block” and “clause” used interchangeably. The exam does this as well, so we are getting you used to it. Both are correct. “Block” is correct because there are braces present. “Clause” is correct because they are part of a try statement.

- try statements are like methods in that the curly braces are required even if there is only one statement inside the code blocks. if statements and loops are special in this respect as they allow you to omit the curly braces.

- This code doesn't compile because the try block doesn't have anything after it. Remember, the point of a try statement is for something to happen if an exception is thrown. Without another clause, the try statement is lonely.
```
try {// DOES NOT COMPILE
  fall();
} 
```

## Adding a finally  Block

- The try statement also lets you run code at the end with a finally clause regardless of whether an exception is thrown. (Sempre executa...)

- On the OCA exam, a try statement must have catch and/or finally. Having both is fine. Having neither is a problem. On the OCP exam, you'll learn about a special syntax for a try statement called try-with-resources that allows neither a catch nor a finally block. On the OCA exam, you get to assume a try statement is just a regular try statement and not a try-with-resources statement.

- System.exit
    
There is one exception to “the finally block always runs after the catch block” rule: Java defines a method that you call as System.exit(0);. The integer parameter is the error code that gets returned. System.exit tells Java, “Stop. End the program right now. Do not pass go. Do not collect $200.” When System.exit is called in the try or catch block, finally does not run.

- the OCA exam can define basic exceptions to show you the hierarchy. You only need to do two things with this information. First, you must be able to recognize if the exception is a checked or an unchecked exception. Second, you need to determine if any of the exceptions are subclasses of the others.

- A rule exists for the order of the catch blocks. Java looks at them in the order they appear. If it is impossible for one of the catch blocks to be executed, a compiler error about unreachable code occurs. This happens when a superclass is caught before a subclass. Remember, we warned you to pay attention to any subclass exceptions.

# Recognizing Common Exception Types

You need to recognize three types of exceptions for the OCA exam: runtime exceptions, checked exceptions, and errors.

## Runtime Exceptions

Runtime exceptions extend RuntimeException. They don't have to be handled or declared. They can be thrown by the programmer or by the JVM. Common runtime exceptions include the following:
- 1.ArithmeticException Thrown by the JVM when code attempts to divide by zero
- 2.ArrayIndexOutOfBoundsException Thrown by the JVM when code uses an illegal index to access an array
- 3.ClassCastException Thrown by the JVM when an attempt is made to cast an exception to a subclass of which it is not an instance
- 4.IllegalArgumentException Thrown by the programmer to indicate that a method has been passed an illegal or inappropriate argument
- 5.NullPointerException Thrown by the JVM when there is a null reference where an object is required
- 6.NumberFormatException Thrown by the programmer when an attempt is made to convert a string to a numeric type but the string doesn't have an appropriate format

## Checked Exceptions

Checked exceptions have Exception in their hierarchy but not RuntimeException. They must be handled or declared. They can be thrown by the programmer or by the JVM. Common runtime exceptions include the following:
- 1.FileNotFoundException  Thrown programmatically when code tries to reference a file that does not exist
- 2.IOException Thrown programmatically when there's a problem reading or writing a file

For the OCA exam, you only need to know that these are checked exceptions. Also keep in mind that FileNotFoundException is a subclass of IOException, although the exam will remind you of that fact if it comes up. You'll see these two exceptions in more detail on the OCP exam.

## Errors

Errors extend the Error class. They are thrown by the JVM and should not be handled or declared. Errors are rare, but you might see these:
- 1.ExceptionInInitializerError Thrown by the JVM when a static initializer throws an exception and doesn't handle it
- 2.StackOverflowError Thrown by the JVM when a method calls itself too many times (this is called infinite recursion because the method typically calls itself without end)
- 3.NoClassDefFoundErro Thrown by the JVM when a class that the code uses is available at compile time but not runtime

# SUBCLASSES

Now that you have a deeper understanding of exceptions, let's look at overriding methods with exceptions in the method declaration. When a class overrides a method from a superclass or implements a method from an interface, it's not allowed to add new checked exceptions to the method signature.
    
A subclass not declaring an exception is similar to a method declaring it throws an exception that it never actually throws. This is perfectly legal.
    
Similarly, a class is allowed to declare a subclass of an exception type. The idea is the same. The superclass or interface has already taken care of a broader type. Here's an example:
```
class Hopper {
  public void hop() throws Exception { }
}
class Bunny extends Hopper {
  public void hop() throws CanNotHopException { }
}
```
Bunny could declare that it throws Exception directly, or it could declare that it throws a more specific type of Exception. It could even declare that it throws nothing at all.
    
This rule applies only to checked exceptions. The following code is legal because it has a runtime exception in the subclass's version:
```
class Hopper {
  public void hop() { }
}
class Bunny extends Hopper {
  public void hop() throws IllegalStateException { }
}
```
The reason that it's okay to declare new runtime exceptions in a subclass method is that the declaration is redundant. Methods are free to throw any runtime exceptions they want without mentioning them in the method declaration.

# PRINTING AN EXCEPTION
There are three ways to print an exception. You can let Java print it out, print just the message, or print where the stack trace comes from. This example shows all three approaches:
```
5: public static void main(String[] args) {
6:    try {
7:     hop();
8:    } catch (Exception e) {
9:      System.out.println(e);
10:     System.out.println(e.getMessage());
11:     e.printStackTrace();
12:   }
13: }
14: private static void hop() {
15:   throw new RuntimeException("cannot hop");
16: }
```
This code results in the following output:
```
java.lang.RuntimeException: cannot hop
cannot hop
java.lang.RuntimeException: cannot hop
at trycatch.Handling.hop(Handling.java:15)
at trycatch.Handling.main(Handling.java:7)
```

# Exercises

- 3.When are you required to use a finally block in a regular try statement (not a try-with-resources)? 
    - A try statement is required to have a catch clause and/or finally clause. If it goes the catch route, it is allowed to have multiple catch clauses.

- 4.Which exception will the following throw? 
```
Object obj = new Integer(3);
String str = (String) obj;
System.out.println(str);
```
The second line tries to cast an Integer to a String. Since String does not extend Integer, this is not allowed and a ClassCastException is thrown.

- 5.Which of the following exceptions are thrown by the JVM? (Choose all that apply) 
    - 1.ArrayIndexOutOfBoundsException
    - 2.ExceptionInInitializerError
    - 3.java.io.IOException
    - 4.NullPointerException
    - 5.NumberFormatException
    
    - Resp.: 5.A, B, D. java.io.IOException is thrown by many methods in the java.io package, but it is always thrown programmatically. The same is true for NumberFormatException; it is thrown programmatically by the wrapper classes of java.lang. The other three exceptions are all thrown by the JVM when the corresponding problem arises.

- 14.Which of the following can be inserted on line 8 to make this code compile? (Choose all that apply) 
```
7: public void ohNo() throws IOException {
8:   // INSERT CODE HERE
9: }
```
    - System.out.println("it's ok");
    - 2.throw new Exception();
    - 3.throw new IllegalArgumentException();
    - 4.throw new java.io.IOException();
    - 5.throw new RuntimeException();
    
    - Resp: A method that declares an exception isn't required to throw one, making option A correct. Runtime exceptions can be thrown in any method, making options C and E correct. Option D matches the exception type declared and so is also correct. Option B is incorrect because a broader exception is not allowed.

- 17.Which of the following can be inserted into Lion to make this code compile? (Choose all that apply) 
```
class HasSoreThroatException extends Exception {}
class TiredException extends RuntimeException {}
interface Roar {
  void roar() throws HasSoreThroatException;
}
class Lion implements Roar {// INSERT CODE HERE
}
```
    - 1.public void roar(){}
    - 2.public void roar() throws Exception{}
    - 3.public void roar() throws HasSoreThroatException{}
    - 4.public void roar() throws IllegalArgumentException{}
    - 5.public void roar() throws TiredException{}
    
    - Resp.: 17.A, C, D, E. The method is allowed to throw no exceptions at all, making option A correct. It is also allowed to throw runtime exceptions, making options D and E correct. Option C is also correct since it matches the signature in the interface.

- 19.Which of the following can be inserted in the blank to make the code compile? (Choose all that apply) 
```
public static void main(String[] args) {
  try {
    System.out.println(“work real hard”);
  } catch ( e) {
  } catch (RuntimeException e) {
  }
}
```
    - 1.Exception
    - 2.IOException
    - 3.IllegalArgumentException
    - 4.RuntimeException
    - 5.StackOverflowError
    - 6.None of the above.
    
    - Resp.: 19.C, E. Option C is allowed because it is a more specific type than RuntimeException. Option E is allowed because it isn't in the same inheritance tree as RuntimeException. It's not a good idea to catch either of these. Option B is not allowed because the method called inside the try block doesn't declare an IOException to be thrown. The compiler realizes that IOException would be an unreachable catch block. Option D is not allowed because the same exception can't be specified in two different catch blocks. Finally, option A is not allowed because it's more general than RuntimeException and would make that block unreachable.


