All of  the following assertions can be imported via
```java
import static me.sparky983.spark.Assertion.*;
```

# General Assertions

## Not

Inverts another assertion, succeeding if it fails, otherwise failing.

```java
// succeeding
given("string")
        .when(String::length)
        .then(not(isEqualTo(3)));

// failling
given(5)
        .when((n) -> n + 1)
        .then(not(isEqualTo(6)));
```

## IsInstanceOf

Asserts that the result is an instance of a type.

```java
// succeeding
given("a string")
        .noop()
        .then(isInstanceOf(String.class));

// failing
given("a string")
        .noop()
        .then(isInstanceOf(LinkedList.class));
```

## IsEqualTo

Asserts that the result is equal to another object.

There exists two variants, `isEqualTo(Object)` and `Function<T, ?>, Object`. The first one is self-explanatory and the second performs the assertion on the result of `Function<T, ?>`, where the argument is the normal result.

```java
// succeeding
given("example string")
        .when((str) -> str.substring(0, 7))
        .then(isEqualTo("example"))
        .and(isEqualto(String::length, 7));

given("example string")
        .noop()
        .then(isNotEqualTo("example"));

// failing
given("example string")
        .when((str) -> str.substring(0, 7))
        .then(isEqualTo("example string"));

given("example string")
        .when((str) -> str.substring(0, 7))
        .then(isEqualTo(String::length, 14));

given("example string")
        .noop()
        .then(isNotEqualTo("example string"));
```

## Throws Exception

Asserts that an exception was thrown during the `when` stage.

```java
// succeeding
givenNull()
        .when(Objects::requireNonNull)
        .then(throwsException(NullPointerException.class));

givenNull()
        .noop()
        .then(doesNotThrow());


// failing
givenNull()
        .noop()
        .then(throwsException(NullPointerException.class));

givenNull()
        .when(Objects::requireNonNull)
        .then(doesNotThrow());
```

# String Assertions

## Starts With

Asserts that a string starts with the specified prefix.

```java
// succeeding
given("hello, world");
        .noop()
        .then(startsWith("hello");

// failing
given("hello, world");
        .noop()
        .then(startsWith("world");
```

## Ends With

Asserts that a string ends with the specified suffix.

```java
// succeeding
given("hello, world");
        .noop()
        .then(endsWith("world");

// failing
given("hello, world");
        .noop()
        .then(endsWith("hello");
```

## Contains

Asserts that a string contains the specified substring.

```java
// succeeding
given("hello, world")
        .noop()
        .then(contains("llo, wo"));

// failing
given("hello, world")
        .noop()
        .then(contains("some other string"));
```

## Matches

Asserts that a string matches the specified regex pattern.

```java
// succeeding
given("HELLO_WORLD")
        .noop()
        .then(matches("[A-Z_]+"));

given("HELLO_WORLD")
        .noop()
        .then(matches(Pattern.compile("[A-Z_]+")));

// failing
given("This doesn't match")
        .noop()
        .then(matches("[A-Z_]+"));

given("This doesn't match")
        .noop()
        .then(matches(Pattern.compile("[A-Z_]+")));
```

# Collection Assertions

## isIn

Asserts that the result is in the specified collection.

```java
// succeeding
given(1)
        .noop()
        .then(isIn(Arrays.asList(0, 1, 2, 3)));

given(1)
        .noop()
        .then(isNotIn(Arrays.asList(0, 2, 3)));

// failing
given(1)
        .noop()
        .then(isIn(Arrays.asList(0, 2, 3)));

given(1)
        .noop()
        .then(isNotIn(Arrays.asList(0, 1, 2, 3)));
```

## Matches

Asserts that all, any or no elements in a collection match the given predicate.

```java
// succeeding
given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(allMatch((n) -> n > 0)));

given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(anyMatch((n) -> n == 4)));

given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(noneMatch((n) -> n < 0)));

// failing
given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(allMatch((n) -> n < 0)));

given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(anyMatch((n) -> n == 0)));

given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(noneMatch((n) -> n == 1)));
```

## Contains

Asserts that the resulting collection contains all the given objects.

```java
// succeeding
given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(contains(2, 4, 5));

// failing
given(Arrays.asList(1, 2, 3, 4, 5))
        .noop()
        .then(contains(0, 1, 2, 3, 4, 5));
```

## Index Equals

Asserts that the specified index of the resulting list equals the given object.

```java
// succeeding
given(Arrays.asList(1, 5))
        .noop()
        .then(indexEquals(1, 5))
        .and(indexEquals(0, 1));

// failing
given(Arrays.asList(1, 5))
        .noop()
        .then(indexEquals(0, 5));
```

## Is Modifiable

Asserts that the resulting collection is modifiable.

```java
// succeeding
given(new ArrayList<>())
        .noop()
        .then(isModifiable());

given(Collections.emptyList())
        .noop()
        .then(isUnmodifiable());

// failing
given(Collections.emptyList())
        .noop()
        .then(isModifiable());

given(new ArrayList<>())
        .noop()
        .then(isUnmodifiable());
```

# Range Assertions

## Is In Range

Asserts that the resulting number is in the specified range (inclusive of min and max).

```java
// succeeding
given(5)
       .noop()
       .then(isInRange(0, 10))
       .and(isInRange(5, 5));

// failing
given(-1)
       .noop()
       .then(isInRange(0, Integer.MAX_VALUE));
```

## Is Greater/Less Than

Asserts that the resulting number is greater or less than the given number.

```java
// succeeding
given(10)
        .noop()
        .then(isGreaterThan(5));

given(10)
        .noop()
        .then(isLessThan(15));

// failing
given(5)
        .noop()
        .then(isGreaterThan(20));

given(5)
        .noop()
        .then(isLessThan(0));
```

## Is (Not) Positive/Negative

Asserts that the resulting number is positive or negative.

```java
// succeeding
given(5)
        .noop()
        .then(isPositive())
        .and(isNotNegative());

given(-5)
        .noop()
        .then(isNegative())
        .and(isNotPositive());

given(0)
        .noop()
        .then(isNotPositive())
        .and(isNotNegative());

// failing
given(-5)
        .noop()
        .then(isPositive())
        .and(isNotNegative());

given(5)
        .noop()
        .then(isNegative())
        .and(isNotPositive());

given(1)
        .noop()
        .then(isNotPositive());

given(-1)
        .noop()
        .then(isNotNegative());
```

# Custom Assertions

You don't have to use predefined assertions. You may implement your own assertion, usually through lambdas. 

```java
given("a string")
        .when((str) -> {
            throw new IllegalStateException();
        })
        .then((when) -> {
            // when is a supplier that supplies the result of when

            // A Junit assertion            
            assertThrows(IllegalStateException.class, when::get);
        });
```