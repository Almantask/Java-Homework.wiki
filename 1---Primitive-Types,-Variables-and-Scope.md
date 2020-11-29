# Primitive Types

Primitive types are usually the same across most programming languages.

## Type chart

| Type   | Size in bytes (x8 bits) | Purpose                                                   | Default value    |
|--------|-------------------------|-----------------------------------------------------------|------------------|
| byte   | 1                       | raw data                                                  | 0                |
| short* | 2                       | niche, when memory matters but even then it's no big deal | 0                |
| int    | 4                       | any whole number                                          | 0                |
| long   | 8                       | when int is not enough (id for example)                   | 0                |
| float  | 4                       | numbers with fraction- default choice                     | 0                |
| double | 8                       | numbers with fraction, intended to involve math           | 0                |
| char   | 2                       | text character                                            | \u0000(null char)|
| boolean| 1 bit                   | true or false                                             | false            |

*short- can be really ignored as practically even if it does save some memory, it's usually an implementation detail and is not reliable enough. Practically almost never used.

## Variables

A variable is like a bucket for a value- we store a value in it. A variable, just like a bucket, can be moved around. Every variable has 3 parts: type, name and a value. For example:

```
int a = 1;
```

is a variable a, which is an integer and has a value of 1.

## Scope

When you create a console application, it starts with a class and a main method. Note that both a class and a main method start with `{` and end with `}`. This is called a scope or body of a class/function. Outer-most scope can access the least. For example:

```java
class Program{
    private static int a;
    public static void main(String[] args){
      private static int b;
      {
        int c = 0;
      }
      int d = c;
      {
        int e = c;
      }
    }
}
```

In the example above, we have 3 scopes: `Program` class scope, function `main` scope and inner scope inside the `main` function. Variable `a` is visible everywhere, however variable `b` is visible only within the `main` function- but not in the whole `Program` class. The lines `int d = c;` and `int e = c;` will not even work, because `c` is deeper than `d` and `e` is in a different scoped (of the same level) compared to `c`.

### Variables within a class scope

In the example above, int b will have a default value of 0. It will have such a value because variables within a class scope will always have a default value until they get a different value assigned (default values can be seen in the table above). This is not the case for function variables.

### Variables within a function scope

A variable within a function scope will have no value (not even a default value). This means that the code will not even compile, if there is a risk of using a variable without any value.

## Do you understand the topic?

- Which data type would you use for storing:
  - age? 
  - count of people? 
  - weight and height?
  - first letter of your name?
  - the answer to the question: "Did you understand primitive types?"
- What is a variable?
- Every variable has what 3 parts?
- A variable `a` is defined in a class scope and variable `b` is defined in a function scope. Both variables will have no value. Which variable must have a value assigned explicitly before using it?
- What is a scope?
