open
====

This function is responsible for opening a file and giving you a loaded instance of stream that is ready for reading, writing, or updating.  Currently newline delimited JSON and MsgPack are supported alongside GZIP and XZ compression and when possible the file and compression types are sniffed out based on the file extensions.  These parameters can be explicitly provided via `driver` and `compression`.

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

There are 