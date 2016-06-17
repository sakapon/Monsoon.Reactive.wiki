## Frequency
- LeapManager class
  - Uses Listener
- PeriodicLeapManager class
  - Specifies interval

##Thinning
Use KLibrary.Reactive.
- .Thin(TimeSpan interval)
- .Thin(Filter filter)

## Smoothing
- IObservable\<Point\> Smooth(this IObservable\<Point\> source, int cacheCount = 10)
- IObservable\<Point\> Smooth(this IObservable\<Point\> source, TimeSpan interval, int cacheCount = 10)

For Point, Point[], Vector, Vector[].
