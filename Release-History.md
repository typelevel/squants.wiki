### 0.4.0-SNAPSHOT
This is the version for the currency nightly build.  It includes all work-in-progress since the last release version.  It may include experimental and other features that are in a state of flux.  

Current work in this development version includes:

* Improved Json Serialization

### 0.3.3 (Current Release)
April 22, 2014

* Add the approx method and corresponding =~ and ~= operators
* Refactor equals implementation to support proper comparisons with null values
* Add conversions for all Quantity types to console initialCommands.
* Improvements to Money
* UnitOfMeasure simplification
* Vectors (experimental)
* Additional Units 
  * Length: Nanometers
  * Volume: Nanolitres, Microlitres, Centilitres, Decilitres, Hectolitres
  * Energy: Picojoules, Nanojoules, Microjoules, Millijoules, Kilojoules, Megajoules, Gigajoules, Terajoules
  * Money: MYR
* Arbitrary Numeric type support for Quantity factory methods - All Quantity factory methods will accept arbitrary numeric types for initial values.  In the current iteration these values will be converted to a Double within the Quantity object.  Nevertheless, this is an important first step to supporting arbitrary numeric types for the underlying value as well.

Thanks to Jeremy Apthorp for his contributions.

Migration Note - The unit Milliliters has been renamed to Millilitres, which may require a change to user code.  Implicit conversions are available for both spellings.

### 0.2.3
April 6, 2014

This is the first "pre-release" version.  It includes many features

* Over 50 Quantity Types
* Over 180 Units of Measure
* Support for Money, Prices, and Foreign Exchange
* Quantity Ranges
* Natural Language DSL
