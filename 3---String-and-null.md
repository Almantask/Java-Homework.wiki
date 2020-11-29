# String

## What is a string?

String is a type used for storing text. For example `String name = "Kaisinel";`. `name` is a variable which stores a value `Kaisinel`. Always, whatever a string stores must be in double quotes (`""`). 

Why do we need double quotes? Imagine if you have a variable called `Kaisinel`. And now you want to set a name to `Kaisinel`. How would the program know if it's the value Kaisinel or the variable kaisinel that you want? That's why we add double quotes- to indicate that we will use a value instead of a variable or any other piece of code.

## Null

We already know that every variable within a class scope has a default value. String is no exception- its default value is null. **Null** means that the **value is unknown**. The problem with null is that we cannot interact with them. For example, checking the length of a string is done using `length()` function:

```java
String text = null;
text.length();
```

The code above will throw an error- `NullPointerException`. The compiler cannot see how you will use the value, it cannot expect it to be set to null at some point, therefore it will compile just fine, but running such a code will fail. Avoid leaving null values.

## Escaping text and special characters

## String equality

## Useful string methods

### Cutting

### Splitting

### Joining

### Replacing

### Searching

### Remove white spaces