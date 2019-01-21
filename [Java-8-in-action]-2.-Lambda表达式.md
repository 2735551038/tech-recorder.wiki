# Lambda表达式
## 1. Lambda定义
Lambda是函数不像方法那样属于某个特定的类。但和方法一样，Lambda有参数列表、函数主体、返回类型，还可能有可以抛出的异常列表。
```Java
Comparator<Apple> byWeight = (Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight());
```
我们刚刚展示给你的Lambda表达式有三个部分:
*  参数列表——这里它采用了Comparator中compare方法的参数，两个Apple。
*  箭头——箭头->把参数列表与Lambda主体分隔开。
*  Lambda主体——比较两个Apple的重量。表达式就是Lambda的返回值了。
Java语言设计者选择这样的语法，是因为C#和Scala等语言中的类似功能广受欢迎。Lambda的基本语法是
```Java
(parameters) -> expression
```
或（请注意语句的花括号）
```Java
(parameters) -> { statements; }
```
下面列出了是否是合法的Lambda

[✔](1) () -> {}

[✔](2) () -> "Raoul"

[✔](3) () -> {return "Mario";}

[✘](4) (Integer i) -> return "Alan" + i;

[✘](5) (String s) -> {"IronMan";}

## 2. 函数式接口
前面提到的Predicate<T>就是函数式接口，函数式接口是仅仅定义了**一个抽象方法**的接口, 不是接口里只有一个方法，接口里可以有default和static 方法。如果接口继承了其它接口，包括继承来的接口总共只能有一个抽象方法。
```Java
@FunctionalInterface
public interface Predicate<T> {

    boolean test(T t);

    default Predicate<T> and(Predicate<? super T> other) {
        Objects.requireNonNull(other);
        return (t) -> test(t) && other.test(t);
    }

    default Predicate<T> negate() {
        return (t) -> !test(t);
    }

    default Predicate<T> or(Predicate<? super T> other) {
        Objects.requireNonNull(other);
        return (t) -> test(t) || other.test(t);
    }

    static <T> Predicate<T> isEqual(Object targetRef) {
        return (null == targetRef)
                ? Objects::isNull
                : object -> targetRef.equals(object);
    }
}
```
package java.util.function 里面有大量的函数式接口，都有@FunctionalInterface annotation，如果标注了@FunctionalInterface就表示这是个函数式接口，若接口中包含其它方法就会变异错误。
Lambda表达式允许你直接以内联的形式为函数式接口的抽象方法提供实现，并把整个表达式作为函数式接口的实例。也就是说其它函数式接口作为参数，就可以使用Lambda表达式作为该函数式接口的一个实例传入到调用方法中，使用Lambda表达式作为函数式接口抽象方法的函数体调用。另外Lambda表达式可以赋值给变量。
```Java
Runnable r1 = () -> System.out.println("Hello World 1");
```
## 3. 函数描述符
函数式接口的抽象方法的签名就是Lambda表达式的签名。我们将这种抽象方法的签名叫作函数描述符。
Java设计者只允许需要函数式接口的地方传入Lambda表达式，Lambda表达式是如何做类型检查呢？Lambda的类型是从使用Lambda的上下文推断出来的，主要是检查Lambda表达式和函数式接口的抽象方法的方法签名是否一致。
## 4. 把Lambda 付诸实践：环绕执行模式
资源处理（例如处理文件或数据库）时一个常见的模式就是打开一个资源，做一些处理，然后关闭资源。这个设置和清理阶段总是很类似，并且会围绕着执行处理的那些重要代码。这就是所谓的环绕执行（execute around）模式：
```Java
  public static String processFile() throws IOException {
    try (BufferedReader br =
        new BufferedReader(new FileReader("data.txt"))) {
      return br.readLine();
    }
  }
```
如果业务有新需求，你需要改造或者新建一个类似的方法，是否似曾相识，我们可以使用Lambda改造这个方法，使之可以重复使用环绕的代码。
Lambda仅可用于上下文是函数式接口的情况。你需要创建一个能匹配BufferedReader -> String，还可以抛出IOException异常的接口。让我们把这一接口叫作BufferedReaderProcessor吧。
```Java
  @FunctionalInterface
  public interface BufferedReaderProcessor {
    String process(BufferedReader b) throws IOException;
  }
```
现在你就可以把这个接口作为新的processFile方法的参数了：
```Java
  public static String processFile(BufferedReaderProcessor p) throws
      IOException {
    try (BufferedReader br =
        new BufferedReader(new FileReader("data.txt"))) {
      return p.process(br);
    }
  }
```
现在你就可以通过传递不同的Lambda重用processFile方法，并以不同的方式处理文件了。
```Java
String oneLine = processFile((BufferedReader br) -> br.readLine());
String twoLines = processFile((BufferedReader br) -> br.readLine() + br.readLine());
```
所以为了应用不同的Lambda表达式，你需要一套能够描述常见函数描述符的函数式接口。
Java API中已经有了几个函数式接口，比如你在3.2节中见到的Comparable、Runnable和Callable。
Java 8的库设计师帮你在java.util.function包中引入了几个新的函数式接口。我们接下来会介绍Consumer, Supplier和Function, Predicate已经介绍过了。

## 5. Comsumer
java.util.function.Consumer<T>定义了一个名叫accept的抽象方法，它接受泛型T的对象，没有返回（void）。你如果需要访问类型T的对象，并对其执行某些操作，就可以使用这个接口。
```Java
  @FunctionalInterface
  public interface Consumer<T>{
    void accept(T t);
  }
  public static <T> void forEach(List<T> list, Consumer<T> c){
    for(T i: list){
      c.accept(i);
    }
  }
  forEach(Arrays.asList(1,2,3,4,5),(Integer i) -> System.out.println(i));
```
## 6. Function

java.util.function.Function<T, R>接口定义了一个叫作apply的方法，它接受一个泛型T的对象，并返回一个泛型R的对象。如果你需要定义一个Lambda，将输入对象的信息映射到输出，就可以使用这个接口（比如提取苹果的重量，或把字符串映射为它的长度）。
```Java
  @FunctionalInterface
  public interface Function<T, R>{
    R apply(T t);
  }
  public static <T, R> List<R> map(List<T> list,
      Function<T, R> f) {
    List<R> result = new ArrayList<>();
    for(T s: list){
      result.add(f.apply(s));
    }
    return result;
  }
  // [7, 2, 6]
  List<Integer> l = map(
      Arrays.asList("lambdas","in","action"),
      (String s) -> s.length()
  );
```

## 7. 原始类型特化

泛型（比如Consumer<T>中的T）只能绑定到引用类型。这是由泛型内部的实现方式造成的。在处理原始类型时会自动装箱和拆箱，但是会有性能消耗。
Java 8为我们前面所说的函数式接口带来了一个专门的版本，以便在输入和输出都是原始类型时避免自动装箱的操作。比如，在下面的代码中，使用IntPredicate就避免了对值1000进行装箱操作，但要是用Predicate<Integer>就会把参数1000装箱到一个Integer对象中：
```Java
  public interface IntPredicate{
    boolean test(int t);
  }
  //没有装箱
  IntPredicate evenNumbers = (int i) -> i % 2 == 0;
  evenNumbers.test(1000);
  //有装箱和性能损耗
  Predicate<Integer> oddNumbers = (Integer i) -> i % 2 == 1;
  oddNumbers.test(1000);
```
针对专门的输入参数类型的函数式接口的名称都要加上对应的原始类型前缀，比如DoublePredicate、IntConsumer、LongBinaryOperator、IntFunction等。Function接口还有针对输出参数类型的变种：ToIntFunction<T>、IntToDoubleFunction等，针对两个参数的function都有Bi前缀例如：
```Java
@FunctionalInterface
public interface BiFunction<T, U, R> {

    R apply(T t, U u);
    //注意PECS(Producer Extends Consumer Super)规则, super下界符，extends下界符
    default <V> BiFunction<T, U, V> andThen(Function<? super R, ? extends V> after) {
        Objects.requireNonNull(after);
        return (T t, U u) -> after.apply(apply(t, u));
    }
}
```
任何函数式接口都不允许抛出受检异常（checked exception）。如果你需要Lambda表达式来抛出异常，有两种办法：定义一个自己的函数式接口，并声明受检异常，或者把Lambda包在一个try/catch块中。
```Java
  @FunctionalInterface
  public interface BufferedReaderProcessor {
    String process(BufferedReader b) throws IOException;
  }
  BufferedReaderProcessor p = (BufferedReader br) -> br.readLine();

  Function<BufferedReader, String> f = (BufferedReader b) -> {
    try {
      return b.readLine();
    }
    catch(IOException e) {
      throw new RuntimeException(e);
    }
  };

```
## 8. 使用局部变量

Lambda表达式也允许使用自由变量（不是参数，而是在外层作用域中定义的变量），就像匿名类一样。 它们被称作捕获Lambda。
```Java
int portNumber = 1337;
Runnable r = () -> System.out.println(portNumber);
```
Lambda可以没有限制地捕获（也就是在其主体中引用）实例变量和静态变量。但局部变量必须显式声明为final，或事实上是final。否则会无法编译。
实例变量和静态变量分配在堆上，但是局部变量分配在栈上，Lambda可以运行在不同的线程上，栈上的变量不能在多个线程间共享。最好不要在Lambda

## 9. 方法引用

方法引用让你可以重复使用现有的方法定义，并像Lambda一样传递它们。在一些情况下，比起使用Lambda表达式，它们似乎更易读，感觉也更自然。
下面就是我们借助更新的Java 8 API， 用方法引用写的一个排序的例子：
```Java
    inventory.sort((Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight()));
```

```Java
//java.util.Comparator.comparing
    inventory.sort(comparing(Apple::getWeight));
```

```Java
    public static <T, U extends Comparable<? super U>> Comparator<T> comparing(
            Function<? super T, ? extends U> keyExtractor)
    {
        Objects.requireNonNull(keyExtractor);
        return (Comparator<T> & Serializable)
            (c1, c2) -> keyExtractor.apply(c1).compareTo(keyExtractor.apply(c2));
    }
```
此刻你可能有些疑惑，我们接着往下看。
如果一个Lambda代表的只是“直接调用这个方法”，那最好还是用名称来调用它，而不是去描述如何调用它。事实上，方法引用就是让你根据已有的方法实现来创建Lambda表达式。方法引用是Lambda表达式的快捷引用。
方法引用主要有三类：

1. 指向静态方法的方法引用（例如Integer的parseInt方法，写作Integer::parseInt）。
```Java
    Lambda: (args) -> ClassName.staticMethod(args)
    Method Reference: ClassName::staticMethod
    //例如
    (str) -> Integer.parseInt(str) 
    Integer::parseInt
```

2. 指向任意类型实例方法的方法引用（ 例如String 的length 方法， 写作String::length）。
```Java
    Lambda: (arg0, rest) -> arg0.instanceMethod(rest)
    arg0's type is ClassName
    Method Reference: ClassName::instanceMethod
    //例如
    (str, i) -> str.substring(i) 
    String::substring
```
3. 指向现有对象的实例方法的方法引用（假设你有一个局部变量expensiveTransaction用于存放Transaction类型的对象，它支持实例方法getValue，那么你就可以写expensive-Transaction::getValue）。
```Java
    Lambda: (args) -> expr.instanceMethod(args)
    Method Reference: expr::instanceMethod
    //例如
    (String s) -> System.out.println(s) 
    System.out::println
```
## 10. 构造函数引用

对于一个现有构造函数，你可以利用它的名称和关键字new来创建它的一个引用：ClassName::new。
### 9.1 没有参数的构造函数
没有参数的构造函数与Supplier签名一样，没有输入参数，返回对象
```Java
    Supplier<Apple> c1 = Apple::new;
    Apple a1 = c1.get();
    //等价于
    Supplier<Apple> c1 = () => new Apple();
```

## 11. Lambda 和方法引用实战
用不同的排序策略给一个Apple列表排序
inventory.sort(comparing(Apple::getWeight));


