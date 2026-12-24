# Contributing

## Build and test

You need a compiler with C++23 support, such as g++ 13 or newer.

| | Windows | Linux and macOS |
|---|---|---|
| Build | `.\build.bat` | `make` |
| Test | `.\build.bat test` | `make test` |
| Benchmark | `.\build.bat bench` | `make bench` |

The first test run downloads GoogleTest and checks it against a fixed checksum.

For changes to locking or threads, also run the tests with a sanitizer on Linux or macOS. Run
`make clean` before switching from one sanitizer to another.

```sh
make test SANITIZE=thread
```

## Guidelines

- Keep each pull request to one change, and add a test when behavior changes.
- Keep operating system calls inside `File` and `Socket`, so everything else stays portable.
- Do not add runtime dependencies.
- The code has to compile without warnings under `-Wall -Wextra`.
- A change to the record format or the protocol also needs an update to the README.
