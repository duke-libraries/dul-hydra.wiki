## RVM requirements

[Credit: http://www.tiplite.com/how-to-install-rvm-on-windows-using-cygwin/]

* curl (for downloading RVM installer script)
* git (for downloading RVM files)
* mingw64-i686-gcc-g++ (for compiling Ruby sources)
* make (for compiling Ruby sources)
* automake (for compiling Ruby sources)
* readline + source (for readline support in irb)
* libreadline7 + source (for readline support in irb)
* zlib-devel (required for installing gems)

## Requirement for specific gems

ffi
* libQtCore4-devel

sqlite3
* libsqlite3
* libsqlite3-devel