# Stream

## Intro

Loop is usually the centrepiece of most logic involving processing many of something. And though each requirement is unique, there are many similarities comparing one loop to another. If we break them down, we will realize that we are usually: filtering, mapping or simply iterating through and bubbling the result up. SRP says to not repeat ourselves and Stream is the API that allows adhering to that principle.

## Examples

Assume that all examples will use either of the three Streams:

```java
Person timmy = new Person("Timmy", 5, "European"); 
Person tom = new Person("Tom", 17, "European");
Person mary = new Person("Mary", 26, "Asian");
Stream<Person> people = Stream.of(timmy , tom, mary);                          
```

```java
Stream<String> names = Stream.of("Tom", "Timmy", "Mary");
```

```java
Stream<Integer> numbers = Stream.of(1, 3, 2);
```

### Filtering

Get underaged people:

```java
people.filter(p -> p.getAge() < 18)
```

(Stream with Timmy)

### Mapping

Mapping is an act of making a new value out of each element in a collection.

Get people names:

```java
people.map(Person::getName)
```

In case you are confused about the syntax, refer to [Lambda](#lambda) section.

(Stream with "Timmy", "Tom", "Mary")

### From Stream to Other Collection

Often, we would like to continue working with the collection through more than just a loop (for example we would like to get a specific element through an index). In cases like this- we need to apply a `collect` function and pass the collector we want basing on the collection we need.

```java
people.collect(Collectors.toSet());
```

(Converts Stream to Set (set is similar to a set in math, where it holds only unique elements))

### Flattening

Flattening is the act of taking a collection of collections and making a single collection out of that.

If we have 2 lists of names:

```
List<List<String>> listOfListOfNames = new List();
listOfListOfNames.Add(names);
listOfListOfNames.Add(names);
```

To join all names under one list can be done:

```java
listOfListOfNames.flatMap(List::stream);
```

(Stream with "Timmy", "Tommy", "Mary", "Timmy", "Tommy", "Mary"- two lists with the same names)

### Min/Max

Finding the min/max involves comparing the result to every element of a collection and taking the bigger/smaller one. Therefore, we will need to pass a lambda with two arguments: the bubbling value and the next element.

Get the oldest person:

```java
people
      .reduce((p1, p2) -> p1.getAge() > p2.getAge() ? p1 : p2)
      .orElse(new Person("", 0));
```

Please note that in the end we call `orElse`, which either returns the oldest person or if the collection was empty- the default person.
If you would like to understand the magic behind this, please refer to [Optional](#Optional) section.

(Returns Mary)

### Grouping

Grouping is the act of taking a collection and splitting it into groups by some field. It's no different than converting a stream to some collection (after all, Map is a collection).

To group people by their nationality:

```java
people.collect(Collectors.groupingBy(p -> p.getNationality()));
```

(Map with two groups: European -> Timmy, Tom; Asian -> Marry)

### Partitioning

Partitioning is grouping a collection into two parts.

Get groups of underaged and adult people:

```java
people.collect(Collectors.partitioningBy(p -> p.getAge() > 18))
```

(Map with two groups: True -> Mary, False -> Tom, Timmy)

### Iterating

If we want to do something with every element of a collection without changing them, we would put them in a for-each loop. Stream has one too.

Print every person of a collection:

```java
people.forEach(System.out::println);
```

(Prints every person to console)

### Reducing

For summing or averaging or doing a similar operation- we accumulate the results. We start with an initial value and every element does something with that value. In a Stream, this is called reducing.

Sums of all numbers:

```java
numbers.reduce(0, Integer::sum)
```

This reads: we start from 0, then we take the result (sum in our case) and use `sum` function with every element and result. If we refer to the numbers collection from before, it would go through them like this: `0 + 1`, `1 + 3`, `4 + 2`.

(Returns 6)

## Explanations

### Lambda

Lambda is a function as an argument. It can also mean that there is no function and we're making one on the fly.

You might have noticed the weird `::` symbols. It simply means that we're passing an existing function as an argument. On the left side- we will have a class, on the right side- we will have a function. As long as the function input and output matches, we can use it instead of a lambda.

Lambda, on the other hand, can be made either by providing an argument on the left side of an arrow `->` and what we do to the right side of an arrow. Try to limit your lambdas with a single line of code, but if you wanted, you can make them multi-statement, wrapping them between `{}`.

For example:

```java
p -> System.out.println(p)
```

is the same as:

```java
System.out::println
```

The difference is that in the first case we made a function (lambda) ourselves and in the second case we simply passed an existing function.

### Functional Interface and Lambda

Some interfaces are dead simple- with a single method. Implementation for such interfaces is also usually just that one method. Therefore, we don't always have to implement an interface as such- we can pass a lambda. But only if that interface is decorated with a `FunctionalInterface` annotation.

Why can we pass a lambda to a `filter` method on `Stream`? Because it takes a functional interface. Here is how it looks like under the sheets:

```java
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
```

This interface serves one purpose- returns true if the passed any object satisfies the conditions. Else return false. What conditions? It can be anything, really, for example, `t -> true` would mean that it is always valid.

(For simplicity sake, other methods in this interface have been excluded. But it doesn't change the point- those methods are static and does not affect the abstraction)

### Fluent API

What makes a Stream chainable? It's the fact that every method inside a Stream API returns itself. Consider this example:

```java
public class Builder
{
  public Builder addPart(){
    // add part to item. Item object doesn't matter.
    return this;
  }

  // ends the chain.
  public Item build(){
    return item;
  }
}
```

So we could use the builder class like this:

```java
Item item = new Builder()
                         .addPart()
                         .addPart()
                         .build();
```

This is a so-called **Fluent API** which essentially is method-chaining when a method returns the object that contains it.

### Super and Extends

This is a pretty complex topic, don't be too afraid not to understand it now, but please do come back to it after you have familiarized yourself more with Stream and generics.

If you inspect how generic Stream methods look like, you might notice that most methods are written as follows:

```java
DoubleStream mapToDouble(ToDoubleFunction<? super T> mapper)
```

or 

```java
IntStream flatMapToInt(Function<? super T,? extends IntStream> mapper)
```

or 

```java
void forEachOrdered(Consumer<? super T> action)
```

The key commonalities here are the three new symbols:  
`?` - something  
`super` - contravariance- in- input- input can be- but not output.  
`extends` - covariance- out- output- output can be generalized- but not input.  

To easier memorize this- there is a keyword PECS: Producer- Extends, Consumer- Super.

If you would like to learn more about it, please refer to this [stack overflow post](https://stackoverflow.com/questions/2723397/what-is-pecs-producer-extends-consumer-super).

### Optional

Sometimes, we want to return the result but don't really know how to handle the scenario when there isn't any result. Sometimes, there is either some value or no value. In functional programming, it's called a `Maybe` data structure.

With Stream API we have already experienced it. That's exactly what happens when you call

```java
orElse(lambda)
```

Which either returns the value found or a default one, if there isn't any value found.

## References

- Steam Kata - https://www.codingame.com/playgrounds/20782/java-guild-meeting-52018/streams---micro-katas
- Examples - https://github.com/Almantask/Java-Homework/tree/Examples/stream