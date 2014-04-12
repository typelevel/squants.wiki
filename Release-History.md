### 0.3.0-SNAPSHOT
This is the version for the currency nightly build.  It includes all work-in-progress since the last release version.  It may include experimental and other features that are in a state of flux.  

Current work in this development version includes:

* Add the approx method and corresponding =~ operator
* Refactor equals implementation to support proper comparisons with null values
* Add conversions for all Quantity types to console initialCommands.
* Improvements to Money
* UnitOfMeasure simplification
* Vectors (experimental)
* Additional Units 
  * Length: Nanometers
  * Volume: Nanolitres, Microlitres, Centilitres, Decilitres, Hectolitres

Migration Note - The unit Milliliters has been renamed to Millilitres.  Implicits are available for both spellings.

### 0.2.3 (Current Release)
This is the first "pre-release" version.  It includes many features

* Over 50 Quantity Types
* Over 180 Units of Measure
* Support for Money, Prices, and Foreign Exchange
* Quantity Ranges
* Natural Language DSL
