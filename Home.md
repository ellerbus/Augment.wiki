## Welcome to the Augment wiki!

*What is Augment?* By definition _augment_ means to make (something)
greater by adding to it.  While .NET has an abundance of libraries
that make coding fantastic, I found myself reusing and copying several
extension files from project  to project. So I decided to place them
into a common library and share with anyone who is interested.  This
is a small collection of common code I've collected over the years
from various sources (some known, others unfortunately forgotten).

List of available Extensions:
- Collection
  - `IsNullOrEmpty()` returns true if the collection is null or its number of items is zero
  - `IsNotEmpty()` returns the opposite of `IsNullOrEmpty()`
- Comparable
  - `IsBetween(low, high, [inclusive=true])` returns true if the IComparable value
     is between low and high. Hi/Low range values can be exclusive or inclusive
- DateTime
- Double
- Enum
- Integer
- StringBuilder
- String
- TimeSpan
- Type