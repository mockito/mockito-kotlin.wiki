Mockito often returns `null` when calling methods like `any()`, `eq()` etcetera. Due to Kotlin's null safety, a `NullPointerException` is thrown when it is passed to a non-nullable parameter.

To solve this, Mockito-Kotlin tries to create a non-null instance of the resulting type.
Whenever you call `any()`, `Mockito.any()` is called to update Mockito's verification state, and a non-null instance is created.
If the return type is 'easy', e.g. it can be mocked, is primitive etc, a mock or default value is returned.
If the return type is not that easy, for example when it is a closed class, Mockito-Kotlin tries to use reflection to create a new instance of that type using one of the available constructors. If the constructor has parameters, a matching instance is created for those as well.

For example, consider the following setup:

```kotlin
interface MyClass {
    fun doSomething(value: String)
}
```

If you now try to call `verify(myClassMock).doSomething(any())`, `any()` will return `""` to be passed into `doSomething()`.

### Consequences
Unfortunately there are cases where this fails, for example when a constructor enforces some preconditions on its parameters:

```kotlin
/**
 * @param value must be greater than 1.
 */
class MyClass(val number: Int) {

    init {
        if(number <= 1) error("$number should be greater than 1")
    }
}
```

The default value for `Int` is `0`, and thus the following test will crash:

```kotlin
interface MyInterface {
    fun doSomething(myClass: MyClass)
}

@Test
fun test() {
   val mock = mock<MyInterface>()
   verify(mock).doSomething(any()) 
}
```

The following error is thrown:

```
com.nhaarman.mockito_kotlin.MockitoKotlinException: 

  Could not create an instance of class MyClass, because of an error with the following message:

    "0 should be greater than 1"

  Try registering an instance creator yourself, using MockitoKotlin.registerInstanceCreator<MyClass> {...}.
```

To solve this, use `MockitoKotlin.registerInstanceCreator`. Instead of trying to use reflection to create a new instance, the given creator will be called:

```
MockitoKotlin.registerInstanceCreator { MyClass(2) }
```

Instance creators only work for usages in the **same file**. This is to avoid global state and arbitrary test order from messing up your tests.