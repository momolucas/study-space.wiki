## Insights
- The Kotlin compiler is capable of inferring the type of a variable from the context (type inference).

### Enum
- Declare a Enum class with properties:
```kotlin
enum class Color( val r: Int, val g: Int, val b: Int u ) {   //declare constants properties in enum
   RED(255, 0, 0),                                           //specify the values when each constant are created 
   ORANGE(255, 165, 0), 
   YELLOW(255, 255, 0), 
   GREEN(0, 255, 0), 
   BLUE(0, 0, 255), 
   INDIGO(75, 0, 130), 
   VIOLET(238, 130, 238);                                    //It is necessary use ";" when finish

   fun rgb() = (r * 256 + g) * 256 + b                       //Define a method in enum class
}
```
<sub><i>
Jemerov, Dmitry; Isakova, Svetlana. Kotlin em ação (Portuguese Edition) (p. 71). Novatec Editora. Edição do Kindle.
</sub></i><br><br>

- Using enums in a when statement makes the use of 'else' unnecessary. 
```kotlin
fun getMnemonic(color: Color) {
   when (color) { 
      Color.RED -> "Richard" 
      Color.ORANGE -> "Of" 
      Color.YELLOW -> "York" 
      Color.GREEN -> "Gave" 
      Color.BLUE -> "Battle" 
      Color.INDIGO -> "In" 
      Color.VIOLET -> "Vain" 
   }
}
```
And we can simplify constants with the same expected valeu using comma. The ',' in this case means 'or operation':
```kotlin
fun getWarmth(color: Color) {
   when(color) { 
      Color.RED, Color.ORANGE, Color.YELLOW -> "warm" 
      Color.GREEN -> "neutral" 
      Color.BLUE, Color.INDIGO, Color.VIOLET -> "cold" 
   }
}
```
<sub><i>
Jemerov, Dmitry; Isakova, Svetlana. Kotlin em ação (Portuguese Edition) (pp. 72-73). Novatec Editora. Edição do Kindle. 
</sub></i><br><br>

- 'When' statements in Kotlin allow the use of any object to compare with the branch values - see about [`setOf()`](#setof).
```kotlin
fun mix(c1: Color, c2: Color) {
   when (setOf(c1, c2)) {
      setOf(RED, YELLOW) -> ORANGE 
      setOf(YELLOW, BLUE) -> GREEN 
      setOf(BLUE, VIOLET) -> INDIGO
      else -> throw Exception("Dirty color")
   }
}
```
<sub><i>
Jemerov, Dmitry; Isakova, Svetlana. Kotlin em ação (Portuguese Edition) (p. 75). Novatec Editora. Edição do Kindle. 
</sub></i><br><br>

### Kotlin standard library
#### `setOf()`
It is a function that creates a collection of elements which doesn't allow duplicates and doesn't maintain a specific order of elements. It can be used to create a collection of read-only objects.
```kotlin
val emptySet = setOf<Int>()
println(emptySet)                                   // Output: []

val numberSet = setOf(1, 2, 3, 4, 5)
println(numberSet)                                  // Output: [1, 2, 3, 4, 5]

val mixedSet = setOf(1, 2, 2, 3, 4, 5, 5)           // Duplicate elements are ignored 
println(mixedSet)                                   // Output: [1, 2, 3, 4, 5]

val mixedTypeSet = setOf(1, "Kotlin", 3.14, true)
println(mixedTypeSet)                               // Output: [1, Kotlin, 3.14, true]

```

## References 
- [Kotlin org](https://kotlinlang.org/)
- [Samples Kotlin in action book](https://www.manning.com/books/kotlin-in-action)