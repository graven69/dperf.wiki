Understanding the output

dperf allows a -cols parameter which defines a 32 bit binary value that toggles a specific display item on or off.  There are also a number of shortcuts like "-cols read" or "-cols write".

Available output vales can be selected with the -cols switch

Columns:

1 Test run number
  A test run is the iteration number of a specific test and occurs each interval
2 Date
  The date the test was run
3 Time
  The time the test was run
4 Filename
  The file which in which the I/O is occurring
5 File size
  The size of the file in which the I/O is occurring
6 Block size
  The size of the block used for I/O
7 Run time
  The amount of time spent on the test which will be close the the interval.  Occasionally, an operation starts prior to the end of the interval and finishes after the duration of the interval which makes the test run longer than the requested interval.  These overages are considered and computed correctly when displaying a "per second" value, you do not need to apply any new math in hopes of getting more accurate numbers.
8 Writes per second
  The number of write operations performed in one second rounded to the nearest 1s place - note it is a per second measurement, not a per interval measurement.
9 Reads per second
  The number of read operations performed in one second rounded to the nearest 1s place - note it is a per second measurement, not a per interval measurement.
10 IOPS
  A sum of the writes per second and the reads per second.
11 Write minimum seek time
  A write seek time is the time it takes to locate the block in the file prior to a write operation, the minimum is the lowest recorded value during the interval.
12 Write maximum seek time
  A write seek time is the time it takes to locate the block in the file prior to a write operation, the maximum is the highest recorded value during the interval.
13 Write average seek time
  A write seek time is the time it takes to locate the block in the file prior to a write operation, the average is the average of all recorded values during the interval.
14 Write minimum latency
  A write latency value is the time between beginning a write operation and completing a write operation, the minimum write latency is the fastest recorded value during the interval.
15 Write maximum latency
  A write latency value is the time between beginning a write operation and completing a write operation, the maximum write latency is the slowest recorded value during the interval.
16 Write average latency
  A write latency value is the time between beginning a write operation and completing a write operation, the average write latency is the average of all recorded values during the interval.
17 Read minimum seek time
  A read seek time is the time it takes to locate the block in the file prior to a read operation, the minimum is the lowest recorded value during the interval.
18 Read maximum seek time
  A read seek time is the time it takes to locate the block in the file prior to a read operation, the maximum is the highest recorded value during the interval.
19 Read average seek time
  A read seek time is the time it takes to locate the block in the file prior to a read operation, the average is the average of all recorded values during the interval.
20 Read minimum latency
  A read latency value is the time between beginning a read operation and completing a read operation, the minimum read latency is the fastest recorded value during the interval.
21 Read maximum latency
  A read latency value is the time between beginning a read operation and completing a read operation, the maximum read latency is the slowest recorded value during the interval.
22 Read average latency
  A read latency value is the time between beginning a read operation and completing a read operation, the average read latency is the average of all recorded values during the interval.
23 Write Mbps
  The number of bits written per second.
24 Write KBps
  The number of kilobytes written per second.
25 Write MBps
  The number of megabytes written per second.
26 Read Mbps
  The number of megabits read per second.
27 Read KBps
  The number of kilobytes read per second.
28 Read MBps
  The number of megabytes written per second.
29 Write bytes

30 Read bytes

31 IO percent

32 CPU percent