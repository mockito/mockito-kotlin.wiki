# Comparison to MockK

In the Kotlin world the most popular mocking frameworks are [MockK](https://github.com/mockk/mockk) (5.7k stars) and Mockito-Kotlin (3.2k stars).

## Background
MockK was built from the ground-up to be Kotlin first. In contrast, Mockito-Kotlin began as a thin wrapper around Mockito, a Java library. Historically, MockK expressed a more fluent Kotlin API and had better support for Kotlin features like coroutines, objects, and value classes. 

Modern releases of Mockito-Kotlin have refined the API and added missing features. Both frameworks are good choices in Kotlin projects.

## Features

Both Mockito-Kotlin and MockK support the the core features you expect from a mocking framework.

|Feature|Mockito-Kotlin|MockK
|---|---|---
|Mocking|`mock<Foo>()`|`mockk<Foo>()`
|Stubbing|`whenever(mock.foo()).thenReturn(x)`<br>or<br>`mock<Foo> { on { foo() } doReturn x }`|`every { mock.foo() } return x`
|Verification|`verify(mock).foo()`|`verify { mock.foo() }`

Modern Mockito-Kotlin has support for advanced mocking including common Kotlin language types:

|Feature|Mockito-Kotlin|MockK
|---|---|---
|Object/Companion object|`mockObject(MyObject)`|`mockkObject(MyObject)`
|Extension funs|`mockExtensionFun(MyObject::extensionFun)`|`mockkStatic(MyObject::extensionFun)`
|Constructor|`mockConstruction<MyClass>`|`mockkConstructor(MyClass::class)`

## Runtime Performance

> [!NOTE]
> This section is a work-in-progress!

## Android Support

Both MockK and Mockito-Kotlin support Android projects. (See [[Android-Support]]) They use the same [dexmaker](https://github.com/linkedin/dexmaker) agent under the hood to support creating mocks on the Android Runtime (ART).