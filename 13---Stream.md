# Stream

## Intro

Loop is usually the centre piece of most logic involving processing many of something. And though each requirement is unique, there are many similarities comparing one loop to another. If we break them down, we will realize that we are usually: filtering, mapping or simply iterating through and bubbling the result up. SRP says to not repeat ourselves and Stream is the API that allows adhering to that principle.

## Examples

Assume that all examples will use either of the three Streams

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
.map(p -> p.getName())
```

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

This reads: we start from 0, then we take the result (sum in our case) and use `sum` function with every element and result. If we refer to the numbers collection from before, it would go through them like this: `0 + 1`, 1 + 3`, `4 + 2`.

(Returns 6)

## Explanations

### Function as Argument

### Functional Interface and Lambda

### Fluent API

### Super and Extends

### Optional

## References

- Steam Kata - https://www.codingame.com/playgrounds/20782/java-guild-meeting-52018/streams---micro-katas
- Examples - https://github.com/Almantask/Java-Homework/tree/Examples/stream