# Arithmetics and Casting

Performing arithmetic operations with numbers is pretty much the same as doing it manually, on paper. The only key consideration is how the results are stored.

## Numbers with a fraction

**Applies to**: float, double.

### Points of interest

Comparing a number to be exactly equal to another number will not work. Double and float have a "floating point", which means that the value might slightly change and is never exact. When checking equality, we should use some tolerance constant for supporting a rounding error. For example:

```java
double a = 1;
double b = 1;
double tolerance = 0.001;
boolean isAEqualB = Math.abs(a - b) < tolerance;
```

When doing a bit more complex arithmetics with numbers, you will need to use the Math lib. Here we used `Math.abs` which returns a positive number (removes minus if any). In our case `1-1` might result in `-0.00000000000001` which will be `< 0.001`. 

## Whole numbers

**Applies to**: byte, short, int, long.

### Points of interest

Dividing one number from another will remove a fraction. For example:
`1/2` is equal to `0` because the fraction will be ignored. `1/2.0` is equal to `0.5` because the second number is a number with a fraction, therefore the result will have a fraction part as well.
Don't get confused with `float a = 1 / 2`. This results in `0` as well because we store to a float only AFTER we have performed the division.

## Division from 0

Division from 0 will result in an error. Validate against that.

## Casting

Casting is a process of converting one value to another when a conversion is supported.

### Explicit casting

Is done using `(type)`. For example:

```java
int a = 1;
short b = (short)a;
```
a was converted from int to short.

### Implicit casting

Is automatic. For example:

```java
short b = 1;
int a = b;
```

The automatic conversion is supported because there is no risk of losing data. In the scenario we had before, we had to do explicit cast because converting from int (4 bytes) to a short (2 bytes) might drop 2 bytes. In our case it didn't matter, but in many cases it might, therefore, just to be safe, we need to do it explicitly (manually).

## Do you understand the topic?

- What arithmetic operations can be performed with number types?
- What happens when you divide smaller integer from a bigger integer?
- What happens when you divide from zero?
- When do you need to cast explicitly?
- Do you need to cast implicitly?