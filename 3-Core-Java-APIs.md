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
- Lembrar que length é uma propriedade
```
4: String[] mammals = {"monkey", "chimp", "donkey"};
5: System.out.println(mammals.length);           // 3
```
- To make sure you understand how length works, what do you think this prints?
```
String[] birds = new String[6];
System.out.println(birds.length);
```
The answer is 6. Even though all 6 elements of the array are null, there are still 6 of them. length does not consider what is in the array; it only considers how many slots have been allocated.
- É preciso importar a classe Arrays de java.util
- Numbers sort before letters and uppercase sorts before lowercase
## Searching
- Java also provides a convenient way to search—but only if the array is already sorted.
- Binary search rules
    - Target element found in sorted array - Index of match
    - Target element not found in sorted array - Negative value showing one smaller than the ­negative of index, where a match needs to be inserted to preserve sorted order
    - Unsorted array - A surprise—this result isn't predictable
- Let's try out these rules with an example:
```
3: int[] numbers = {2,4,6,8};
4: System.out.println(Arrays.binarySearch(numbers, 2)); // 0
5: System.out.println(Arrays.binarySearch(numbers, 4)); // 1
6: System.out.println(Arrays.binarySearch(numbers, 1)); // -1
7: System.out.println(Arrays.binarySearch(numbers, 3)); // -2
8: System.out.println(Arrays.binarySearch(numbers, 9)); // -5
```
- multidimensional
```
int[][] differentSize = {{1, 4}, {3}, {9,8,7}};
```
- Another way to create an asymmetric array is to initialize just an array's first dimension, and define the size of each array component in a separate statement:
```
int [][] args = new int[4][];
args[0] = new int[5];
args[1] = new int[3];
```
## ArrayList
- Também necessita do import de java.util
- there are three ways to create an ArrayList:
```
ArrayList list1 = new ArrayList();
ArrayList list2 = new ArrayList(10);
ArrayList list3 = new ArrayList(list2);
```
The second says to create an ArrayList containing a specific number of slots, but again not to assign any
- Java 5 allows you to tell the compiler what the type would be by specifying it between < and >. Starting in Java 7, you can even omit that type from the right side. The < and > are still required, though. This is called the diamond operator because <> looks like a diamond.
```
ArrayList<String> list4 = new ArrayList<String>();
ArrayList<String> list5 = new ArrayList<>();
```
- Before reading any further, you are going to see something new in the method signatures: a “class” named E. Don't worry—it isn't really a class. E is used by convention in generics to mean “any class that this array can hold.” If you didn't specify a type when creating the ArrayList, E means Object. Otherwise, it means the class you put between < and >.
### add()
- Don't worry about the boolean return value. It always returns true. It is there because other classes in the collections family need a return value in the signature when adding an element.
```
boolean add(E element)
void add(int index, E element)
```
- Perceba que é possível criar um ArrayList sem especificar seu tipo:
```
ArrayList list = new ArrayList();
list.add("hawk");          // [hawk]
list.add(Boolean.TRUE);    // [hawk, true]
System.out.println(list);  // [hawk, true]
```
This is okay because we didn't specify a type for ArrayList; therefore, the type is Object, which includes everything except primitives.
- Não compila:
```
ArrayList<String> safer = new ArrayList<>();
safer.add("sparrow");
safer.add(Boolean.TRUE);    // DOES NOT COMPILE
```
- Now let's try adding multiple values to different positions.
```
4: List<String> birds = new ArrayList<>();
5: birds.add("hawk");            // [hawk]
6: birds.add(1, "robin");        // [hawk, robin]
7: birds.add(0, "blue jay");     // [blue jay, hawk, robin]
8: birds.add(1, "cardinal");     // [blue jay, cardinal, hawk, robin]
9: System.out.println(birds);    // [blue jay, cardinal, hawk, robin]
```
### remove()
- The remove() methods remove the first matching value in the ArrayList or remove the element at a specified index. The method signatures are as follows:
```
boolean remove(Object object)
E remove(int index)
```
This time the boolean return value tells us whether a match was removed. The E return type is the element that actually got removed.
    
Since calling remove() with an int uses the index, an index that doesn't exist will throw an exception.
### set()
- The set() method changes one of the elements of the ArrayList without changing the size.
```
E set(int index, E newElement)
```
The E return type is the element that got replaced.
### isEmpty() and size()
```
boolean isEmpty()
int size()
```
- as with StringBuilder, we don't use the capacity in determining size or length. After adding elements, the size becomes positive and it is no longer empty.
```
System.out.println(birds.isEmpty());     // true
System.out.println(birds.size());     // 0
birds.add("hawk");                    // [hawk]
birds.add("hawk");                    // [hawk, hawk]
System.out.println(birds.isEmpty());     // false
System.out.println(birds.size());     // 2
```
### clear()
- The clear() method provides an easy way to discard all elements of the ArrayList. The method signature is as follows:
```
void clear()
```
### contains()
- The contains() method checks whether a certain value is in the ArrayList. The method signature is as follows:
```
boolean contains(Object object)
```
- This method calls equals() on each element of the ArrayList to see whether there are any matches. Since String implements equals(), this works out well.
```
List<String> birds = new ArrayList<>();
birds.add("hawk");                         // [hawk]
System.out.println(birds.contains("hawk")); // true
System.out.println(birds.contains("robin")); // false
```
### equals()
- Finally, ArrayList has a custom implementation of equals() so you can compare two lists to see if they contain the same elements in the same order.
```
boolean equals(Object object)
```
# Wrapper Classes
- Classes:
    - boolean	Boolean	new Boolean(true)
    - byte	Byte	new Byte((byte) 1)
    - short	Short	new Short((short) 1)
    - int	Integer	new Integer(1)
    - long	Long	new Long(1)
    - float	Float	new Float(1.0)
    - double	Double	new Double(1.0)
    - char	Character	new Character('c')
- You don't need to know much about the constructors or intValue() type methods for the exam because autoboxing has removed the need for them (see the next section).
- There are also methods for converting a String to a primitive or wrapper class. You do need to know these methods. The parse methods, such as parseInt(), return a primitive, and the valueOf() method returns a wrapper class.
```
int primitive = Integer.parseInt("123");
Integer wrapper = Integer.valueOf("123");
```
If the String passed in is not valid for the given type, Java throws an exception. In these examples, letters and dots are not valid for an integer value:
```
int bad1 = Integer.parseInt("a");               // throws NumberFormatException
Integer bad2 = Integer.valueOf("123.45");       // throws NumberFormatException
```
- Before you worry, the exam won't make you recognize that the method parseInt() is used rather than parseInteger(). You simply need to be able to recognize the methods when put in front of you. Also, the Character class doesn't participate in the parse/valueOf methods. Since a String is made up of characters, you can just call charAt() normally.
# Autoboxing
- Since Java 5, you can just type the primitive value and Java will convert it to the relevant wrapper class for you. This is called autoboxing. 
- On line 4, we add a null to the list. This is legal because a null reference can be assigned to any reference variable. On line 5, we try to unbox that null to an int primitive. This is a problem. Java tries to get the int value of null. Since calling any method on null gives a NullPointerException, that is just what we get. Be careful when you see null in relation to autoboxing.
```
3: List<Integer> heights = new ArrayList<>();
4: heights.add(null);
5: int h = heights.get(0);          // NullPointerException
```
# CONVERTING BETWEEN ARRAY AND LIST
- Let's start with turning an ArrayList into an array:
```
3: List<String> list = new ArrayList<>();
4: list.add("hawk");
5: list.add("robin");
6: Object[] objectArray = list.toArray();
7: System.out.println(objectArray.length);     // 2
8: String[] stringArray = list.toArray(new String[0]);
9: System.out.println(stringArray.length);     // 2
```
Line 8 specifies the type of the array and does what we actually want. The advantage of specifying a size of 0 for the parameter is that Java will create a new array of the proper size for the return value. If you like, you can suggest a larger array to be used instead. If the ArrayList fits in that array, it will be returned. Otherwise, a new one will be created.
- Converting from an array to a List is more interesting. **The original array and created array backed List are linked. When a change is made to one, it is available in the other. It is a fixed-size list and is also known a backed List because the array changes with it. Pay careful attention to the values here:**
```
20: String[] array = { "hawk", "robin" };     // [hawk, robin]
21: List<String> list = Arrays.asList(array); // returns fixed size list
22: System.out.println(list.size());     // 2
23: list.set(1, "test");          // [hawk, test]
24: array[0] = "new";               // [new, test]
25: for (String b : array) System.out.print(b + " "); // new test
26: list.remove(1);     // throws UnsupportedOperation Exception
```
Line 21 converts the array to a List. Note that it isn't the java.util.ArrayList we've grown used to. It is a fixed-size, backed version of a List.
- Veja este exercício que eu fiz:
```
String[] array = { "hawk", "robin" };     // [hawk, robin]
List<String> list = Arrays.asList(array); // returns fixed size list
System.out.println(list.size());     // 2
//list.set(1, "test");          // [hawk, test]
array[0] = "new";               // [new, test]
System.out.println(Arrays.toString(array)); // new robin
for(String b: list)			// new Robin
    System.out.print(b + " ");
```
## Sorting
- Sorting an ArrayList is very similar to sorting an array. You just use a different helper class:
```
List<Integer> numbers = new ArrayList<>();
numbers.add(99);
numbers.add(5);
numbers.add(81);
Collections.sort(numbers);
System.out.println(numbers); [5, 81, 99]
```
# Working with Dates and Times
- As with an ArrayList, you need an import statement to work with the date and time classes. Most of them are in the java.time package.
- When working with dates and times, the first thing to do is decide how much information you need. The exam gives you three choices:
    - LocalDate Contains just a date—no time and no time zone. A good example of LocalDate is your birthday this year. It is your birthday for a full day regardless of what time it is.
    - LocalTime Contains just a time—no date and no time zone. A good example of LocalTime is midnight. It is midnight at the same time every day.
    - LocalDateTime Contains both a date and time but no time zone. A good example of LocalDateTime is “the stroke of midnight on New Year's.” Midnight on January 2 isn't nearly as special, and clearly an hour after midnight isn't as special either.
```
System.out.println(LocalDate.now());
System.out.println(LocalTime.now());
System.out.println(LocalDateTime.now());
```
- Both of these examples create the same date:
```
LocalDate date1 = LocalDate.of(2015, Month.JANUARY, 20);
LocalDate date2 = LocalDate.of(2015, 1, 20);
```
For months in the new date and time methods, Java counts starting from 1 like we human beings do
- When creating a time, you can choose how detailed you want to be. You can specify just the hour and minute, or you can add the number of seconds. You can even add nanoseconds if you want to be very precise. (A nanosecond is a billionth of a second—you probably won't need to be that specific.)
```
LocalTime time1 =  LocalTime.of(6, 15);               // hour and minute
LocalTime time2 =  LocalTime.of(6, 15, 30);          // + seconds
LocalTime time3 =  LocalTime.of(6, 15, 30, 200);     // + nanoseconds
```
- We can combine dates and times:
```
LocalDateTime dateTime1 = LocalDateTime.of(2015, Month.JANUARY, 20, 6, 15, 30);
LocalDateTime dateTime2 = LocalDateTime.of(date1, time1);
```
- The date and time classes have private constructors to force you to use the static methods. The exam creators may try to throw something like this at you:
```
LocalDate d = new LocalDate(); // DOES NOT COMPILE
```
- Another trick is to see what happens when you pass invalid numbers to of(). For example:
```
LocalDate.of(2015, Month.JANUARY, 32)     // throws DateTimeException
```
## Manipulating Dates and Times
```
12: LocalDate date = LocalDate.of(2014, Month.JANUARY, 20);
13: System.out.println(date);          // 2014-01-20
14: date = date.plusDays(2);
15: System.out.println(date);          // 2014-01-22
16: date = date.plusWeeks(1);
17: System.out.println(date);          // 2014-01-29
18: date = date.plusMonths(1);
19: System.out.println(date);          // 2014-02-28
20: date = date.plusYears(5);
21: System.out.println(date);          // 2019-02-28
```
- When you have a lot of manipulations to make, this chaining comes in handy. There are two ways the exam creators can try to trick you. What do you think this prints?
```
LocalDate date = LocalDate.of(2020, Month.JANUARY, 20);
date.plusDays(10);
System.out.println(date);
```
It prints January 20, 2020. Adding 10 days was useless because we ignored the result. Whenever you see immutable types, pay attention to make sure the return value of a method call isn't ignored.
- The exam also may test to see if you remember what each of the date and time objects includes. Do you see what is wrong here?
```
LocalDate date = LocalDate.of(2020, Month.JANUARY, 20);
date = date.plusMinutes(1);     // DOES NOT COMPILE
```
- If you do need to communicate across time zones, ZonedDateTime handles them.

# Fora do exame, mas útil
- This topic isn't on the exam, but merging varargs with ArrayList conversion allows you to create an ArrayList in a cool way:
```
List<String> list = Arrays.asList("one", "two");
```