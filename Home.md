## TimeZone
1. What is a Timezone?
* A timezone is a region of the Earth where the same standard time is used.
* Timezones represent geographical regions with a consistent time offset from Coordinated Universal Time (UTC).
* Each timezone typically has a unique ID, such as "America/New_York" or "Europe/London."
2. Timezone in java.
* Java provides extensive support for handling timezones through the java.util.TimeZone class.
* The class allows you to work with timezones, get timezone offsets.
3. Timezone IDs:
* Timezones in Java are identified by their unique IDs, like "Asia/Tokyo" or "Pacific/Honolulu."
* These IDs are used to specify a particular timezone when working with dates and times.
4. Setting the Default Timezone:
* TimeZone.setDefault(TimeZone timezone) to set the default timezone.
* It's important to set the default timezone when your application starts to ensure consistent behavior.
```java
  public static void main(String[] args) {

    ZoneId zoneId = ZoneId.of("Asia/Ho_Chi_Minh");
    TimeZone.setDefault(TimeZone.getTimeZone(zoneId));

    TimeZone.setDefault(TimeZone.getTimeZone("Asia/Ho_Chi_Minh"));
  }
```
5. Getting the Default Timezone:
* Retrieve the default timezone for the system using TimeZone.getDefault().
* This default timezone is crucial for many date and time operations in Java.
* Raw offset.
```java
  public static void main(String[] args) {
    TimeZone.getDefault();
  }
```

```java
  public static void main(String[] args) {
    ZoneId zoneId = ZoneId.of("America/New_York");
    TimeZone.setDefault(TimeZone.getTimeZone(zoneId));

    System.out.println(TimeZone.getDefault().getRawOffset());
  }
```
6. Exceptions
* When setting the default timezone, it's essential to handle exceptions, especially if the provided timezone ID is invalid.
```java
    try {
      ZoneId zoneId = ZoneId.of("Europe/London");
      TimeZone.setDefault(TimeZone.getTimeZone(zoneId));
    } catch (Exception e) {
      TimeZone.setDefault(TimeZone.getDefault());
    }
```
6. Best Practices:
* Always use standard timezone IDs (e.g., "America/New_York")
* Consider using Java 8's ZoneId class for more modern timezone handling.

## Temporal interface hierarchy
1. Why Temporal Interfaces:
* The Temporal interfaces provide a common framework for working with various aspects of date and time.
* Offer a unified approach to manage dates, times, and durations.
2. Temporal Interfaces:
* Java's Temporal API includes a hierarchy of interfaces(common temporal interfaces): Temporal, TemporalAccessor, TemporalAdjuster, and more.
* The Temporal interface represents a moment or a span of time. It provides a set of methods for performing various operations on time and dates, such as addition, subtraction, and comparison. It's a core interface in the java.time package.
3. TemporalAccessor Interface:
* TemporalAccessor is an interface that represents objects capable of providing information about time and dates but cannot modify them. It defines methods for querying various aspects of time and date, like retrieving the year, month, or day.
* Class : LocalDate, LocalTime, ZonedDateTime, 
4. TemporalAdjuster Interface
* The TemporalAdjuster interface allows you to adjust temporal objects, such as LocalDate or LocalDateTime, by adding or subtracting time units or modifying specific fields like the day of the week. By implementing this interface, you can create custom adjustments for date and time objects.

5. TemporalAmount Interface:
* TemporalAmount represents an amount of time, which can be added or subtracted from a Temporal object. It's often used for operations that involve durations or periods. Common implementations include Duration and Period, representing time in seconds and years/months/days, respectively.
6. TemporalField Interface
7. ChronoLocalDate and ChronoLocalDateTime
8. Duration and Period Classes
9. ZoneId and ZonedDateTime






