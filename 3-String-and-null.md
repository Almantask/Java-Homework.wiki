# String

## What is a string?

String is a type used for storing text. For example `String name = "Kaisinel";`. `name` is a variable which stores a value `Kaisinel`. Always, whatever a string stores must be in double quotes (`""`). 

Why do we need double quotes? Imagine if you have a variable called `Kaisinel`. And now you want to set a name to `Kaisinel`. How would the program know if it's the value Kaisinel or the variable kaisinel that you want? That's why we add double quotes- to indicate that we will use a **text value** instead of a variable or any other piece of code.

## Null

We already know that every variable within a class scope has a default value. String is no exception- its default value is null. **Null** means that the **value is unknown**. The problem with null is that we cannot interact with them. For example, checking the length of a string is done using `length()` function:

```java
String text = null;
text.length();
```

The code above will throw an error- `NullPointerException`. The compiler cannot see how you will use the value, it cannot expect it to be set to null at some point, therefore it will compile just fine, but running such a code will fail. Avoid leaving null values.

## Escaping text and special characters

What if you wanted to store double quotes within a variable? `String text = """"` doesn't work, because a string expects only two quotes. What you need to work around this issue is an escaping character- `\`. Writing `String text = "\"\""` works.

Using the escaping character, you can create some other special characters:
- `\n` - end of line,
- `\t` - tab,
- `\"`- quotation mark.

## String equality

String is a special type, because it can have an unknown value. In fact, two strings with the same value might not be equal. To avoid that, compare Strings using `oneString.equals(otherString)` method. For example, if user inputs "a" into the console

```java
Scanner in = new Scanner(System.in); 
String a1 = in.nextLine(); 
```

and we declare a variable `string a2 = "a";`. Doing this `a1 == a2` will return `false`, regardless of both values being "a". Where a string comes from (if it was hard coded or read from a console) matters. To ignore this, we should use the equals method- `a1.equals(a2)`. This returns `true`.

## Useful string methods

A type String is not only useful because it can store text, but it provides a whole bunch of methods to help us work with text.

## Concatenating strings

If you want to stitch two pieces of text together, you can do it using a plus sign (+). `"A" + `"K"` will result in "AK". The only caveat- when you need to concatenate multiple strings. In that case- use `StringBuilder`. Imagine you had 100 `words`. You could:

```java
String words[] = {...};
StringBuilder sb = new StringBuilder();
for(String word in words){
  sb.append(word);
}
```

The above appends all words into one big string and it's fast.

### Cutting

Sometimes, we might want to ignore a part of a string and cut it. This is done using a `substring(start, end)` method, which takes two parameters: start index and end index. A good use case for this could be getting initials of a person:

```java
String name = "Almantas";
String surname = "Karpavičius";
String initials = name.substring(0,1) + surname.substring(0,1);
```

### Splitting

If a string is separated with some delimiter (any string), then we can split it. It's done using the `split("regex")` function. This is especially convenient for getting comma-separated values. For example:

```
String text = "kai,ko,ki";
String[] words = text.split(",");
```

This results in words: `kai`, `ko` and `ki`.

### Joining

If we have many words, we can glue them together using some (or none) delimiter. This is done using a `String.join(delimeter, words)` method. For example, if we have words `String[] words = {"a", "ba", "c"};` and we wanted them all to be concatenated in one string, we could do `String.join("", words);`

### Replacing

Sometimes, we might need to swap one character of a string (or a block of text) with another. This is done using the `replace(oldText, newText)` method. A good use case example could be a poor man's translation. Let's say we want to translate a text, converting all `Labas` to `Helo`. For example:

```java
String greetingsLt = "Labas, Giunter. Labas, Paul.";
String greetingsEn = greetingsLt.replace("Labas", "Hello");
``` 

This results in `greetingsEn` to be equal to `Hello, Giunter. Hello, Paul.`.

### Searching

Searching for a word within a string is a common scenario. It's done using the `indexOf(searchableString)` method. For example, if you wanted to find word "happy" within a `String text = "what a happy happy day"` you could `text.indexOf("happy")`, which returns `7`- the first appearance of the word "happy". 

### Remove white spaces

Often, we might want to have a clean string with just the text, without any whitespaces. We can achieve this using `trim()` method. For example:
```
String text = "   a ";
String trimmed = text.trim();
``` 

This results in `trimmed` to be equal to `a`.

### Is string empty

Lastly, when we are trying to check if a string is empty, we should not `text == ""`. This makes code not so readable. Instead, we should use what string has out of the box- `text.isEmpty()`.

## Key points

- String is for text
- String cannot be modified
- All string methods which modify a string, actually return a modified company
- When working with many strings- use `StringBuilder`

## Do you understand the topic?

- What is the default value of a string?
- How to get the length of a string?
- How to store your name?
- How to check if strings are equal?
- What should you do if you had to make a new string from 1000 words?

- Write a function which reads your name and surname and returns them
- Write a function which makes your initials for name and surname separated with space (" ")
- Write a function which checks if name and surname (as one string) matches yours
- Combine it all other functions: read your full name, verify it's you and if it is you, print "Hello" + your initials.