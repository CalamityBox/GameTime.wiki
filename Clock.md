The `Clock` is the primary component to manage in-game time. It uses a `TimeOnly` struct to track and manage in-game time and 
communicate it to other game components. 

Often a game needs a clock of only one format, such as a clock that 
displays times as "8 AM" and invokes events only when the hour changes, or a clock that displays as "8:00 AM" 
and invokes events whenever the hour or minute changes. Therefore, the `Clock` is arranged into several 
classes of varying levels of time specificity that are created with sensible defaults.

## Constructor

The `BaseClock` is an abstract class and thus cannot be initialized. However, every inheriting clock has
the same constructor which accepts a `TimeOnly` starting time and an optional `string` parameter to
set the default format of the clock.

## Events

### OnTimeChanged

The `OnTimeChanged` event invokes when the `Time` property changes at the level of specificity set
by the inheriting class. For example, `HourClock.OnTimeChanged` event will only invoke when the `Hour`
component of the `Time` property has changed. Behind the scenes, every ```Clock``` still stores the full
precision time down to the millisecond.

Every time changed event

- `OnHourChanged`
- `OnMinuteChanged`
- `OnSecondChanged`
- `OnMillisecondChanged`

Inherits from the `OnTimeChangedEventArgs` class and can access the same properties which includes
the following:

- **Time -** `TimeOnly` The time recorded by the clock when the event was invoked.
- **TimeString -** `string` The formatted string of `Time` using the clock's `Format` property. This is
useful because the `TimeOnly` struct cannot track a default format, so displaying the time would require
clunky reference to the clock.
- **PreviousTime -** `TimeOnly` The time recorded by the clock the frame before the event was invoked.
- **PreviousTimeString -** `string` The formatted string of `PreviousTime` using the clock's `Format` property.
- **DeltaTime -** `Duration` The timespan between `Time` and `PreviousTime`.
- **DayProgress -** `float` The proportion of the day completed relative to the start time, midnight.

```csharp
public class TimeManager : MonoBehaviour, ISingleton
{
    public MinuteClock Clock;
}

public class MyGameObject
{
    private TextMeshProUGui _timeDisplay;
    
    private void Start() 
    {
        TimeManager.Instance.Clock.OnTimeChanged += TimeManager_OnTimeChanged;
        _timeDisplay = GetComponent<TextMeshProUGui>();
    }
    
    private void TimeManager_OnTimeChanged(object sender, BaseClock.OnTimeChangedEventArgs e)
    {
        // Without using TimeString event property
        _timeDisplay.text = e.Time.ToString(TimeManager.Instance.Clock.Format)
        
        // With TimeString property
        _timeDisplay.text = e.TimeString
    }
}
```

## Properties

### Time

A ```TimeOnly``` that represents the current time recorded by the clock.

### Format

A ```string``` that represents the default format of the clock when the ```ToString``` method is invoked
without a ```format``` provided or when it is called implicitly in a template string, such as

```csharp
// Create a new clock set to the time 9:45:03:601 AM
private TimeOnly _startTime = new(9, 45, 3, 601);
private MinuteClock _clock = new(_startTime); // Default MinuteClock time format is "h:mm tt"

Debug.Log($"{_clock}"); // Prints "9:45 AM" to the console
```

Every clock stores the full-precision time, and can therefore display the time in any format.

## HourClock

The ```HourClock``` is a clock whose specified level of precision is the ```Hour``` component of ```Time```. 
An example of where this class could be used is *Five Night's At Freddy's*. The game builds tension by only 
displaying the hour of the time because it is more stressful for the player to not know the exact amount of 
time remaining in the day.

### Events

#### OnTimeChanged

The ```OnTimeChanged``` event of an ```HourClock``` will only invoke when the ```Hour``` component of
```Time``` has changed.

#### OnHourChanged

The ```OnHourChanged``` event will invoke whenever the ```Hour``` component of ```Time``` has changed. The
```HourClock``` is unique in that the ```OnHourChanged``` event is functionally equivalent to the
```OnTimeChanged``` event.

## MinuteClock

The ```MinuteClock``` is a clock whose specified level of precision is the ```Hour``` and ```Minute``` 
components of ```Time```. An example of where this class could be used is *Stardew Valley*. The time
displayed to the user only shows the hour and minute, and NPC scheduled activities update on hour
and minute level precision.

### Events

#### OnTimeChanged

The ```OnTimeChanged``` event of a ```MinuteClock``` will invoke when the ```Hour``` or ```Minute``` components
of ```Time``` have changed.

#### OnHourChanged

The ```MinuteClock``` has access to the ```OnHourChanged``` event of the ```HourClock```.

#### OnMinuteChanged

The ```OnMinuteChanged``` event will invoke whenever the ```Minute``` component of ```Time``` has changed.

## SecondClock

The ```SecondClock``` is a clock whose specified level of precision is the ```Hour```, ```Minute```,
and ```Second``` components of ```Time```.

### Events

#### OnTimeChanged

The ```OnTimeChanged``` event of a ```SecondClock``` will invoke when the ```Hour```, ```Minute```, 
or ```Second``` components of ```Time``` have changed.

#### OnHourChanged

The ```SecondClock``` has access to the ```OnHourChanged``` event of the ```HourClock```.

#### OnMinuteChanged

The ```SecondClock``` has access to the ```OnMinuteChanged``` event of the ```OnMinuteChanged```.

### OnSecondChanged

The ```OnSecondChanged``` event will invoke whenever the ```Second``` component of ```Time``` has changed.

## MillisecondClock

The ```MillisecondClock``` is a clock whose specified level of precision is the ```Hour```, ```Minute```,
```Second```, and ```Millisecond``` components of ```Time```.

### Events

#### OnTimeChanged

The ```OnTimeChanged``` event of a ```SecondClock``` will invoke when the ```Hour```, ```Minute```,
```Second```, or ```Millisecond``` components of ```Time``` have changed. The ```Millisecond``` clock
is unique in that the ```OnTimeChanged``` event is equivalent to any change in the ```Time```
property.

#### OnHourChanged

The ```MillisecondClock``` has access to the ```OnHourChanged``` event of the ```HourClock```.

#### OnMinuteChanged

The ```MillisecondClock``` has access to the ```OnMinuteChanged``` event of the ```MinuteClock```.

#### OnSecondChanged

The ```MillisecondClock``` has access to the ```OnSecondChanged``` event of the ```SecondClock```.

#### OnMillisecondChanged

The ```OnMillisecondChanged``` event will invoke whenever the ```Millisecond``` component of ```Time``` has changed.