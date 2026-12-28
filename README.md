# file

A simple file abstraction for Carp.

## Installation

You can obtain this library like so:

```clojure
(load "git@github.com:carpentry-org/file@0.4.2")
```

## Usage

The main type involved in working with this library is `File`, naturally. All
file operations depend on the file being opened.

```clojure
(File.open "example.txt") ; => a Result containing a File you can write to
(File.open-with "example.txt" "a") ; => a Result containing a File you append to
```

If the file couldn’t be opened due to it not existing or file permission errors,
a `Result.Error` with an error message is returned.

The file permissions follow the [file modes](https://www.tutorialspoint.com/c_standard_library/c_function_fopen.htm)
in UNIX. The default is `"a+"`, or writing/reading. Generally, files have a
`name`, `mode`, and `file` property; you can read safely from them, but writing
to them directly is discouraged.

Before you end your operations on the file, it is good practice to close the
file again. In Carp, we do this using `close`.

```clojure
(close f)
```

You can `read` from the file—or `read-all`, if you don’t care about length—,
`write` to it, `remove` it, or `rewind` the file buffer.

```clojure
(write &f "hi")
(rewind &f)
(IO.println &(read-all &f))
```

All of these will check whether the files are actually readable and/or writable
before performing any IO actions and return a `Result.Error` if they can’t.

A successful `write` only means the data reached the standard library’s buffer,
though, so the write can still fail when that buffer is handed to the operating
system. `close` throws that final status away; `close-checked` returns it, and
`flush` forces the buffer out early so a caller can check before closing.

```clojure
(flush &f)
(close-checked f)
```

Once a read, a write or a flush on the file has failed, the error sticks: every
later `flush` and the eventual `close-checked` report it too, naming that
earlier failure rather than the call that surfaced it.

Reading is all-or-nothing: asking `read` for more values than the file holds is
a `Result.Error`, never a short result. `read-all` seeks to find the length, so
unseekable inputs such as pipes and terminals are an error as well.

When a short read is expected rather than a failure—reading a file in chunks,
say—`ByteReader.read-at-most` returns however many bytes were there.

You can also ask about the modes of the file, using the functions `readable?`,
`writable?`, or `binary-mode?`.

### Directories

`Dir.create-all` creates a directory and every parent that is missing. If the
directory is there already, that is fine.

```clojure
(match (Dir.create-all "notes/2026")
  (Result.Success _) (IO.println "ready")
  (Result.Error e) (IO.println &e))
```

`Dir.create` creates just the one directory, `Dir.remove` removes an empty one,
and `Dir.exists?` checks for one. To go through what is in a directory, use
`File.contents` or `File.walk`.

### Replacing a file

Opening a file with `"w"` empties it, so if the new content can’t be written, on
a full disk for example, the old content is lost too. `File.replace` keeps the old
file until the new content is on the disk:

```clojure
(match (File.replace "notes/2026/today.txt" "buy milk")
  (Result.Success _) (IO.println "saved")
  (Result.Error e) (IO.println &e))
```

The new file has the permissions of the old one and, if you may set it, its group,
but belongs to the current user.

`File.temp` creates a file with a name that isn’t taken yet, and `File.rename`
renames a file or a directory.

And that’s about it!

<hr/>

Have fun!
