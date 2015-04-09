open
====

This function is responsible for opening a file and giving you a loaded instance of stream that is ready for reading, writing, or updating.  Currently newline delimited JSON and MsgPack are supported alongside GZIP and XZ compression and when possible the file and compression types are sniffed out based on the file extensions.  These parameters can be explicitly provided via `driver` and `compression`.  Additional driver specific or compression specific options can be supplied by passing a dictionary to `do` and/or `co`.  For example, the GZIP driver uses `gzip.GzipFile()` internally so if the user wants to specify `GzipFile()`'s 'compresslevel' keyword argument they would do:

```python
with gpsd_format.open('outfile.msg.gz', 'w', co={'compresslevel': 9}) as src:
    for msg in src:
        pass
```

Additionally, some drivers and compression formats support additional modes that compliment r, w, a.  If the user wants to pass a more specific mode to a compression driver, they would do:

```python
with gpsd_format.open('outfile.msg.gz', 'w', cmode='wb') as src:
    for msg in src:
        pass
```

Both of these features are currently untested and it is up to the user to make sure they are passing a complimentary 'dmode' and 'cmode'.

### Simple Conversion Examples ###

Read from newline delimited JSON and write to GZIP compressed MsgPack:

```python
import gpsd_format
with gpsd_format.open('input.json') as src, gpsd_format.open('output.msg.gz', 'w') as dst:
    for msg in src:
        dst.write(msg)
```

Read MsgPack compressed with GZIP and write to newline JSON with XZ compression without using file extensions:

```python
import gpsd_format
with gpsd_format.open('input', driver='msgpack', compression='gzip') as src, \
         gpsd_format.open('output', 'w', driver='newlinejson', compression='xz'):
    for msg in src:
        dst.write(msg)
```

Stream
======

A file-like object that reads, writes, and validates GPSD data.  Best accessed via `gpsd_format.open()`.

When reading and writing `Stream()` can perform message manipulation and validation to ensure more uniform data - there are several key flags that change how `Stream()` reads and writes data:

1. `force_msg` : On read and write force the message being handled to be GPSD compliant by removing fields that do not belong and adding missing fields with default values.
2. `keep_fields` : On read and write don't remove unrecognized fields.
3. `skip_failures` : If an exception is encountered don't choke - log pertinent information and keep going.
4. `convert` : When reading import date/time fields into an instance of `datetime.datetime` and export to a string when writing.  This can be expensive so if you can work with the dates and times as strings it is best to set this to `False`.

These parameters will likely be modified before the first stable release to match this list of things a user would want to do with a message https://gist.github.com/geowurster/03848f2cd20dccf1a575