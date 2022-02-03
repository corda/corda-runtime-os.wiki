# Debugging Windows File Locking

## Root cause and fix

The main source of all Windows locking problems are unclosed `AutoCloseable` subclasses.

This includes, but is not limited to incorrect usage of:

* `Files.newInputStream`
* `Files.list(...)`

Ensure that these use the `.use { }` scope function, or our `Path.list(block: (Stream<Path>) -> R)` extension function.

## Debugging via Linux

When Linux opens a file, and continues to hold a file descriptor to it, you can find these listed in 

```
ls -l /proc/<pid>/fd
```

If we're debugging an integration test we can find the `pid` whilst grepping for the port:

```
ps -cdef | grep 'address=5005'
```

And then generalise that to a `watch` task:

```
watch -n 1 ls -l /proc/$(ps -cdef | grep 'address=5005' | head -1 | awk '{print$2}')/fd \| grep junit
```

and lastly `grep` it for files in `junit` folders.

Now we have this, we can run the integration (or unit tests if we omit the `5005` part) and step through watching when file descriptors appear.
