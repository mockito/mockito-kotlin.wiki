# What is Mockito-Kotlin?

Mockito-Kotlin is a wrapper library around [Mockito](https://github.com/mockito/mockito).  
  
It provides top-level functions to allow for a more idiomatic approach while using Mockito in Kotlin.

Furthermore, Mockito returns `null` values for calls to matchers like `any()`, which leads to `NullPointerException` when passing them to non-nullable parameters. Mockito-Kotlin solves that issue.

Mockito-Kotlin does not intend to _alter_ any of the functionality that Mockito provides, except in places where crucial for working with Kotlin.

# Getting Started

For Android see: [[Android Support]]

Otherwise:
```kotlin
dependencies {
    testImplementation("org.mockito.kotlin:mockito-kotlin:6.3.0")
}
```


