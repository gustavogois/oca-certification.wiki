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






