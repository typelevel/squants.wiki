WIP - This page will describe the various ways to declare, initialize and create Quantity values.

Creating quantity values with Numeric values is as easy as using the `UnitOfMeasure` factory that the value represents.  For example, when creating values of type `Length`, use the unit that is appropriate for the input value:

```scala
val m: Length = Meters(10.22)
val km: Length = Kilometers(10.22)
val ft: Length = Feet(10.22)
val mi: Length = UsMiles(10.22)
```

Quantities can also be created from appropriately formatted strings using the type factory:

```scala
Length("10.22 km")
```

These calls return a Try that contains the Quantity value on a successful parse.  Otherwise it will fail with a QuantityStringParseException.

```scala
val s = Input(...)
val length: Length = Length(s) match {
  case Success(l) => l
  case Failure(e) => // react to failure
}
```

Quantities can also be created from expressions created from other quantities

```scala
val forceMarch: Velocity = Length("12 km") / Hours(2.5)
val speedLimit: Velocity = UsMiles(55) / Hours(1)
```
