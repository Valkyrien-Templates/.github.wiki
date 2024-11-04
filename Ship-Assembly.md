This tutorial page is dedicated to informing developers on how they can create Ships using VS2!

What is needed to create a Ship are three things:
- Center Block Position (`BlockPos`)
- A list of block positions to assemble (`DenseBlockPosSet`)
- The level (`ServerLevel`)

Once you acquire these, you then will want to call `ShipAssembly#createNewShipWithBlocks`.

This method is a bit special as, due to it being a specially declared Kotlin function, the ability to access it will be different depending on language.
### Java
```java
[...]

ShipAssemblyKt.createNewShipWithBlocks(...)
```
### Kotlin
```kotlin
[...]

createNewShipWithBlocks(...)
```

This method creates a new Ship centered at the center position provided, then all the collected blocks are transferred to the new Shipyard claim of that Ship. It will also return the new `ServerShip` to be further manipulated if you wish.

---

If you wish to write your own method for assembly, I'd suggest looking into `ShipAssemblyKt` and see what VS developers did for their assembly method.