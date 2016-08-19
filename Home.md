# What is Mockito-Kotlin?

Mockito-Kotlin is a wrapper library around [Mockito](https://github.com/mockito/mockito).  

It provides top-level functions to allow for a more idiomatic approach while using Mockito in Kotlin.
Furthermore, Mockito returns `null` values for calls to method like `any()`, which can cause `NullPointerExceptions` when passing them to non-nullable parameters. This library solves that issue by trying to create actual instances to return.

