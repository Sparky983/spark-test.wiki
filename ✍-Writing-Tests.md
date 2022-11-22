Spark Tests defines 4 main stages: 
- The **given** is where you define the state of your program before it is tested.
- **When** is where you perform an action upon the given object.
- You make assertions about the result of the test in the **when**  stage.
- And finally, the **and** stage where you perform additional assertions (optional).

Here is an example using all 4 stages:
```java
import static me.sparky983.spark.Given.given;
import static me.sparky983.spark.Assertion.*;

given("a string")
        .when((str) -> str.substring(2))
        .then(isEqualTo("string")
        .and(isEqualTo(String::length, 6));
```

Sometimes no set-up logic is required, so we can skip the given stage entirely:
```java
when(() -> Objects.requireNonNull(null))
        .then(throwsException(NullPointerException.class));
```
## When-Do

The `Given.whenDo` method is an alternative to `Given.when` that can be used when the action returns void.

```java
given(new Car())
        .whenDo((car) -> car.drive(/*road:*/ null))
        .then(throwsException(NullPointerException.class));
```

Usually, void methods change the state of something so `Given.whenDo` conveniently returns the given object. This means we can make assertions on the given object.

```java
given(new Car())
        .whenDo((car) -> car.drive(new Road("Spark St")))
        .then(isEqualTo(Car::getRoad, new Road("Spark St")));
