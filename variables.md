# Values, Types, and Methods

## Notes

### Variables

In Java, variables allow us to store the values that we want to use. Think of it as data that has a name attached to it.

Variable = Value

### Types

Types are sort of like the category of a variable. If we want to store numbers, we should use a different data type than what we would use to store words. In Java, types specify the amount of memory that is allocated. There are also two different types, primitive and reference (non-primitive). Primitive data types store the basic data types that are provided by Java's base library.

| Type        | Description       | Size        |
| ----------- | ----------------- | ----------- |
| **boolean** | **True/False**    | **1 bit**   |
| byte        | Integer           | 8 bits      |
| **char**    | **'A', 'B', ...** | **16 bits** |
| short       | Integer           | 16 bits     |
| **int**     | **Integer**       | **32 bits** |
| long        | Integer           | 64 bits     |
| float       | Decimal           | 32 bits     |
| **double**  | **Decimal**       | **64 bits** |

### Declaring Variables

Variable names (identifiers) should be descriptive, use camel-casing, and follow Java's rules (start with a letter, only use numbers, letters, and _).

```java
int amountPerBatch = 100;
double percentComplete = 0.2;
String firstName = "Bob";
```

### Methods

Methods are similar to functions in math. They should include some type of repeatable functionality inside and have inputs and/or outputs. 

Think about a mathematical function such as 
$$
f(x) = 2x^2 + 8x + 7
$$
As a method this would be

```java
public static int eq1(int x)
{
	return 2 * (x * x) + 8 * x + 7;
}
```

In order to call this method, we can use main as follows

```java
public static void main(String[] args)
{
	// Declares an integer and store the value of the resulting equation given an input of 100
	int result = eq1(100);
	// Print the result
	System.out.println(result);
}
```

