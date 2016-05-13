## Understanding the Numbers

This is my painstakingly difficult explanation of the outputs, timers and counters.  It it imperative, for me, that a test tool's output is understood, otherwise the results cannot be trusted.  Additionally, any deviations from the dperf output compared to other instrumentation must be explainable.  This is my attempt to gain your trust.  

There are different timers and clocks used for calculating and displaying results.  
* interval  
* run time  
* second  
* run complete times  

The first timer is the "-interval" which is default one second.  dperf will use this interval as the basis for determining when to stop calculations for a test run.  
The run time is the time the run ran from start to finish.  The run time will always be longer than the requested interval because the run loop checks for to see if the current timer is greater than the start time + the interval.  These slight overages are normalized for use in the "per second" statistics and the results are displayed accurately.  
A second is one calendar second, nothing fancy there.  
A run "complete time" (labeled "Time") is the calendar time the run finished.  If I subtract a "run complete" time from the previous "run complete" time, why does it not equal the "run time" OR the interval??  The "stopwatch" timers started and stopped within a tight run loop.  All calculations and the output to the console is performed outside of this strict run loop.  The deltas you are seeing is the time it takes to calculate the results and display them on the console.  This slack time can also cause confusion, because if it takes an exaggerated .5 seconds to calculate and display, there are no IOPS during this time.  Without IOPS, the fancy disk I/O graphing window on your OS does not match the dperf display.    

Time line  
Seconds  
1-------------2-------------3-------------4-------------5-------------6-------------7-------------8---   
Runs  
A-------------BCDA-------------BCDA-------------BCDA-------------BCDA-------------BCDA-------------BCD  
In the above example there are 6 test runs with an interval of 1 second.  
The start time of the first run is A1.  
B represents when the interval should have ended.  
From B to C there is time where there may be latency and an operation needs to finish.  
The stop time of the first run is C.  
The run time is the delta from A1 to C.  
The numbers are crunched and displayed which depicted in the time from C to D.  This is the time where there are no IOPS occurring.  In this example the time is extremely exaggerated to make the point.  
The "run complete" (labeled "Time") column will display the calendar time at the instance of D.  
When test run A2 starts, we are well past the start of calendar second 2.  
After 6 test runs, we are at almost 8 calendar seconds.  This make the OS counters different than the dperf display.  But, remember, dperf is calculating an actual "per second" average of one second worth I/O.  It just has to stop and do math every once in a while.  

...Which brings me to my next point.  Simply, if you want the dperf output more closely match the OS counters, increase the interval to 10 or 30 seconds.  This greatly reduces the differences because the slack time between C and D only happen once per interval.  

##Specifying the output

dperf allows a -cols parameter which defines a 32 bit binary value that toggles a specific display item on or off.  The -cols parameter can either be a 32 character representation or a one of the shortcuts below.    
read=11101110100000000011110001100000 Displays results with mostly read statistics  
write=11101111000011110000001100000000 Displays results with mostly write statistics  
mix=11101111110000010000011101100000 Displays results with a mix of write and read statistics (default)  
all=11111111111111111111111111111111 Displays all columns  
bits=10000001110000000000001001000000 Display the bandwidth statistics in bits  
bytes=10000001110000000000000100100000 Displays the bandwidth statistics in bytes  

Available output vales can be selected with the -cols switch  

##Understanding the Data
Columns:  

1 Test run number  
  A test run is the iteration number of a specific test and occurs each interval.  
2 Date  
  The date the test was completed.  
3 Time  
  The time the test was completed.  
4 Filename  
  The file which in which the I/O is occurring.  
5 File size  
  The size of the file in which the I/O is occurring.  
6 Block size  
  The size of the block used for I/O.  
7 Run time  
  The amount of time the run ran, which will be close the the interval. (see above)  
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
24 Write Kbps  
  The number of kilobytes written per second.  
25 Write Mbps  
  The number of megabytes written per second.  
26 Read Mbps  
  The number of megabits read per second.  
27 Read Kbps  
  The number of kilobytes read per second.  
28 Read Mbps  
  The number of megabytes written per second.  
29 Write bytes  
  The number of bytes written per interval.  
30 Read bytes  
  The number of bytes read per interval.
31 IO percent  
  The percent of time dperf was performing I/O during the interval.  
32 CPU percent  
  The percent of time dperf was performing calculations and displaying text during the interval.  