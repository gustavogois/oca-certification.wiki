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








