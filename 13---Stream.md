# Stream

## Intro

Loop is usually the centre piece of most logic involving processing many of something. And though each requirement is unique, there are many similarities comparing one loop to another. If we break them down, we will realize that we are usually: filtering, mapping or simply iterating through and bubbling the result up. SRP says to not repeat ourselves and Stream is the API that allows adhering to that principle.

## Examples

Assume that all examples will use either of the three Streams

```java
Person timmy = new Person("Timmy", 5); 
Person tom = new Person("Tom", 18);
Person mary = new Person("Mary", 26);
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



###  Grouping

### Partitioning

### Iterating

### Reducing

## Explanations

### Collectors

### Super and Extends

### Functional Interface and Lambda

### Optional

### Fluent API

## References

- Steam Kata - https://www.codingame.com/playgrounds/20782/java-guild-meeting-52018/streams---micro-katas
- Examples - https://github.com/Almantask/Java-Homework/tree/Examples/stream