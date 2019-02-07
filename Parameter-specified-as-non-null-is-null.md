Mockito often returns `null` when calling methods like `any()`, `eq()` etcetera. Passing these instances to methods that are not properly mocked, can cause `NullPointerExceptions`:

```kotlin
open class Foo {
  fun bar(s: String) { }
}

@Test
fun someTest() {
  whenever(foo.bar(any())) // This fails, since null is passed to bar.
}
```

Since the `bar` method is not marked `open`, it is final and Mockito cannot mock it. As a consequence, the method is executed when calling `bar(any())`. Since Kotlin inserts null-checks, an NPE is thrown.

To solve this, mark `bar` as `open` or use [`mock-maker-inline`](https://github.com/mockito/mockito/wiki/What%27s-new-in-Mockito-2#mock-the-unmockable-opt-in-mocking-of-final-classesmethods).  
*(warning: inline mocking has a [~3x performance penalty](https://engineering.21buttons.com/mocking-kotlin-classes-with-mockito-the-fast-way-631824edd5ba))*