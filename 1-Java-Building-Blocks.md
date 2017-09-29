# Comments

The line with ferret is interesting in that it doesn't compile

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

# CLASSES VS. FILES

- You can even put two classes in the same file. When you do so, at most one of the classes in the file is allowed to be public.
- If you do have a public class, it needs to match the filename. public class Animal2 would not compile in a file named Animal.java.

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