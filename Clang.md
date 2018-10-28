C++ modules TS support in Clang

# Basics

Create interface file `file.pcm` from source file `file.cppm`.
```
clang++ --std=c++17 -fmodules-ts -x c++-module --precompile file.cppm -o file.pcm
```

* `-fmodules-ts` - enables Modules TS support.
* `-x c++-module` - specifies the input is module source file so it can have any extension.
* `--precompile` - create precompiled header from source file.

Consume interface file `file.pcm`
```
clang++ --std=c++17 -fmodules-ts -fmodule-file=file.pcm -c main.cpp
```

* `-fmodules-ts` - enables Modules TS support.
* `-fmodule-file=` - specifies a interface file to consume.

# Additional flags

`-fprebuilt-module-path=.` - Specify directory where interface files are stored.

# References

 * [https://github.com/llvm-mirror/clang/blob/master/test/Driver/modules-ts.cpp]()
 * [https://stackoverflow.com/questions/48596805/linking-c-modules-ts-using-clang]()