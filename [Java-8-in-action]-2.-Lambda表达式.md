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
package java.util.function 里面有大量的函数式接口，都有@FunctionalInterface annotation。

