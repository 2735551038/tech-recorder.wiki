# 通过行为参数化传递代码
行为参数化就是可以帮助你处理频繁变更的需求的一种软件开发模式。它意味着拿出一个代码块，把它准备好却不去执行它。这个代码块以后可以被你程序的其他部分调用，这意味着你可以推迟这块代码的执行。
## 1.应对不断变化的需求
就农场库存程序而言，你必须实现一个从列表中筛选绿苹果的功能如下。
```Java
  public static List<Apple> filterApplesByColor(List<Apple> inventory,
      String color) {
    List<Apple> result = new ArrayList<Apple>();
    for (Apple apple: inventory){
      if ( apple.getColor().equals(color) ) {
        result.add(apple);
      }
    }
    return result;
  }
```
只要像下面这样调用方法，就可以满足需求：
```Java
List<Apple> greenApples = filterApplesByColor(inventory, "green");
List<Apple> redApples = filterApplesByColor(inventory, "red");
```
新需求根据重量区分苹果:
```Java
  public static List<Apple> filterApplesByWeight(List<Apple> inventory,
      int weight) {
    List<Apple> result = new ArrayList<Apple>();
    For (Apple apple: inventory){
      if ( apple.getWeight() > weight ){
        result.add(apple);
      }
    }
    return result;
  }
```
但是请注意，你复制了大部分的代码来实现遍历库存，并对每个苹果应用筛选条件。这有点儿令人失望，因为它打破了**DRY（Don’t Repeat Yourself，不要重复自己**）的软件工程原则。如果你想要改变筛选遍历方式来提升性能呢？那就得修改所有方法的实现，而不是只改一个。

有些人可能会想我们可以把颜色和重量都传入进去，我们的很多代码也是这样写的，如果再有其他条件我们修改这个方法，再增加新的参数和逻辑处理。
```Java
  public static List<Apple> filterApples(List<Apple> inventory, String color,
      int weight, boolean flag) {
    List<Apple> result = new ArrayList<Apple>();
    for (Apple apple: inventory){
      if ( (flag && apple.getColor().equals(color)) ||
          (!flag && apple.getWeight() > weight) ){
        result.add(apple);
      }
    }
    return result;
  }
```
你可以像下面这样调用，但是这种方式太笨拙，参数true也不明朗，对需要拓展也不好。
```Java
List<Apple> greenApples = filterApples(inventory, "green", 0, true);
```
## 2.行为参数化来解决
需要一种比添加很多参数更好的方法来应对变化的需求，需要根据Apple的某些属性（比如它是绿色的吗？重量超过150克吗？）来返回一个boolean值。我们把它称为谓词Predicate（即一个返回boolean值的函数）。让我们定义一个接口来对选择标准建模：
```Java
  public interface ApplePredicate{
    boolean test (Apple apple);
  }
```
可以用ApplePredicate的多个实现代表不同的选择标准了，比如：
```Java
  public class AppleHeavyWeightPredicate implements ApplePredicate{
    public boolean test(Apple apple){
      return apple.getWeight() > 150;
    }
  }
  public class AppleGreenColorPredicate implements ApplePredicate{
    public boolean test(Apple apple){
      return "green".equals(apple.getColor());
    }
  }
```
这跟策略设计模式有关，定义好一些策略，在运行时选择一个策略。算法族就是ApplePredicate，不同的策略就是AppleHeavyWeightPredicate和AppleGreenColorPredicate。
filterApples方法需要接受ApplePredicate对象，对Apple做条件测试。这就是行为参数化：让方法接受多种行为（或策略）作为参数，并在内部使用，来完成不同的行为。
```Java
  public static List<Apple> filterApples(List<Apple> inventory,
      ApplePredicate p){
    List<Apple> result = new ArrayList<>();
    for(Apple apple: inventory){
      if(p.test(apple)){
        result.add(apple);
      }
    }
    return result;
  }
```
调用filterApples方法：
```Java
List<Apple> redAndHeavyApples = filterApples(inventory, new AppleHeavyWeightPredicate());
List<Apple> redAndHeavyApples = filterApples(inventory, new AppleGreenColorPredicate());
```
也可以再定义更多的条件实现ApplePredicate接口，传入到filterApples方法。这样filterApples方法的行为参数化了。

**_测验1：编写灵活的prettyPrintApple方法._**