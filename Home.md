# Documentation

## Installation

This package can be installed creating a new folder in your Unity Packages directory and running

```
git clone https://github.com/CalamityBox/GameTime.git
```
from your terminal in the empty folder. To verify installation, open the Unity **Tests** window and
run all available unit tests.

## Duration

The `Duration` struct is used to manage intervals of time, or timespans. Unlike
the `TimeOnly` struct, a `Duration` is not bound to one day. The max value of a
`Duration` is bound by `Int64.MaxValue`, which means that the `Duration` timespan
is bound between `[-Int64.MaxValue, Int64.MaxValue]` milliseconds where 
`Int64.MaxValue` is equal to `9,223,372,036,854,775,807`. In a more human-readable
format, this corresponds to a range of a little over $\pm$ 106,751,991,167 days.

### Constructors

#### 1 `Duration(TimeOnly timeOnly)`

Converts a `TimeOnly` struct into a `Duration`. The constructor will assume
that the `BackingTime` (time elapsed since midnight) of the `TimeOnly` is the 
timespan to use. For example, if the `TimeOnly` is equalivalent to `"2:30 AM"`,
then the timespan of the `Duration` will be equivalent to `2.5 hours`.

```csharp
TimeOnly time = new(2, 30); // The time is 2:30 AM
Duration duration = new(time); // The duration is 2.5 hours
```

#### 2 `Duration(int days, int hours, int minutes, int seconds, int milliseconds)`

Creates a new `Duration` struct equivalent to the sum of input timespan parameters. The
parameters will be converted to simplest form, relative to clock formatting, on assignment.

#### 3 `Duration(int hours, int minutes, int seconds = 0)`

Creates a new `Duration` struct equivalent to the sum of input timespan parameters. The
parameters will be converted to simplest form, relative to clock formatting, on assignment.

#### 4 `Duration(float milliseconds)`

Creates a new `Duration` struct where `milliseconds` is the total amount of time elapsed.
The `float` be **truncated** to a `long`.

#### 5 `Duration(int milliseconds)`

Creates a new `Duration` struct where `milliseconds` is the total amount of time elapsed.
The `int` be **parsed** to a `long`.

#### 6 `Duration(long milliseconds)`

Creates a new `Duration` struct where `milliseconds` is the total amount of time elapsed.

### Properties

#### Day

An `int` representing the number of days elapsed in simplest form.

#### Hour

An `int` representing the number of hours elapsed in simplest form, relative to a clock format.

#### Minute

An `int` representing the number of minutes elapsed in simplest form, relative to a clock format.

#### Second

An `int` representing the number of seconds elapsed in simplest form, relative to a clock format.

#### Millisecond

An `int` representing the number of milliseconds elapsed in simplest form, relative to a clock format.

#### BackingTime

A `long` representing the total number of milliseconds elapsed for the entire `Duration`.

### Public methods

#### IsBetween

Determines if this `Duration` is between a lower and upper `Duration`, inclusive.
**Note** that the comparison is performed on the literal value and not the absolute value. Thus,
a `Duration` of -2 hours is between -3 and -1 hours. However, it is not between 1 and 3
hours, even though the absolute value is 2 hours.

```csharp
Duration duration = new(1, 0); // The duration is 1 hour
Duration lower = new (0); // The duration is 0 time elapsed
Duration upper = new(2, 0); // The duration is 2 hours

Debug.Log(duration.IsBetween(lower, upper)); // true
```

**ArgumentException:** The `IsBetween` method is not defined when the lower bound is
greater than the upper bound.

#### FlattenDays

Calculates the total milliseconds elapsed excluding the `Day` component and returns it
as a `long`. In practice, this returns the equivalent number of milliseconds elapsed to 
a `TimeOnly` struct whose `Hour`, `Minute`, `Second`, and `Millisecond` components are 
equal to this `Duration`.

#### Abs

Converts a `Duration` into its absolute value. If the timespan is zero or positive, then
`myDuration` is equal to `myDuration.Abs()`. If the timespan is negative, then
`myDuration` is equal to `-1 * myDuration.Abs()`.

### Constants

Depending on the needs of your game, it may be common to perform operations on a `Duration`
or `TimeOnly` in standard intervals of a unit, such as one day or one hour. For example,
there may be a cutscene that should advance in-game time by three hours upon completion,
or a "time trials" race where the player must beat a time of 5 minutes. Therefore, the 
`Duration` struct provides the following constants:

|         Constant          |             Value             |
|:-------------------------:|:-----------------------------:|
|      `Duration.Zero`      |       `new Duration(0)`       |
| `Duration.OneMillisecond` |       `new Duration(1)`       |
|   `Duration.OneSecond`    |    `new Duration(0, 0, 1)`    |
|   `Duration.OneMinute`    |     `new Duration(0, 1)`      |
|    `Duration.OneHour`     |     `new Duration(1, 0)`      |
|     `Duration.OneDay`     | `new Duration(1, 0, 0, 0, 0)` |

#### Example

```csharp
public class TeamTrialsManager : MonoBehaviour
{
    
    private Duration _passingTime = 5 * Duration.OneMinute;
    
    // ... rest of the class
    
    private void IsPassingTime(Duration playerTime)
    {
        return playerTime <= _passingTime;
    }
    
}
```