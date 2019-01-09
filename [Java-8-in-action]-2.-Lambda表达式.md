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
##3. 函数描述符
函数式接口的抽象方法的签名就是Lambda表达式的签名。我们将这种抽象方法的签名叫作函数描述符。
Java设计者只允许需要函数式接口的地方传入Lambda表达式，Lambda表达式是如何做类型检查呢？主要是检查Lambda表达式和函数式接口的抽象方法的方法签名是否一致。
##4. 把Lambda 付诸实践：环绕执行模式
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

