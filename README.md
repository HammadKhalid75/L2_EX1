# Kotlin: filter, map, reduce 

A simple Kotlin program that demonstrates **functional programming** using:

- `filter` → Get **even numbers**
- `map` → Compute **squares**
- `reduce` → Calculate **sum**

From a list of integers `1..100`.

---

## Code

```kotlin
val numbers = (1..100).toList()

val evens   = numbers.filter { it % 2 == 0 }
val squares = numbers.map { it * it }
val sum     = numbers.reduce { acc, n -> acc + n }
