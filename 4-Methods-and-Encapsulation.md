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
``´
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

