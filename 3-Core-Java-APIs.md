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
