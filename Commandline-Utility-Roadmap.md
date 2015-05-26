Overview
========

There are a lot of commands that can/should be chained together into mini pipelines, which is pretty straightforward with `pipe` but would likely be significantly faster with [click command chaining](http://click.pocoo.org/4/commands/#multi-command-chaining).

The goals of the `gpsdio` CLI:

1. **The MVP** - Lower the barrier of entry to AIS by providing common ETL and filtering commands.
2. Provide a plugin architecture to make it easier to expand `gpsdio` functionality without having an enormous dependency list.
3. More complex ETL operations like direct access to NMEA data, the ability to split a file by criteria, and rasterization.
4. High level analytical and processing operations like despoofing and raster sampling.


Goal 1
------

1. `etl` - The general purpose data translation and filtering command.
2. `info` - Provide a report about the data contained within a file and its condition.  The intersection between `ogrinfo`, `lasinfo`, and `fio/rio info`.
3. `cat` - Dump the contents of a GPSD file to stdout.  Can be combined with `etl` but everyone knows what `cat` means and does.
4. `load` - Read data from stdin and dump the contents to a GPSD file.  Can be combined with `etl` but nicely compliments `cat` if that sticks around as its own command.
5. `sort` - Sort data by time.
6. `env` - Show environment information.  Drivers, I/O options, etc.

Goal 2
------

1. `vector` - Export data to a vector file.  Include an optional line file to compliment points.
2. `parse` - A `libais` plugin that at the very least allows users to decode NMEA to some other GPSDIO format.
3. `rasterize` - Generate density rasters.
4. `bq` - Extract data directly from `bigquery`.
5. `geohash` - Apply gridcodes or some other geohash to the data.


Goal 3
------

1. `split` - Split a file by a criteria like day or MMSI.
2. `read-nmea` - Direct access to NMEA via a `libais` driver.


Goal 4
------

1. `despoof` - A despoofer that operates on a small chunk of data like one day's worth of data for one MMSI.
2. `sample` - Maybe not the best CLI option but stream in points and sample against rasters or vectors.


Additional notes
----------------

Being able to extract attributes from the `info` command, ESPECIALLY the bbox, quick and efficiently is important.  The `fio/rio info --bounds` approach works really well.  A JSON parser written in C/C++ is mandatory.

Make it easy to perform ETL options in parallel when possible.