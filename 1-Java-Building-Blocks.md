# Comments

The line (abaixo) with ferret is interesting in that it doesn't compile

```
/*
 * // anteater
 */
// bear
// // cat
// /* dog */
/* elephant */
/*
 * /* ferret */
 */
```

# Main Method

- In general, it's good practice to use void for methods that change an object's state.
- In practice, you can write String[] args, String args[] or String… args
- You can use any name you like, though. The characters [] are brackets and represent an array
- All command-line arguments are treated as String objects
- To review, you need to have a JDK to compile because it includes a compiler. You do not need to have a JDK to run the code—a JRE is enough. Java class files run on the JVM and therefore run on any machine with Java rather than just the machine or operating system they happened to have been compiled on.

# Understanding Package Declarations and Imports

- The rule for package names is that they are mostly letters or numbers separated by dots. Technically, you're allowed a couple of other characters between the dots. The rules are the same as for variable names, which you'll see later in the chapter.
- Devido à classe Date:
```
import java.util.*;
import java.sql.*; // DOES NOT COMPILE
```
- Now it works:
```
import java.util.Date;
import java.sql.*;
```
- This command will add all the JARs to the class path that are in directoryWithJars. It won't include any JARs in the class path that are in a subdirectory of directoryWithJars
```
java -cp "C:\temp\directoryWithJars\*" myPackage.MyClass
```
- For this one, you would answer “Does not compile.” Since the code begins with line 1, you don't get to assume that valid imports were provided earlier
```
1: public class LineNumbers {
2: public void method(ArrayList list) {
3:  if (list.isEmpty()) { System.out.println("e");
4:  } else { System.out.println("n");
5: }  } }
```
# Constructors
- There are two key points to note about the constructor: the name of the constructor matches the name of the class, and there's no return type
- When you see a method name beginning with a capital letter and having a return type, pay special attention to it. It is not a constructor since there's a return type. It's a regular method that won't be called when you write new Chick()

# INSTANCE INITIALIZER BLOCKS
- Sometimes code blocks are inside a method. These are run when the method is called. Other times, code blocks appear outside a method. These are called instance initializers

# ORDER OF INITIALIZATION
- In the meantime, you need to remember:
    - Fields and instance initializer blocks are run in the order in which they appear in the file.
    - The constructor runs after all fields and instance initializer blocks have run
- Order matters for the fields and blocks of code. You can't refer to a variable before it has been initialized:
```
{ System.out.println(name); }  // DOES NOT COMPILE
private String name = "Fluffy";
```
# Primitive Types
<table>
<tr><td>Keyword</td><td>	Type</td><td>	Example</td></tr>
<tr><td>boolean</td><td>	true or false</td><td>	true</td></tr>
<tr><td>byte</td><td>	8-bit integral value</td><td>	123</td></tr>
<tr><td>short</td><td>	16-bit integral value</td><td>	123</td></tr>
<tr><td>int</td><td>	32-bit integral value</td><td>	123</td></tr>
<tr><td>long</td><td>	64-bit integral value</td><td>	123</td></tr>
<tr><td>float</td><td>	32-bit floating-point value</td><td>	123.45f</td></tr>
<tr><td>double</td><td>	64-bit floating-point value</td><td>	123.456</td></tr>
<tr><td>char</td><td>	16-bit Unicode value</td><td>	'a'</td></tr>
</table>

- A float requires the letter f following the number so Java knows it is a float
- long max = 3123456789;  // DOES NOT COMPILE
Java complains the number is out of range. And it is—for an int. However, we don't have an int. The solution is to add the character L to the number:
long max = 3123456789L;  // now Java knows it is a long
Alternatively, you could add a lowercase l to the number. But please use the uppercase L. The lowercase l looks like the number 1.
- octal (digits 0–7), which uses the number 0 as a prefix—for example, 017
- hexadecimal (digits 0–9 and letters A–F), which uses the number 0 followed by x or X as a prefix—for example, 0xFF
- binary (digits 0–1), which uses the number 0 followed by b or B as a prefix—for example, 0b10
- You won't need to convert between number systems on the exam. You'll have to recognize valid literal values that can be assigned to numbers.
- The last thing you need to know about numeric literals is a feature added in Java 7. You can have underscores in numbers to make them easier to read:
```
int million1 = 1000000;
int million2 = 1_000_000;
```
- We'd rather be reading the latter one because the zeroes don't run together. You can add underscores anywhere except at the beginning of a literal, the end of a literal, right before a decimal point, or right after a decimal point. Let's look at a few examples:
    - double notAtStart = _1000.00;        // DOES NOT COMPILE
    - double notAtEnd = 1000.00_;          // DOES NOT COMPILE
    - double notByDecimal = 1000_.00;      // DOES NOT COMPILE
    - double annoyingButLegal = 1_00_0.0_0;  // this one compiles

# DECLARING MULTIPLE VARIABLES

- You can also declare and initialize multiple variables in the same statement. 
- int num, String value; // DOES NOT COMPILE
- The third statement is not legal. Java does not allow you to declare two different types in the same statement. Wait a minute! Variables d1 and d2 are the same type. They are both of type double. Although that's true, it still isn't allowed. If you want to declare multiple variables in the same statement, they must share the same type declaration and not repeat it. double d1, d2; would have been legal.
```
boolean b1, b2;
String s1 = "1", s2;
double d1, double d2;
int i1; int i2;
int i3; i4;
```

# Identifiers
The same rules for identifiers apply to anything you are free to name, including variables, methods, classes, and fields.
There are only three rules to remember for legal identifiers:
- The name must begin with a letter or the symbol $ or _.
- Subsequent characters may also be numbers.
- You cannot use the same name as a Java reserved word
- Don't worry—you won't need to memorize the full list of reserved words.
- abstract	assert	boolean	break	byte
case	catch	char	class	const*
continue	default	do	double	else
enum	extends	false	final	finally
float	for	goto*	if	implements
import	instanceof	int	interface	long
native	new	null	package	private
protected	public	return	short	static
strictfp	super	switch	synchronized	this
throw	throws	transient	true	try
void	volatile	while

# LOCAL VARIABLES

- Local variables must be initialized before use. They do not have a default value and contain garbage data until initialized
```
4: public int notValid() {
5:  int y = 10;
6:  int x;
7:  int reply = x + y; // DOES NOT COMPILE
8:  return reply;
9: } 
```
- Instance and class variables do not require you to initialize them. As soon as you declare these variables, they are given a default value. You'll need to memorize everything in table 1.2 except the default value of char. To make this easier, remember that the compiler doesn't know what value to use and so wants the simplest type it can give the value: null for an object and 0/false for a primitive.

<table>
<tr><td>Variable type</td><td>	Default initialization value</td></tr>
<tr><td>boolean</td><td>	false</td></tr>
<tr><td>byte, short, int, long</td><td>	0 (in the type's bit-length)</td></tr>
<tr><td>float, double</td><td>	0.0 (in the type's bit-length)</td></tr>
<tr><td>char</td><td>	'\u0000' (NUL)</td></tr>
<tr><td>All object references (everything else)</td><td>	null</td></tr>
</table>

# Garbage Colector

- An object is no longer reachable when one of two situations occurs:
    - The object no longer has any references pointing to it.
    - All references to the object have gone out of scope.

- FINALIZE()
    - Java allows objects to implement a method called finalize() that might get called. This method gets called if the garbage collector tries to collect the object. If the garbage collector doesn't run, the method doesn't get called. If the garbage collector fails to collect the object and tries to run it again later, the method doesn't get called a second time.
- Just keep in mind that it might not get called and that it definitely won't be called twice.

# General

- On the OCP exam, you'll learn that it is possible to write code that does not run everywhere. For example, you might refer to a file in a specific directory. If you get asked on the OCA exam, the answer is that the same class files run everywhere.

# Review Questions / Study

- protected void finalize()

- Java DON'T allows operator overloading

# Exercises

Exercícios:

- Construtores podem ter algum retorno, mesmo void?

- Qual a ordem de inicialização considerando fields, instance initializer blocks and constructors?

- Quais as capacidades de cada um dos tipos primitivos? Defina cada um deles.

- Como se define um Octal? E um Hexadecimal?

- Quais as regras para se adicionar underscore em literais?

- Quais as regras para nomes de identificadores? Podem começar com que? Em seguida podem ter o que?

- Provoque o erro causado pelo uso de uma variável local que é utilizada antes do seu uso. É um erro de compilação ou execução?
E variáveis de instância e de classe?

- Quais os valores default para variáveis de instância e de classe para tipos primitivos e objeto?

- protected void finalize(). Quando ele é invocado? Ele pode não ser invocado? Existe alguma chance dele ser invocado duas vezes?

- Java permite operator overloading?