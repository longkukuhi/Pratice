# C++ and SQLite practice

A single-file C++ playground for two small exercises. One helper builds a `SELECT … FROM …` string from a column and table name. A second helper shows how a SQLite callback can interpret a table-existence query. Both are in [Pratice/main.cpp](Pratice/main.cpp).

## Build the exercise

Open [Pratice.xcodeproj](Pratice.xcodeproj) in Xcode, or compile from the repository root on macOS with the Xcode Command Line Tools.

```sh
clang++ -std=c++11 Pratice/main.cpp -lsqlite3 -o /tmp/pratice-demo
/tmp/pratice-demo
```

A successful run exits silently. The sample calls in `main()` are commented out, and the program creates no database. Clang may warn about assigning string literals to mutable `char*` variables in the query-building exercise.
