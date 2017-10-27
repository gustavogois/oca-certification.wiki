# Assessment Test

```
1: public class _C {
2:  private static int $;
3:  public static void main(String[] main) {
4:    String a_b;
5:    System.out.print($);
6:    System.out.print(a_b);
7:  } }
```

- Compilation Error on line 6: Local variables require assignment before referencing them
- Identifiers may begin with a letter, underscore, or dollar sign
- If a_b was an instance variable, the code would compile and output 0null.

```
1: interface HasTail { int getTailLength(); }
2: abstract class Puma implements HasTail {
3:   protected int getTailLength() {return 4;}
4: }
5: public class Cougar extends Puma {
6:    public static void main(String[] args) {
7:      Puma puma = new Puma();
8:      System.out.println(puma.getTailLength());
9:    }
10:
11:  public int getTailLength(int length) {return 2;}
12: }
```
- First, the method getTailLength() in the interface HasTail is assumed to be public, since it is part of an interface. The implementation of the method on line 3 is therefore an invalid override, as protected is a more restrictive access modifier than public.
- Next, the class Cougar implements an overloaded version of getTailLength(), but since the declaration in the parent class Puma is invalid, it needs to implement a public version of the method. Since it does not, the declaration of Puma is invalid, The code will not compile because of line 5.

```
int[] array = {6,9,8};
List<Integer> list = new ArrayList<>();
list.add(array[0]);
list.add(array[2]);
list.set(1, array[1]);
list.remove(0);
System.out.println(list);
```
- Code compile, so 'array' can be used!
- output: [9]. That is, if you pass a String List, it prints the values from the list.
```
1: public class Deer {
2:  public Deer() { System.out.print("Deer"); }
3:  public Deer(int age) { System.out.print("DeerAge"); }
4:  private boolean hasHorns() { return false; }
5:  public static void main(String[] args) {
6:    Deer deer = new Reindeer(5);
7:    System.out.println(","+deer.hasHorns());
8:  }
9: }
10: class Reindeer extends Deer {
11:  public Reindeer(int age) { System.out.print("Reindeer"); }
12:  public boolean hasHorns() { return true; }
13: } 
```
Output: DeerReindeer,false. The code compiles and runs without issue, so options G and H are incorrect. First, the Reindeer object is instantiated using the constructor that takes an int value. Since there is no explicit call to the parent constructor, the default no-argument super() is inserted as the first line of the constructor. The output is then Deer, followed by Reindeer in the child constructor, so only options A and B can be correct. Next, the method hasHorns() looks like an overridden method, but it is actually a hidden method since it is declared private in the parent class. Because the hidden method is referenced in the parent class, the parent version is used, so the code outputs false, and option A is the correct answer.

- One question: Runtime exceptions are commonly thrown by both the JVM and programmer code. I thought that only JVM...

```
1:  import java.util.*;
2:  public class Grasshopper {
3:  public Grasshopper(String n) {
4:     name = n;
5:  }
6:  public static void main(String[] args) {
7:    Grasshopper one = new Grasshopper("g1");
8:    Grasshopper two = new Grasshopper("g2");
9:    one = two;
10:   two = null;
11:   one = null;
12: }
13:   private String name; }
```
- Immediately after line 9, only Grasshopper g1 is eligible for garbage collection since both one and two point to Grasshopper g2. Immediately after line 10, we still only have Grasshopper g1 eligible for garbage collection. Reference one points to g1 and reference two is null. Immediately after line 11, both Grasshopper objects are eligible for garbage collection since both one and two point to null.
Note: look the objects, not the variables...

```
1: public class Egret {
2:   private String color;
3:   public Egret() {
4:     this("white");
5:   }
6:   public Egret(String color) {
7:     color = color;
8:   }
9:   public static void main(String[] args) {
10:    Egret e = new Egret();
11:    System.out.println("Color:" + e.color);
12:   }
13: }
```
- Remember that you can access a private attribute of the class, inside the class!

```
public interface CanSwim {}
public class Amphibian implements CanSwim {}
class Tadpole extends Amphibian {}
public class FindAllTadPole {
  public static void main(String[] args) {
    List<Tadpole> tadpoles = new ArrayList<Tadpole>();
    for(Amphibian amphibian : tadpoles) {
      ___________ tadpole = amphibian;
} } }
```
- Tadpole is incorrect, due an explicit cast to Tadpole on the right-hand side of the expression would be required to allow the code to compile

What individual changes, if any, would allow the following code to compile? (Choose all that apply)
```
1: public interface Animal { public default String getName() { return null; } }
2: interface Mammal { public default String getName() { return null; } }
3: abstract class Otter implements Mammal, Animal {}
```
The code compiles without issue.
Remove the default method modifier and method implementation on line 1.
Remove the default method modifier and method implementation on line 2.
Remove the default method modifier and method implementation on lines 1 and 2.
Change the return value on line 1 from null to "Animal".
Override the getName() method with an abstract method in the Otter class.
Override the getName() method with a concrete method in the Otter class.

Answer: D, F, G. The code does not compile, since a class cannot inherit two interfaces that both define default methods with the same signature, unless the class implementing the interfaces overrides it with an abstract or concrete method. Therefore, option A is incorrect and options F and G are correct. The alternate approach is to make the getName() method abstract in the interfaces, because an interface may inherit two abstract methods with the same signature. The change must be made to both interfaces, though, so options B and C are incorrect if taken individually, and option D is correct since the changes are taken together.

- Other question: Exception is checked exception!

# Simulado 01

Fixar:
- Checked Exceptions incluem Exception e suas subclasses, exceto RuntimeException
- Object vs. Reference
    - O tipo do objeto determina quais propriedades do objetos existem em memória
    - O tipo da referência do objeto determina quais métodos e variáveis são acessíveis
- Exclusive OR (^) is only true se os operandos são diferentes
- Em Java binary operator:
    - Se dois valores tem tipos diferentes, Java automaticamente promove o MENOR para o MAIOR
    - Se um é integral e o outro é floating-point, ele promove o integral para floating-point
    - byte, short e char são primeiro promovidos para int, mesmo que nenhum dos operandos seja int!
- casting primitive values
    - Necessário sempre que vamos de um maior para um menor tipo (não encaixa) ou convertendo de um floating-point para um integral
    - Com o compound assignment operator não precisamos fazer o cast, ele já faz
- Lambda
    - Mínimo: a -> a.canHop()
    - (Animal a) -> {return a.canHop();}
        - Lembrar que se não houver parâmetro, à esquerda da seta pode estar vazio
		- Os parênteses são opcionais caso exista apenas um argumento
        - O tipo do parâmetro é opcional. No entanto, se especificar para um tem que especificar para todos.
        - Se houver apenas um statement, as chaves e ; são opcionais. Se houver chaves, não são opcionais
        - 
- Numbers sort before letters and uppercase sorts before lowercase
- Sempre que o código começar com 1, ter atenção para verificar se não falta nenhum import!
- Exception é uma Checked Exception
- int[] e String[] não são compatíveis
- Métodos de LocalDate podem ser chamados encadeados:
```
LocalDate date = LocalDate.of(2018, Month.APRIL, 30).plusMonths(-1).plusYears(20);
```
- Classes X Arquivos:
    - Ao termos 2 classes em um arquivo serão gerados dois arquivos .class, um para cada classe.
    - A questão da classe ter que ser do mesmo nome do arquivo é necessária para classes públicas apenas
- String
	- substring()
	- charAt retorna um caracter. Portanto, se o retorno for para uma String, dará um erro de compilação.
	- anonymous initializer só é permitido na declaração. Portanto o código abaixo NÃO compila
```
String[] grades; grades = {"B", "C"};
```
O código abaixo compila:
```
String[] grades = {"B", "C"};
```
- Array: Os parênteses podem ser antes ou após o nome da referência, com espaço ou sem.
- Todos os métodos em uma interface são públicos, mesmo que não utilizemos a palavra public. Sendo assim, teremos um erro de compilação caso uma classe concreta implemente um desses métodos com o modificador de acesso default (vazio), pois será mais restrito que o da interface. Ou seja, tem que ser public!
- Java 8 date and time classes estão no pacote java.time
- Interfaces suportam heranças múltiplas!
- Somente em 'case' statements, the terms must be compile-time constant values
- Verificar se o main tem a assinatura correta!
- Para usar += ou algo do tipo, a variável do lado esquerdo deve já ter sido inicializada. O código abaixo não compila, caso z não tenha sido inicializado:
```
int z += 4;
```
- Atenção ao não retorno (mesmo void!) do construtor!

# Segundo simulado

- O correto é 'import static' e não o contrário
- StringBuilder tem 4 construtores:
    - StringBuilder()
    - StringBuilder(CharSequence seq)
    - StringBuilder(int capacity)
    - StringBuilder(String str)

- StringBuilder não implementa o método equals. Compila, mas mesmo idênticas o resultado é false.

- == dará erro de compilação se for utilizado para dois tipos de diferentes

- Estando no mesmo pacote, acessos default e protected são permitidos

- Uma vez que uma List não utiliza Generics, qualquer objeto pode ser adicionado nelas

- Existe o List.remove(Object 0) e o List.remove(int index) 

- Lambda: caso não haja parâmetro a ser passado, não é permitido ' -> 5', mas sim '() -> 5'

- Um método não pode ser private e abstract

- Dar uma lida novamente nos upcasts que são feitos em operações matemáticas

# Terceiro simulado

- De uma classe filha não acessamos um método private de uma classe pai (super.*)

- Se o programa tiver muitas instâncias para uma classe, o finalize() pode ser chamado várias vezes. Se o programa acabar antes da execução do garbage collection, finalize() nunca será chamado. Lembrando que o finalize() é invocado quando o objeto pela primeira vez sofre uma tentativa de ser limpo.

- Se houver cases duplicados em um switch, um com um literal e outro com uma variável final, por exemplo, dará erro de compilação. As seguintes expressões são válidas em um case: case (int)'a': e case 1*1:

- É possível criar uma lista da seguinte forma: 'List<Integer> l1 = new ArrayList();' ou 'List<Integer> l1 = new ArrayList<>();'

- Lembrar do método main:
    - antes de tudo tem que vir o modificador de acesso
    - depois os opcionais: static / final
    - depois o retorno

- List.equals() comparar o conteúdo das duas listas

- Como Java usa passagem por valor, o que é passado, no caso de um objeto, é uma cópia da referência do objeto. Sendo assim, se for feito um "reassignment" no objeto dentro do método, tudo o que for feito neste objeto não será percebido por quem invocou o método.

- No overriding é possível declarar a mesma exceção ou uma mais específica. Além de runtime exception.

- Decimal is not permitted in int. Exemplo não compila: int hundred = 100.00
    - Lembrando que o contrário não é verdadeiro, ou seja, um int "cabe" em um double.

- mm é minuto mas MM é mês. Portanto, para o exemplo abaixo:
```
LocalDateTime d = LocalDateTime.of(2015, 5, 10, 11, 22, 33)
DateTimeFormatter f = DateTimeFormatter.ofPattern("hh:MM");
System.out.println(d.format(f));
```
O resultado é 11:05

- List.remove(Object) ao não encontrar, retorna false

- Uma variável final static (ou static final) deve ser inicializada assim que declarada ou em um static initializer.

- Datas:
    - Ao criar uma data, para o mês, pode-se usar o enum Month ou passar o int (começando do 1)
    - Lembrando que LocalDate.minus(...) deve ser assigned, do contrário, perde-se
    - Um LocalTime pode ser criado: passando hora e minuto, hora-min-seg, hora-min-seg-nanoseg
    - Um LocalDateTime pode ser criando combinando os dois objetos: LocalDateTime.of(date1, time1)
    - Lembrando que só é possível criar utilizando os métodos statics of
    - Date e Time são imutáveis, assim como String! 
        - Lembrando que vc pode utilizar o chaining, vai funcionar, mas o resultado final deve ser atribuído à nova data.
    - Existem cinco maneiras de criar um Period: ano, mês, semana, dia e ano-mes-dia
        - Atenção! Chaining não funciona com Period! Apenas o último vale. Isso porque os Period.ofXXX são static

- Lembrar que byte e short podem ser promovidos a int