## Use
```<!DOCTYPE html>
<html>
<head>
    <script src="Scripts/jquery-3.1.1.js"></script>
    <script src="Scripts/anyresolver/anyresolver.date.js"></script>
    <script src="Scripts/anyresolver/anyresolver.persiandate.js"></script>
</head>
<body>
<script>
    
    var date = PersianDate.now;
    $("<div dir='rtl'/>").text(date.toString("dddd dd MMMM yyyy ساعت HH:mm:ss.fff")).appendTo("body");

    date = new PersianDate("1396/4/3 22:15:25.453");
    $("<div dir='rtl'/>").text(date.toString("dddd dd MMMM yyyy ساعت HH:mm:ss.fff")).appendTo("body");

</script>
</body>
</html>
```

## Constructors
### PersianDate(year, month, day, hour, minute, second, millisecond)
Initializes a new instance of the PersianDate object to the specified year, month, day, hour, minute, second, and millisecond.

### PersianDate(ticks)
Initializes a new instance of the PersianDate object to a specified number of ticks.

### PersianDate(dateString)
Initializes a new instance of the PersianDate object to a specified string representation of a date and time.

### PersianDate(gregorianDate)
Initializes a new instance of the PersianDate object to a specified Gregorian date.

## Properties

### date
Gets a PersianDate object that is set to the date of this instance.

### day
Get or set day between 1 and 31 (Depend on year and month can be variable).

### dayName
Get the day name.

### dayOfWeek
Gets the day of the week represented by this instance.

### dayOfYear
Gets the day of the year represented by this instance.

### firstDateOfMonth
Gets a PersianDate object that is set to the first date and time of the month represented by this instance.

### firstDateOfWeek
Gets a PersianDate object that is set to the first date and time of the week represented by this instance.

### firstDateOfYear
Gets a PersianDate object that is set to the first date and time of the year represented by this instance.

### hour
Get or set hour between 0 and 23.

### lastDateOfMonth
Gets a PersianDate object that is set to the last date and time of the month represented by this instance.

### lastDateOfWeek
Gets a PersianDate object that is set to the last date and time of the week represented by this instance.

### lastDateOfYear
Gets a PersianDate object that is set to the last date and time of the year represented by this instance.

### millisecond
Get or set millisecond between 0 and 999.

### minute
Get or set minute between 0 and 59.

### month
Get or set month between 1 and 12.

### monthName
Get the month name.

### numberOfDays
Gets the number of days from 1/1/1 to date and time of this instance.

### second
Get or set second between 0 and 59.

### shortDayName
Get the short version of day name.

### shortMonthName
Get the short version of month name.

### ticks
Gets the number of ticks from 1/1/1 to date and time of this instance.

### year
Get or set year between 1 and 9377.

## Static Properties
### now
Gets a PersianDate object that is set to the current date and time on this computer.

### today
Gets a PersianDate object that is set to the current date.

### yesterday
Gets a PersianDate object that is set to the yesterday date.

## Methods
### addDays(n)
Adds the specified number of days to the value of this instance.

### addHours(n)
Adds the specified number of hours to the value of this instance.

### addMilliseconds(n)
Adds the specified number of milliseconds to the value of this instance.

### addMinutes(n)
Adds the specified number of minutes to the value of this instance.

### addMonths(n)
Adds the specified number of months to the value of this instance.

### addSeconds(n)
Adds the specified number of seconds to the value of this instance.

### addYears(n)
Adds the specified number of years to the value of this instance.

### set(year, month, day, hour, minute, second, millisecond)
Set all properties of date.

### toDate()
Convert the current Persian date to the Gregorian date

### toLongDateString(format)
Converts the value of the current PersianDate object to its equivalent long date string representation with "dddd dd MMMM yyyy" format.

### toLongTimeString(format)
Converts the value of the current PersianDate object to its equivalent long time string representation with "HH:mm:ss" format.

### toShortDateString(format)
Converts the value of the current PersianDate object to its equivalent short date string representation with "yyyy/MM/dd" format.

### toShortTimeString(format)
Converts the value of the current PersianDate object to its equivalent short time string representation with "HH:mm" format.

### toString(format)
Converts the value of the current PersianDate object to its equivalent string representation.


## Static Methods
### fromDate(date)
Convert the specified Gregorian date to the Persian date

### fromTicks(ticks)
Convert the specified number of ticks to the Persian date

### getDaysInMonth(year, month)
Returns the number of days in the specified year and month.

### getMonthName(month)
Returns the month name from the specified month number.

### getShortMonthName(month)
Returns the short version of the month name from the specified month number.

### isLeap(year)
Returns an indication whether the specified year is a leap year.

### parse(dateString)
Converts the string representation of a date and time to its PersianDate equivalent.

## Constants
### MAX_VALUE
Represents the largest possible value of PersianDate.

### MIN_VALUE
Represents the smallest possible value of PersianDate.