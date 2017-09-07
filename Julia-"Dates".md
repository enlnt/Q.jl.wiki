Let's write a simple function to explore subtypes
```
julia> function typetree(T, indent=0)
         println("  "^indent, T)
         for S in subtypes(T)
           typetree(S, indent+1)
         end
       end
typetree (generic function with 2 methods)
```
```
julia> typetree(Dates.AbstractTime)
Base.Dates.AbstractTime
  Base.Dates.Calendar
    Base.Dates.ISOCalendar
  Base.Dates.CompoundPeriod
  Base.Dates.Instant
    Base.Dates.UTInstant
  Base.Dates.Period
    Base.Dates.DatePeriod
      Base.Dates.Day
      Base.Dates.Month
      Base.Dates.Week
      Base.Dates.Year
    Base.Dates.TimePeriod
      Base.Dates.Hour
      Base.Dates.Microsecond
      Base.Dates.Millisecond
      Base.Dates.Minute
      Base.Dates.Nanosecond
      Base.Dates.Second
  Base.Dates.TimeType
    Base.Dates.Time
    Date
    DateTime
```