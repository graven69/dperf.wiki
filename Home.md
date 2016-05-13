# Welcome to the dperf wiki!

As a guy with networking background, I have written many test tools for characterizing network performance.  I have not published them because there are many network performance testing tools already on the market.  When I starting working with storage and SAN storage in particular I found it very difficult to test and benchmark.  There were some products on the market, but they only solved a small part of the problem.  I needed something that would run natively on all operating systems and provide consistent results.  I also wanted many metrics, like read and write latencies, and throughput.

So I began this project.  The most important item I learned is the thing I call an IOP may not be the same thing you call an IOP.  An IOP is a very generic term that, without qualifiers, doesn't specify if it is a read operation or write operation, may not specify block size, and we also need to know if it's sequentially or randomly accessing the data.

So I recommend when you specify IOPS as a metric it is the form of 300 Read IOPS, 128k block size, random access.

With that information people can begin to understand and make apples to apples comparisons.

By default, dperf uses 128k blocks (131072 bytes) and always tests in random access.  The block size can be changed, but the access will always be random.

Be sure to read how to [defeat caching](https://github.com/graven69/dperf/wiki/defeat-caching) to determine actual IOPS and not report the speed of your RAM!

dperf provides a lot of data, to understand what you are reading, see the [understanding the output](https://github.com/graven69/dperf/wiki/understanding-the-output) section.