# Strings

## Concatenation

- There aren't a lot of rules to know for this, but you have to know them well:
1.If both operands are numeric, + means numeric addition.
2.If either operand is a String, + means concatenation.
3.The expression is evaluated left to right.
```
System.out.println(1 + 2);           // 3
System.out.println("a" + "b");       // ab
System.out.println("a" + "b" + 3);   // ab3
System.out.println(1 + 2 + "c");     // 3c
```

## Immutability

- Once a String object is created, it is not allowed to change. Immutable classes in Java are final, and subclasses can't add mutable behavior.

- Lembrar que se não pegar o retorno dos métodos, por ser imutável, a String não é alterada. No exemplo abaixo, é impresso "12".
```
String s1 = "1";
String s2 = s1.concat("2");
s2.concat("3");
System.out.println(s2);
```

## String Pool

- The string pool contains literal values that appear in your program. For example, “name” is a literal and therefore goes into the string pool. myObject.toString() is a string but not a literal, so it does not go into the string pool.
- The former says to use the string pool normally. The second says “No, JVM. I really don't want you to use the string pool. Please create a new object for me even though it is less efficient.”
```
String name = "Fluffy";
String name = new String("Fluffy");
```

## Important String Methods

- length()
    - Assinatura:
```
int length()
```
    - Exemplos:
```
String string = "animals";
System.out.println(string.length());  // 7
``` 
- charAt()
    - Assinatura
```
char charAt(int index)
```
    - Exemplos:
```
String string = "animals";
System.out.println(string.charAt(0));  // a
System.out.println(string.charAt(6));  // s
System.out.println(string.charAt(7));  // throws exception
```
- indexOf()
    - indexOf can work with an individual character or a whole String as input. It can also start from a requested position.
    - Assinaturas:
```
int indexOf(char ch)
int indexOf(char ch, index fromIndex)
int indexOf(String str)
int indexOf(String str, index fromIndex)
```
    - Exemplos:
```
String string = "animals";
System.out.println(string.indexOf('a'));         // 0
System.out.println(string.indexOf("al"));        // 4
System.out.println(string.indexOf('a', 4));      // 4
System.out.println(string.indexOf("al", 5));     // -1
```
    - Unlike charAt(), the indexOf() method doesn't throw an exception if it can't find a match. indexOf() returns –1 when no match is found.
- substring()
    - Assinaturas:
```
int substring(int beginIndex)
int substring(int beginIndex, int endIndex)
```
- toLowerCase() and toUpperCase()
    - Assinaturas
```
String toLowerCase(String str)
String toUpperCase(String str)
```
    - Exemplos
```
String string = "animals";
System.out.println(string.toUpperCase());  // ANIMALS
System.out.println("Abc123".toLowerCase());  // abc123
```
- equals() and equalsIgnoreCase()
    - The equals() method checks whether two String objects contain exactly the same characters in the same order. The equalsIgnoreCase() method checks whether two String objects contain the same characters with the exception that it will convert the characters' case if needed.
    - Assinaturas:
```
boolean equals(String str)
boolean equalsIgnoreCase(String str)
```
    - Exemplos:
```
System.out.println("abc".equals("ABC"));  // false
System.out.println("ABC".equals("ABC"));  // true
System.out.println("abc".equalsIgnoreCase("ABC"));  // true
```
- startsWith() and endsWith()
    - Assinaturas:
```
boolean startsWith(String prefix)
boolean endsWith(String suffix)
```
    - Exemplos:
```
System.out.println("abc".startsWith("a")); // true
System.out.println("abc".startsWith("A")); // false
System.out.println("abc".endsWith("c")); // true
System.out.println("abc".endsWith("a")); // false
```
- contains()
    - Assinaturas:
```
boolean contains(String str)
```
    - Exemplos:
```
System.out.println("abc".contains("b")); // true
System.out.println("abc".contains("B")); // false
```
- replace()
    - There's a version that takes char parameters as well as a version that takes CharSequence parameters. A CharSequence is a general way of representing several classes, including String and StringBuilder. It's called an interface, which we'll cover in Chapter 5, “Class Design.”
    - Assinaturas:
```
String replace(char oldChar, char newChar)
String replace(CharSequence oldChar, CharSequence newChar)
```
    - Exemplos:
```
System.out.println("abcabc".replace('a', 'A')); // AbcAbc
System.out.println("abcabc".replace("a", "A")); // AbcAbc
```
- trim()
    - In terms of the exam, whitespace consists of spaces along with the \t (tab) and \n (newline) characters. Other characters, such as \r (carriage return), are also included in what gets trimmed
    - Assinaturas:
```
public String trim()
```
    - Exemplos:
```
System.out.println("abc".trim());           // abc
System.out.println("\t   a b c\n".trim()); // a b c
```
## StringBuilder

- Unlike the String class, StringBuilder is not immutable.
- **When we chained String method calls, the result was a new String with the answer. Chaining StringBuilder objects doesn't work this way. Instead, the StringBuilder changes its own state and returns a reference to itself!**
- What do you think this example prints?
```
4: StringBuilder a = new StringBuilder("abc");
5: StringBuilder b = a.append("de");
6: b = b.append("f").append("g");
7: System.out.println("a=" + a);
8: System.out.println("b=" + b);
```
Did you say both print "abcdefg"? Good
- There are three ways to construct a StringBuilder:
```
StringBuilder sb1 = new StringBuilder();
StringBuilder sb2 = new StringBuilder("animal");
StringBuilder sb3 = new StringBuilder(10);
```
### IMPORTANT STRINGBUILDER METHODS
- charAt(), indexOf(), length(), and substring()
    - These four methods work exactly the same as in the String class. Be sure you can identify the output of this example:
```
StringBuilder sb = new StringBuilder("animals");
String sub = sb.substring(sb.indexOf("a"), sb.indexOf("al"));
int len = sb.length();
char ch = sb.charAt(6);
System.out.println(sub + " " + len + " " + ch);
```
The correct answer is anim 7 s
    
Notice that substring() returns a String rather than a StringBuilder. That is why sb is not changed. substring() is really just a method that inquires about where the substring happens to be.
- append()
    - Assinaturas:
        - StringBuilder append(String str)
        - Temos mais de 10 outras:
```
StringBuilder sb = new StringBuilder().append(1).append('c');
sb.append("-").append(true);
System.out.println(sb);      // 1c-true
```
- insert()
    -  Just like append(), there are lots of method signatures for different types.
```
StringBuilder insert(int offset, String str)
```
```
3: StringBuilder sb = new StringBuilder("animals");
4: sb.insert(7, "-");                   // sb = animals-
5: sb.insert(0, "-");                   // sb = -animals-
6: sb.insert(4, "-");                   // sb = -ani-mals
7: System.out.println(sb);
```
- delete() and deleteCharAt()
```
StringBuilder delete(int start, int end)
StringBuilder deleteCharAt(int index)
```
```
StringBuilder sb = new StringBuilder("abcdef");
sb.delete(1, 3);                  // sb = adef
sb.deleteCharAt(5);                   // throws an exception
```
However, the remaining value is only four characters long, so it throws a StringIndexOutOfBoundsException
- reverse()
```
StringBuilder reverse()
```
```
StringBuilder sb = new StringBuilder("ABC");
sb.reverse();
System.out.println(sb);
```
- toString()
```
String toString()
```
```
String s = sb.toString();
```
### STRINGBUILDER VS. STRINGBUFFER
- StringBuffer does the same thing but more slowly because it is thread safe. You'll learn about threads for the OCP exam. In theory, you don't need to know about StringBuffer on the exam at all. However, we bring this up anyway, since an older question might still be left on the exam.

## Understanding Equality

- Let's now visit the more complex and confusing scenario, String equality, made so in part because of the way the JVM reuses String literals:
```
String x = "Hello World";
String y = "Hello World";
System.out.println(x == y);    // true
```
```
String x = "Hello World";
String z = " Hello World".trim();
System.out.println(x == z); // false
```
In this example, we don't have two of the same String literal. Although x and z happen to evaluate to the same string, one is computed at runtime. Since it isn't the same at compile-time, a new String object is created.
```
String x = new String("Hello World");
String y = "Hello World";
System.out.println(x == y); // false
```
```
String x = "Hello World";
String z = " Hello World".trim();
System.out.println(x.equals(z)); // true
```
This works because the authors of the String class implemented a standard method called equals to check the values inside the String rather than the String itself. If a class doesn't have an equals method, Java determines whether the references point to the same object—which is exactly what == does. 
# Understanding Java Arrays
- If we didn't want to use a String for some reason, we could use an array of char primitives directly:
```
char[] letters;
```
- The most common way to create an array looks like this:
```
int[] numbers1 = new int[3];
```
- Another way to create an array is to specify all the elements it should start out with:
```
int[] numbers2 = new int[] {42, 55, 99};
```
- As a shortcut, Java lets you write this:
```
int[] numbers2 = {42, 55, 99};
```
This approach is called an anonymous array. It is anonymous because you don't specify the type and size.
- Finally, you can type the [] before or after the name, and adding a space is optional. This means that all four of these statements do the exact same thing:
```
int[] numAnimals;
int [] numAnimals2;
int numAnimals3[];
int numAnimals4 [];
```
- A primeira são dois arrays de inteiros, a segunda é um array e um int:
```
int[] ids, types;
int ids[], types;
```
- Atenção ao que acontece na impressão do array e também no equals (é um object! Não avalia o conteúdo do array...)
```
public class ArrayType {
  public static void main(String args[]) {
    String [] bugs = { "cricket", "beetle", "ladybug" };
    String [] alias = bugs;
    System.out.println(bugs.equals(alias));     // true
    System.out.println(bugs.toString()); // [Ljava.lang.String;@160bc7c0
} }
```
- Since Java 5, Java has provided a method that prints an array nicely: java.util.Arrays.toString(bugs) would print [cricket, beetle, ladybug]. The exam tends not to use it because most of the questions on arrays were written a long time ago. Regardless, this is a useful method when testing your own code.
- Um array de Strings does not allocate space for the String objects. Instead, it allocates space for a reference to where the objects are really stored.
- As a quick review, what do you think this array points to?
```
class Names {
  String names[];
}
```
The answer is null. The code never instantiated the array so it is just a reference variable to null. 
- Line 7 (abaixo) is where this gets interesting. From the point of view of the compiler, this is just fine. A StringBuilder object can clearly go in an Object[]. The problem is that we don't actually have an Object[]. We have a String[] referred to from an Object[] variable. At runtime, the code throws an ArrayStoreException. You don't need to memorize the name of this exception, but you do need to know that the code will throw an exception.
```
3: String[] strings = { "stringValue" };
4: Object[] objects = strings;
5: String[] againStrings = (String[]) objects;
6: againStrings[0] = new StringBuilder();   // DOES NOT COMPILE
7: objects[0] = new StringBuilder();        // careful!
```