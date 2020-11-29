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

## Do you understand the topic?

- Which data type would you use for storing:
  - age? 
  - count of people? 
  - weight and height?
  - first letter of your name?
  - the answer to the question: "Did you understand primitive types?"
- What is a variable?
- Every variable has what 3 parts?