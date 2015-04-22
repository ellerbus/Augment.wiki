## Augment Extensions (Augment.dll)


##### Collection
  - `IsNullOrEmpty()` returns true if the collection is null or its number of items is zero
  - `IsNotEmpty()` returns the opposite of `IsNullOrEmpty()`

##### Comparable
  - `IsBetween(low, high, [inclusive=true])` returns true if the IComparable value
     is between low and high. Hi/Low range values can be exclusive or inclusive

##### DateTime
  - `BeginningOfDay(), EndOfDay()` returns the beginning (12:00:00 AM) and end of day (11:59:59 PM) respectively
  - `BeginningOfWeek([startOfWeek]), EndOfWeek([startOfWeek])` returns the beginning (12:00:00 AM) and end of week (11:59:59 PM) respectively using a default `startOfWeek` `DateTimeFormatInfo.CurrentInfo.FirstDayOfWeek`
  - `BeginningOfMonth(), EndOfMonth()` returns the beginning (12:00:00 AM) and end of month (11:59:59 PM) respectively
  - `BeginningOfQuarter(), EndOfQuarter()` returns the beginning (12:00:00 AM) and end of quarter (11:59:59 PM) respectively
  - `BeginningOfYear(), EndOfYear()` returns the beginning (12:00:00 AM) and end of year (11:59:59 PM) respectively
  - `IsWeekend()` whether or not the date is a weekend
  - `IsHoliday()` whether or not the date is a holiday (United States)
  - `IsBusinessDay()` whether or not the date is a business day (not holiday, not weekend)
  - `GetQuarter()` gets the quarter index for a given date (1-4)
  - `ToRelativeDateString()` to a human readable strings such as `3 seconds ago` or `5 days from now`
  - `ToRelativeDateStringUtc()` to a human readable strings such as `3 seconds ago` or `5 days from now`
    converting the date to UTC

##### Double
  - `PercentOf(number)` returns the percent of value as a double 0-1.0
  - `RoundTo(decimals, [mode])` returns a double rounded to a fixed number of decimals
    using a default rounding mode of MidpointRounding.AwayFromZero
  - `RoundOn(multiplier)` rounds to a multiplier, i.e. 12.23.RoundOn(5) = 10

##### Enum
  - `ToDescription` if the enum has a description attribute that is returned otherwise
    the `.ToString()` method is used.  Translations are cached with an internal dictionary

##### Integer
  - `PercentOf(number)` returns the percent of value as an integer, i.e. 20.PercentOf(100) = 20
  - `Milliseconds()` converts an integer to a TimeSpan
  - `Seconds()` converts an integer to a TimeSpan
  - `Minutes()` converts an integer to a TimeSpan
  - `Hours()` converts an integer to a TimeSpan
  - `Days()` converts an integer to a TimeSpan
  - `Months()` converts an integer to a TimeSpan
  - `Years()` converts an integer to a TimeSpan

##### StringBuilder
  - `AppendIf(condition, trueString, [falseString])` appends to a String Builder if the
    given condition is true (returns the String Builder for chaining syntax)

##### String
  - `IsNullOrWhiteSpace()` shortcut to `string.IsNullOrWhiteSpace()`
  - `IsSameAs(other)` shortcut to `string.Compare case insensitivie`
  - `FormatArgs(arg0, [args])` shortcut to `string.Format`
  - `AssertNotNull([default])` asserts that if a given string is null
    `string.EmptyString` is returned otherwise the `default` value
  - `Left(length)` similar to VB's left function
  - `Right(length)` similar to VB's right function
  - `GetLeftOf(string)` gets everything to the left of a given string
  - `GetRightOf(string)` gets everything to the right of a given string
  - `Join(separator, IEnumerable<string>)` shortcut for `string.Join`
  - `ToEnum<T>()` converts a given string to an enum either using
    direct name conversion or it's description attribute

##### TimeSpan
  - `Now()` a settable public function that calculates NOW, by default the
    function returns DateTime.Now
  - `FromNow()` converts the TimeSpan into a DateTime by adding it to `Now()`
  - `Ago()` converts the TimeSpan into a DateTime by subtracting from `Now()`

##### Type
  - `GetNameOfAssembly()` returns the assembly name for a given type
  - `GetDescription()` returns a readable description converting generics to their
    given types if available (works with MethodInfo, and MethodBase)

##### ReflectionHelper
A simple wrapper for getting and setting properties of an object instance. Not yet tuned for performance since it's a simple wrapper to your typical Reflection objects.
  - `ReflectionHelper.GetValueOfProperty(instance, name)` returns the value for the given property
  - `ReflectionHelper.GetValueOfPropertyPath(instance, path)` returns the value for the given property path
    (ie. "Parent.Child.Name")
  - `ReflectionHelper.SetValueOfProperty(instance, name, value)` sets the value for the given property
  - `ReflectionHelper.SetValueOfPropertyPath(instance, path, value)` sets the value for the given property path
    (ie. "Parent.Child.Name")