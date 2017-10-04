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

