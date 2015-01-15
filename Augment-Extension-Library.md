## Augment Extensions (Augment.dll)

List of available Extensions:
- Collection
  - `IsNullOrEmpty()` returns true if the collection is null or its number of items is zero
  - `IsNotEmpty()` returns the opposite of `IsNullOrEmpty()`
- Comparable
  - `IsBetween(low, high, [inclusive=true])` returns true if the IComparable value
     is between low and high. Hi/Low range values can be exclusive or inclusive
- DateTime
  - `BeginningOfDay(), EndOfDay()` returns the beginning (12:00:00 AM) and end of day (11:59:59 PM) respectively
  - `BeginningOfWeek([startOfWeek]), EndOfWeek([startOfWeek])` returns the beginning (12:00:00 AM) and end of week (11:59:59 PM) respectively using a default `startOfWeek` `DateTimeFormatInfo.CurrentInfo.FirstDayOfWeek`
  - `BeginningOfMonth(), EndOfMonth()` returns the beginning (12:00:00 AM) and end of month (11:59:59 PM) respectively
  - `BeginningOfQuarter(), EndOfQuarter()` returns the beginning (12:00:00 AM) and end of quarter (11:59:59 PM) respectively
  - `BeginningOfYear(), EndOfYear()` returns the beginning (12:00:00 AM) and end of year (11:59:59 PM) respectively
- Double
  - `PercentOf(number)` returns the percent of value as a double 0-1.0
  - `RoundTo(decimals, [mode])` returns a double rounded to a fixed number of decimals
    using a default rounding mode of MidpointRounding.AwayFromZero
  - `RoundOn(multiplier)` rounds to a multiplier, i.e. 12.23.RoundOn(5) = 10
- Enum
  - `ToDescription` if the enum has a description attribute that is returned otherwise
    the `.ToString()` method is used.  Translations are cached with an internal dictionary
- Integer
  - `PercentOf(number)` returns the percent of value as an integer, i.e. 20.PercentOf(100) = 20
  - `Milliseconds()` converts an integer to a TimeSpan
  - `Seconds()` converts an integer to a TimeSpan
  - `Minutes()` converts an integer to a TimeSpan
  - `Hours()` converts an integer to a TimeSpan
  - `Days()` converts an integer to a TimeSpan
  - `Months()` converts an integer to a TimeSpan
  - `Years()` converts an integer to a TimeSpan
- StringBuilder
- String
- TimeSpan
- Type
  - `GetNameOfAssembly()` returns the assembly name for a given type
  - `GetDescription()` returns a readable description converting generics to their
    given types instead of ``1`.  For a method it will return a description of the
    method with parameter descriptions as well instead of ``1`
