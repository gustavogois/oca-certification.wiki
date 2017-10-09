# Access Modifiers

Java offers four choices of access modifier:
- Public The method can be called from any class.
- private The method can only be called from within the same class.
- Protected The method can only be called from classes in the same package or subclasses. 
- Default (Package Private) Access The method can only be called from classes in the same package. This one is tricky because there is no keyword for default access. You simply omit the access modifier.

- Note: There's a default keyword in Java. You saw it in the switch statement in Chapter 2, “Operators and Statements,” and you'll see it again in the next chapter when we discuss interfaces. It's not used for access control.

# Optional Specifiers (only in OCA)

- Static Covered later in this chapter. Used for class methods.
- Abstract Covered in Chapter 5. Used when not providing a method body.
- Final Covered in Chapter 5. Used when a method is not allowed to be overridden by a subclass.
    
```
public void walk1() {}
public final void walk2() {}
public static final void walk3() {}
public final static void walk4() {}
public modifier void walk5() {} // DOES NOT COMPILE
public void final walk6() {} // DOES NOT COMPILE
final public void walk7() {}
```

- walk3() and walk4() are valid method declarations with both final and static as optional specifiers. The order of these two keywords doesn't matter. 
- walk6() doesn't compile because the optional specifier is after the return type.
- walk7() does compile. Java allows the optional specifiers to appear before the access modifier. This is a weird case and not one you need to know for the exam. We are mentioning it so you don't get confused when practicing.

# Return Type

When checking return types, you also have to look inside the method body. Methods with a return type other than void are required to have a return statement inside the method body. This return statement must include the primitive or object to be returned. Methods that have a return type of void are permitted to have a return statement with no value returned or omit the return statement entirely.

- Atenção:
```
String walk6(int a) { if (a == 4) return ""; }  // DOES NOT COMPILE
```

# Method Name

Method names follow the same rules as we practiced with variable names in Chapter 1, “Java Building Blocks.” To review, an identifier may only contain letters, numbers, $, or _. Also, the first character is not allowed to be a number, and reserved words are not allowed. By convention, methods begin with a lowercase letter but are not required to. 

# Working with Varargs

A vararg parameter must be the last element in a method's parameter list. This implies you are only allowed to have one vararg parameter per method.

When calling a method with a vararg parameter, you have a choice. You can pass in an array, or you can list the elements of the array and let Java create it for you. You can even omit the vararg values in the method call and Java will create an array of length zero for you.

Can you figure out why each method call outputs what it does?
```
15: public static void walk(int start, int… nums) {
16:  System.out.println(nums.length);
17: }
18: public static void main(String[] args) {
19:  walk(1);                    // 0
20:  walk(1, 2);                 // 1
21:  walk(1, 2, 3);                 // 2
22:  walk(1, new int[] {4, 5});     // 2
23: }
```

However, it is still possible to pass null explicitly:
```
walk(1, null);     // throws a NullPointerException
```
Since null isn't an int, Java treats it as an array reference that happens to be null. It just passes on the null array object to walk. Then the walk() method throws an exception because it tries to determine the length of null.

# Applying Access Modifiers

- private: Only accessible within the same class
- default (package private) access: private and other classes in the same package
- protected: default access and child classes
- public: protected and classes in the other packages
    
- Remember that when there is no access modifier, only classes in the same package can access it.

## Protected Access

- Protected access allows everything that default (package private) access allows and more. The protected access modifier adds the ability to access members of a parent class.
- There is one gotcha for protected access. Consider this class:
```
1:  package pond.swan;
2:  import pond.shore.Bird;     // in different package than Bird
3:  public class Swan extends Bird {     // but subclass of bird
4:    public void swim() {
5:      floatInWater();               // package access to superclass
6:      System.out.println(text);     // package access to superclass
7:    }
8:    public void helpOtherSwanSwim() {
9:      Swan other = new Swan();
10:     other.floatInWater();          // package access to superclass
11:     System.out.println(other.text);// package access to superclass
12:   }
13:   public void helpOtherBirdSwim() {
14:     Bird other = new Bird();
15:     other.floatInWater();               // DOES NOT COMPILE
16:     System.out.println(other.text);      // DOES NOT COMPILE
17:   }
18: }
```
Lines 10 and 11 also successfully use protected members of Bird. This is allowed because these lines refer to a Swan object. Swan inherits from Bird so this is okay.
Lines 15 and 16 do not compile. Wait a minute. They are almost exactly the same as lines 10 and 11! There's one key difference. This time a Bird reference is used. It is created on line 14. Bird is in a different package, and this code isn't inheriting from Bird, so it doesn't get to use protected members. 
- It's okay to be confused. This is arguably one of the most confusing points on the exam. Looking at it a different way, the protected rules apply under two scenarios:
    - A member is used without referring to a variable. This is the case on lines 5 and 6. In this case, we are taking advantage of inheritance and protected access is allowed.
    - A member is used through a variable. This is the case on lines 10, 11, 15, and 16. In this case, the rules for the reference type of the variable are what matter. If it is a subclass, protected access is allowed. This works for references to the same class or a subclass.
- Can you figure out why these examples don't compile?
```
package pond.goose;
import pond.shore.Bird;
public class Goose extends Bird {
  public void helpGooseSwim() {
    Goose other = new Goose();
    other.floatInWater();
    System.out.println(other.text);
  }
  public void helpOtherGooseSwim() {
    Bird other = new Goose();
    other.floatInWater(); // DOES NOT COMPILE
    System.out.println(other.text); // DOES NOT COMPILE
  } }
```
Although the object happens to be a Goose, it is stored in a Bird reference. 
- What about this one?
```
package pond.duck;
import pond.goose.Goose;
public class GooseWatcher {
  public void watch() {
    Goose goose = new Goose();
    goose.floatInWater();     // DOES NOT COMPILE
  } }
```
This code doesn't compile because we are not in the Goose class. 

# Designing Static Methods and Fields

```
public class Koala {
  public static int count = 0;               // static variable
  public static void main(String[] args) {      // static method
    System.out.println(count);
  }
}
```
We said that the JVM basically calls Koala.main() to get the program started. You can do this too. We can have a KoalaTester that does nothing but call the main() method.
```
public class KoalaTester {
  public static void main(String[] args) {
    Koala.main(new String[0]);          // call static method
  }
}
```

## Calling a Static Variable or Method

- There is one rule that is trickier. You can use an instance of the object to call a static method.
- Remember to look at the reference type for a variable when you see a static method or variable. The exam creators will try to trick you into thinking a NullPointerException is thrown because the variable happens to be null. Don't be fooled!

# Static vs. Instance

- The exam creators like this topic. A static method or instance method can call a static method because static methods don't require an object to use. Only an instance method can call another instance method on the same class without using a reference variable, because instance methods do require an object.

# Static Variables

The compiler will make sure that you do not accidentally try to update a final variable. This can get interesting. Do you think the following compiles?
```
private static final ArrayList<String> values = new ArrayList<>();
public static void main(String[] args) {
  values.add("changed");
}
```
It actually does compile.

# Static Initialization

- In Chapter 1, we covered instance initializers that looked like unnamed methods. Just code inside braces. Static initializers look similar. They add the static keyword to specify they should be run when the class is first used
```
14: private static int one;
15: private static final int two;
16: private static final int three = 3;
17: private static final int four;     // DOES NOT COMPILE
18: static {
19:   one = 1;
20:   two = 2;
21:   three = 3;     // DOES NOT COMPILE
22:   two = 4;     // DOES NOT COMPILE
23: }
```
It can be assigned as many times as we like. Line 15 declares a final variable without initializing it. This means we can initialize it exactly once in a static block. Line 22 doesn't compile because this is the second attempt. Line 16 declares a final variable and initializes it at the same time. We are not allowed to assign it again, so line 21 doesn't compile. Line 17 declares a final variable that never gets initialized. The compiler gives a compiler error because it knows that the static blocks are the only place the variable could possibly get initialized. Since the programmer forgot, this is clearly an error.
- **Try to Avoid Static and Instance Initializers**. Using static and instance initializers can make your code much harder to read. Everything that could be done in an instance initializer could be done in a constructor instead. The constructor approach is easier to read. There is a common case to use a static initializer: when you need to initialize a static field and the code to do so requires more than one line. This often occurs when you want to initialize a collection like an ArrayList. When you do need to use a static initializer, put all the static initialization in the same block. That way, the order is obvious.

## Static Imports

There is another type of import called a static import. Regular imports are for importing classes. Static imports are for importing static members of classes.

```
import java.util.List;
import static java.util.Arrays.asList;          // static import
public class StaticImports {
  public static void main(String[] args) {
    List<String> list = asList("one", "two");     // no Arrays.
  } }
```
In this example, we are specifically importing the asList method. This means that any time we refer to asList in the class, it will call Arrays.asList().

- The exam will try to trick you with misusing static imports. This example shows almost everything you can do wrong. Can you figure out what is wrong with each one?
```
1: import static java.util.Arrays; // DOES NOT COMPILE
2: import static java.util.Arrays.asList;
3: static import java.util.Arrays.*;  // DOES NOT COMPILE
4: public class BadStaticImports {
5:   public static void main(String[] args) {
6:    Arrays.asList("one");  // DOES NOT COMPILE
7:  } }
```
Line 1 tries to use a static import to import a class. Remember that static imports are only for importing static members. Regular imports are for importing a class. Line 3 tries to see if you are paying attention to the order of keywords. The syntax is import static and not vice versa. Line 6 is sneaky. We imported the asList method on line 2. However, we did not import the Arrays class anywhere. This makes it okay to write asList("one"); but not Arrays.asList(“one”);.

There's only one more scenario with static imports. In Chapter 1, you learned that importing two classes with the same name gives a compiler error. This is true of static imports as well. The compiler will complain if you try to explicitly do a static import of two methods with the same name or two static variables with the same name. For example:
```
import static statics.A.TYPE;
import static statics.B.TYPE;     // DOES NOT COMPILE
```
# Passing Data Among Methods
Java is a “pass-by-value” language. This means that a copy of the variable is made and the method receives that copy. Assignments made in the method do not affect the caller. Let's look at an example:
```
2: public static void main(String[] args) {
3:   int num = 4;
4:   newNumber(5);
5:   System.out.println(num);     // 4
6: }
7: public static void newNumber(int num) {
8:   num = 8;
9: }
```
# Overloading Methods
- Method overloading occurs when there are different method signatures with the same name but different type parameters
- Now let's look at an example that is not valid overloading:
```
public void fly(int numMiles) { }
public int fly(int numMiles) { }     // DOES NOT COMPILE
```
This method doesn't compile because it only differs from the original by return type.
    
What about these two? Why does the second not compile?
```
public void fly(int numMiles) { }
public static void fly(int numMiles) { }     // DOES NOT COMPILE
```
Again, the parameter list is the same. The only difference is that one is an instance method and one is a static method.
## Overloading and Varargs
Which method do you think is called if we pass an int[]?
```
public void fly(int[] lengths) { }
public void fly(int… lengths) { }     // DOES NOT COMPILE
```
Trick question! Remember that Java treats varargs as if they were an array

## Autoboxing

```
public void fly(int numMiles) { }
public void fly(Integer numMiles) { }
```
Java will match the int numMiles version. Java tries to use the most specific parameter list it can find. When the primitive int version isn't present, it will autobox. However, when the primitive int version is provided, there is no reason for Java to do the extra work of autoboxing.

## Reference Types

Given the rule about Java picking the most specific version of a method that it can, what do you think this code outputs?
```
public class ReferenceTypes {
  public void fly(String s) {
    System.out.print("string ");
  }
  public void fly(Object o) {
    System.out.print("object ");
  }
  public static void main(String[] args) {
    ReferenceTypes r = new ReferenceTypes();
    r.fly("test");
    r.fly(56);
  } }
```
The answer is "string object". 

## Primitives
What do you think happens here?
```
public class Plane {
  public void fly(int i) {
    System.out.print("int ");
  }
  public void fly(long l) {
    System.out.print("long ");
  }
  public static void main(String[] args) {
     Plane p = new Plane();
     p.fly(123);
     p.fly(123L);
  } }
```
The answer is int long. The first call passes an int and sees an exact match. The second call passes a long and also sees an exact match. If we comment out the overloaded method with the int parameter list, the output becomes long long. Java has no problem calling a larger primitive. However, it will not do so unless a better match is not found. 
    
Note that Java can only accept wider types. An int can be passed to a method taking a long parameter. Java will not automatically convert to a narrower type. If you want to pass a long to a method taking an int parameter, you have to add a cast to explicitly say narrowing is okay.

# Creating Constructors

- If you don't say otherwise, Java gives you the one with the most granular scope, which is the parameter. Using this.name tells Java you want the instance variable.
- Remember that a default constructor is only supplied if there are no constructors present

## Overloading Constructors

- When this is used as if it were a method, Java calls another constructor on the same instance of the class.
- this() has one special rule you need to know. If you choose to call it, the this() call must be the first noncommented statement in the constructor

# Final Fields

As you saw earlier in the chapter, final instance variables must be assigned a value exactly once. We saw this happen in the line of the declaration and in an instance initializer. There is one more location this assignment can be done: in the constructor.
```
public class MouseHouse {
  private final int volume;
  private final String name = "The Mouse House";
  public MouseHouse(int length, int width, int height) {
   volume = length * width * height;
  }}
```
The constructor is part of the initialization process, so it is allowed to assign final instance variables in it. By the time the constructor completes, all final instance variables must have been set.

# Order of Initialization

Chapter 1 covered the order of initialization. Now that you've learned about static initializers, it is time to revisit that. Unfortunately, you do have to memorize this list. We'll give you lots of practice, but you do need to know this order by heart.

- If there is a superclass, initialize it first (we'll cover this rule in the next chapter. For now, just say “no superclass” and go on to the next rule.)
- Static variable declarations and static initializers in the order they appear in the file.
- Instance variable declarations and instance initializers in the order they appear in the file.
- The constructor.

The next example is a little harder. Keep in mind that the four rules apply only if an object is instantiated. If the class is referred to without a new call, only rules 1 and 2 apply. The other two rules relate to instances and constructors. They have to wait until there is code to instantiate the object.

```
1: public class InitializationOrder {
2:   private String name = "Torchie";
3:   { System.out.println(name); }
4:   private static int COUNT = 0;
5:   static { System.out.println(COUNT); }
6:   { COUNT++;  System.out.println(COUNT); }
7:   public InitializationOrder() {
8:     System.out.println("constructor");
9:   }
10:  public static void main(String[] args) {
11:    System.out.println("read to construct");
12:    new InitializationOrder();
13:  }
14: }
```
The output looks like this:
```
0
read to construct
Torchie
1
constructor
```
Again, rule 1 doesn't apply because there is no superclass. Rule 2 tells us to look at the static variables and static initializers—lines 4 and 5, in that order. Line 5 outputs 0. Now that the statics are out of the way, the main() method can run. Next, we can use rule 3 to run the instance variables and instance initializers. Here that is lines 2 and 3, which output Torchie. Finally, rule 4 says to run the constructor—in this case, lines 7–9, which output constructor.

# CREATING IMMUTABLE CLASSES

One step in making a class immutable is to omit the setters. 
```
public class ImmutableSwan {
  private int numberEggs;
  public ImmutableSwan(int numberEggs) {
    this.numberEggs = numberEggs;
  }
  public int getNumberEggs() {
    return numberEggs;
  } }
```
In this example, we don't have a setter. We do have a constructor that allows a value to be set. Remember, immutable is only measured after the object is constructed. Immutable classes are allowed to have values. They just can't change after instantiation.

## Return Types in Immutable Classes

When you are writing an immutable class, be careful about the return types. On the surface, this class appears to be immutable since there is no setter:
```
public class NotImmutable {
   private StringBuilder builder;
   public NotImmutable(StringBuilder b) {
     builder = b;
   }
   public StringBuilder getBuilder() {
     return builder;
   } }
```
The problem is that it isn't really. Consider this code snippet:
```
StringBuilder sb = new StringBuilder("initial");
NotImmutable problem = new NotImmutable(sb);
sb.append(" added");
StringBuilder gotBuilder = problem.getBuilder();
gotBuilder.append(" more");
System.out.println(problem.getBuilder());
```
This outputs "initial added more"—clearly not what we were intending. The problem is that we are just passing the same StringBuilder all over. The caller has a reference since it was passed to the constructor. Anyone who calls the getter gets a reference too.
    
A solution is to make a copy of the mutable object. This is called a defensive copy.
```
public Mutable(StringBuilder b) {
  builder = new StringBuilder(b);
}
public StringBuilder getBuilder() {
  return new StringBuilder(builder);
}
```
Now the caller can make changes to the initial sb object and it is fine. Mutable no longer cares about that object after the constructor gets run. The same goes for the getter: callers can change their StringBuilder without affecting Mutable.
    
Another approach for the getter is to return an immutable object:
```
public String getValue() {
  return builder.toString();
}
```
There's no rule that says we have to return the same type as we are storing. String is safe to return because it is immutable in the first place.

# Writing Simple Lambdas

- Functional programming is a way of writing code more declaratively. You specify what you want to do rather than dealing with the state of objects. You focus more on expressions than loops.
- A lambda expression is a block of code that gets passed around. You can think of a lambda expression as an anonymous method. It has parameters and a body just like full-fledged methods do, but it doesn't have a name like a real method.
- In other words, a lambda expression is like a method that you can pass as if it were a variable.
- Only the simplest lambda expressions are on the OCA exam.

## A Lambda Example

Meta: Imprimir todos os animais de uma lista, de acordo com um critério

1) Classe Animal
```
public class Animal {
  private String species;
  private boolean canHop;
  private boolean canSwim;
  public Animal(String speciesName, boolean hopper, boolean swimmer) {
    species = speciesName;
    canHop = hopper;
    canSwim = swimmer;
  }
   public boolean canHop() { return canHop; }
   public boolean canSwim() { return canSwim; }
   public String toString() { return species; }
}
```
2) We plan to write a lot of different checks, so we want an interface
Interface CheckTrait
```
public interface CheckTrait {
  boolean test(Animal a);
}
```
3) The first thing we want to check is whether the Animal can hop
Class CheckIfHopper implements CheckTrait
```
public class CheckIfHopper implements CheckTrait {
  public boolean test(Animal a) {
    return a.canHop();
  }
}
```
4) Now we have everything that we need to write our code to find the Animals that hop
TraditionalSearch
```
1: public class TraditionalSearch {
2:   public static void main(String[] args) {
3:     List<Animal> animals = new ArrayList<Animal>();  // list of animals
4:     animals.add(new Animal("fish", false, true));
5:     animals.add(new Animal("kangaroo", true, false));
6:     animals.add(new Animal("rabbit", true, false));
7:     animals.add(new Animal("turtle", false, true));
8:
9:     print(animals, new CheckIfHopper());      // pass class that does check
10:   }
11:  private static void print(List<Animal> animals, CheckTrait checker) {
12:     for (Animal animal : animals) {
13:       if (checker.test(animal))               // the general check
14:         System.out.print(animal + " ");
15:     }
16:     System.out.println();
17:   }
18: }
```
Now what happens if we want to print the Animals that swim? Sigh. We need to write another class CheckIfSwims. Granted, it is only a few lines. Then we need to add a new line under line 9 that instantiates that class. That's two things just to do another check.
Why can't we just specify the logic we care about right here?
    
5) Basta alterar a linha
```
//print(animals, new CheckIfHopper());      // pass class that does check
```
Por
```
print(animals, a -> a.canHop());
print(animals, a -> a.canSwim());
```
How about Animals that cannot swim?
```
print(animals, a -> ! a.canSwim());
```

This code uses a concept called deferred execution. Deferred execution means that code is specified now but will run later. In this case, later is when the print() method calls it.

## Como isso funciona?
 
- We are passing this lambda as the second parameter of the print() method. That method expects a CheckTrait as the second parameter. Since we are passing a lambda instead, Java tries to map our lambda to that interface:
boolean test(Animal a);
- Since that interface's method takes an Animal, that means the lambda parameter has to be an Animal. And since that interface's method returns a boolean, we know the lambda returns a boolean.

## Syntax

These two lines do the exact same thing:
```
a -> a.canHop()
(Animal a) -> { return a.canHop(); }
```
The first example, shown in Figure 4.5, has three parts:
- Specify a single parameter with the name a
- The arrow operator to separate the parameter and body
- A body that calls a single method and returns the result of that method
    
The second example also has three parts; it's just more verbose:
- Specify a single parameter with the name a and stating the type is Animal. O tipo é opcional.
- The arrow operator to separate the parameter and body
- A body that has one or more lines of code, including a semicolon and a return statement. o return e o ; são necessários porque é um bloco.
    
The parentheses can only be omitted if there is a single parameter and its type is not explicitly stated. Java does this because developers commonly use lambda expressions this way and they can do as little typing as possible.
    
It shouldn't be news to you that we can omit braces when we only have a single statement. We did this with if statements and loops already. What is different here is that the rules change when you omit the braces. Java doesn't require you to type return or use a semicolon when no braces are used. This special shortcut doesn't work when we have two or more statements. At least this is consistent with using {} to create blocks of code elsewhere.
    
Let's look at some examples of valid lambdas. Pretend that there are valid interfaces that can consume a lambda with zero, one, or two String parameters.
```
3: print(() -> true);                                       // 0 parameters
4: print(a -> a.startsWith("test"));                        // 1 parameter
5: print((String a) -> a.startsWith("test"));               // 1 parameter
6: print((a, b) -> a.startsWith("test"));                   // 2 parameters
7: print((String a, String b) -> a.startsWith("test"));     // 2 parameters
```
Now let's make sure you can identify invalid syntax. Do you see what's wrong with each of these?
```
print(a, b -> a.startsWith("test"));                       // DOES NOT COMPILE
print(a -> { a.startsWith("test"); });               // DOES NOT COMPILE
print(a -> { return a.startsWith("test") });         // DOES NOT COMPILE
```
There is one more issue you might see with lambdas. We've been defining an argument list in our lambda expressions. Since Java doesn't allow us to redeclare a local variable, the following is an issue:
```
(a, b) -> { int a = 0; return 5;}     // DOES NOT COMPILE
```
We tried to redeclare a, which is not allowed. By contrast, the following line is okay because it uses a different variable name:
```
(a, b) -> { int c = 0; return 5;}
```

# PREDICATES

In our earlier example, we created an interface with one method:
```
boolean test(Animal a);
```
Lambdas work with interfaces that have only one method. These are called functional interfaces—interfaces that can be used with functional programming. (It's actually more complicated than this, but for the OCA exam this definition is fine.)
    
Luckily, Java recognizes that this is a common problem and provides such an interface for us. It's in the package java.util.function and the gist of it is as follows:
```
public interface Predicate<T> {
  boolean test(T t);
}
```

This means we don't need our own interface anymore and can put everything related to our search in one class:
```
1: import java.util.*;
2: import java.util.function.*;
3: public class PredicateSearch {
4:   public static void main(String[] args) {
5:     List<Animal> animals = new ArrayList<Animal>();
6:     animals.add(new Animal("fish", false, true));
7:
8:     print(animals, a -> a.canHop());
9:   }
10:  private static void print(List<Animal> animals, Predicate<Animal> checker) {
11:    for (Animal animal : animals) {
12:      if (checker.test(animal))
13:         System.out.print(animal + " ");
14:     }
15:     System.out.println();
16:  }
17: }
```
Java 8 even integrated the Predicate interface into some existing classes. There is only one you need to know for the exam. ArrayList declares a removeIf() method that takes a Predicate. 
Imagine we have a list of names for pet bunnies. We decide we want to remove all of the bunny names that don't begin with the letter h because our little cousin really wants us to choose an H name. We could solve this problem by writing a loop. Or we could solve it in one line:
```
3: List<String> bunnies = new ArrayList<>();
4: bunnies.add("long ear");
5: bunnies.add("floppy");
6: bunnies.add("hoppy");
7: System.out.println(bunnies);     // [long ear, floppy, hoppy]
8: bunnies.removeIf(s -> s.charAt(0) != 'h');
9: System.out.println(bunnies);     // [hoppy]
```
Line 8 takes care of everything for us. It defines a predicate that takes a String and returns a boolean. The removeIf() method does the rest.
For the OCA exam, you only need to know how to implement lambda expressions that use the Predicate interface. Remember the one method in the interface called test()? It takes any one reference type parameter and returns a boolean. 

# Exercises

- Which of the following compile? (Choose all that apply)
    - a. final static void method4() { }
    - b. public final int void method() { }
    - c. private void int method() { }
    - d. static final void method3() { }
    - e. void final method() {}
    - f. void public method() { }
    
Resp. A, D. Options A and D are correct because the optional specifiers are allowed in any order. Options B and C are incorrect because they each have two return types. Options E and F are incorrect because the return type is before the optional specifier and access modifier, respectively.

- How many compiler errors are in the following code?
```
1: public class RopeSwing {
2:   private static final String leftRope;
3:   private static final String rightRope;
4:   private static final String bench;
5:   private static final String name = "name";
6:   static {
7:     leftRope = "left";
8:     rightRope = "right";
9:   }
10:   static {
11:     name = "name";
12:     rightRope = "right";
13:   }
14:   public static void main(String[] args) {
15:     bench = "bench";
16:   }
17: }
```
E. static final variables must be set exactly once, and it must be in the declaration line or in a static initialization block. Line 4 doesn't compile because bench is not set in either of these locations. Line 15 doesn't compile because final variables are not allowed to be set after that point. Line 11 doesn't compile because name is set twice: once in the declaration and again in the static block. Line 12 doesn't compile because rightRope is set twice as well. Both are in static initialization blocks.

- Which of the following can replace line 2 to make this code compile? (Choose all that apply)
```
1: import java.util.*;
2: // INSERT CODE HERE
3: public class Imports {
4:  public void method(ArrayList<String> list) {
5:    sort(list);
6:  }
7: }
```
    - a. import static java.util.Collections;
    - b. import static java.util.Collections.*;
    - c. import static java.util.Collections.sort(ArrayList<String>);
    - d. static import java.util.Collections;
    - e. static import java.util.Collections.*;
    - f. static import java.util.Collections.sort(ArrayList<String>);
    
B. The two valid ways to do this are import static java.util.Collections.*; and import static java.util.Collections.sort;. Option A is incorrect because you can only do a static import on static members. Classes such as Collections require a regular import. Option C is nonsense as method parameters have no business in an import. Options D, E, and F try to trick you into reversing the syntax of import static.

- What is the result of the following program?
```
1: public class Squares {
2:   public static long square(int x) {
3:     long y = x * (long) x;
4:     x = -1;
5:     return y;
6:   }
7:   public static void main(String[] args) {
8:     int value = 9;
9:     long result = square(value);
10:     System.out.println(value);
11:   } }
```
    - a. -1
    - b. 9
    - c. 81
    - d. Compiler error on line 9.
    - e. Compiler error on a different line.
    
B. Since Java is pass-by-value and the variable on line 8 never gets reassigned, it stays as 9. In the method square, x starts as 9. y becomes 81 and then x gets set to –1. Line 9 does set result to 81. However, we are printing out value and that is still 9.

- Which of the following are output by the following code? (Choose all that apply)
```
public class StringBuilders {
  public static StringBuilder work(StringBuilder a, StringBuilder b) {
    a = new StringBuilder(“a”);
    b.append(“b”);
    return a;
  }
  public static void main(String[] args) {
    StringBuilder s1 = new StringBuilder(“s1”);
    StringBuilder s2 = new StringBuilder(“s2”);
    StringBuilder s3 = work(s1, s2);
    System.out.println(“s1 = ” + s1);
    System.out.println(“s2 = ” + s2);
    System.out.println(“s3 = ” + s3);
  }
}
```
B, D, E. Since Java is pass-by-reference, assigning a new object to a does not change the caller. Calling append() does affect the caller because both the method parameter and caller have a reference to the same object. Finally, returning a value does pass the reference to the caller for assignment to s3.

- Which of these classes compile and use a default constructor? (Choose all that apply)
```
public class Bird { }
public class Bird { public bird() {} }
public class Bird { public bird(String name) {} }
public class Bird { public Bird() {} }
public class Bird { Bird(String name) {} }
public class Bird { private Bird(int age) {} }
public class Bird { void Bird() { }
```
A, G. Options B and C don't compile because the constructor name must match the classname. Since Java is case sensitive, these don't match. Options D, E, and F all compile and provide one user-defined constructor. Since a constructor is coded, a default constructor isn't supplied. Option G defines a method, but not a constructor. Option A does not define a constructor, either. Since no constructor is coded, a default constructor is provided for options A and G.

- What is the result of the following?
```
1: public class Order {
2:   String value = "t";
3:   { value += "a"; }
4:   { value += "c"; }
5:   public Order() {
6:     value += "b";
7:   }
8:   public Order(String s) {
9:     value += s;
10:  }
11:  public static void main(String[] args) {
12:    Order order = new Order("f");
13:    order = new Order();
14:    System.out.println(order.value);
15:  } }
```
tacb. Line 4 instantiates an Order. Java runs the declarations and instance initializers first in the order they appear. This sets value to tacf. Line 5 creates another Order and initializes value to tacb. The object on line 5 is stored in the same variable line 4 used. This makes the object created on line 4 unreachable. When value is printed, it is the instance variable in the object created on line 5.

- What is the result of the following class?
```
1: import java.util.function.*;
2:
3: public class Panda {
4:   int age;
5:   public static void main(String[] args) {
6:     Panda p1 = new Panda();
7:     p1.age = 1;
8:     check(p1, p -> p.age < 5);
9:   }
10:   private static void check(Panda panda, Predicate<Panda> pred) {
11:     String result = pred.test(panda) ? "match" : "not match";
12:     System.out.print(result);
13: } }
```
match. This code is correct. Line 8 creates a lambda expression that checks if the age is less than 5. Since there is only one parameter and it does not specify a type, the parentheses around the type parameter are optional. Line 10 uses the Predicate interface, which declares a test() method.

- What is the result of the following code?
```
1: interface Climb {
2:   boolean isTooHigh(int height, int limit);
3: }
4:
5: public class Climber {
6:   public static void main(String[] args) {
7:   check((h, l) -> h.append(l).isEmpty(), 5);
8:   }
9:   private static void check(Climb climb, int height) {
10:    if (climb.isTooHigh(height, 10))
11:      System.out.println("too high");
12:    else
13:      System.out.println("ok");
14:  }
15: }
```
Compiler error on line 7. The interface takes two int parameters. The code on line 7 attempts to use them as if one is a StringBuilder. It is tricky to use types in a lambda when they are implicitly specified. Remember to check the interface for the real type.

- Which of the following lambda expressions can fill in the blank? (Choose all that apply)
```
List<String> list = new ArrayList<>();
list.removeIf(___________________);
```
    - s -> s.isEmpty()
    - s -> {s.isEmpty()}
    - s -> {s.isEmpty();}
    - s -> {return s.isEmpty();}
    - String s -> s.isEmpty()
    - (String s) -> s.isEmpty()
    
A, D, F. removeIf() expects a Predicate, which takes a parameter list of one parameter using the specified type. Options B and C are incorrect because they do not use the return keyword. It is required inside braces for lambda bodies. Option E is incorrect because it is missing the parentheses around the parameter list. This is only optional for a single parameter with an inferred type.

- Which lambda can replace the MySecret class to return the same value? (Choose all that apply)
```
interface Secret {
  String magic(double d);
}
class MySecret implements Secret {
  public String magic(double d) {
    return "Poof";
  }
}
```
    - caller((e) -> "Poof");
    - caller((e) -> {"Poof"});
    - caller((e) -> { String e = ""; "Poof" });
    - caller((e) -> { String e = ""; return "Poof"; });
    - caller((e) -> { String e = ""; return "Poof" });
    - caller((e) -> { String f = ""; return "Poof"; });
    
A, F. Option B is incorrect because it does not use the return keyword. Options C, D, and E are incorrect because the variable e is already in use from the lambda and cannot be redefined. Additionally, option C is missing the return keyword and option E is missing the semicolon.