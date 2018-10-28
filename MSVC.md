C++ modules TS support in MSVC

# Basics

Create interface file `file.ifc` from source file `file.ixx`.
```
cl /experimental:module /module:interface -c file.ixx /module:output file.ifc
```

* `/experimental:module` - enables Modules TS support.
* `/module:interface` - specifies the input is module source file so it can have any extension.
* `/module:output` - specifies output interface file.

Consume interface file `file.ifc`
```
cl /experimental:module /module:reference file.ifc -c main.cpp
```

* `/experimental:module` - enables Modules TS support.
* `/module:reference` - specifies a interface file to consume.

# References

 * [https://blogs.msdn.microsoft.com/vcblog/2015/12/03/c-modules-in-vs-2015-update-1/]()
 * [https://blogs.msdn.microsoft.com/vcblog/2017/05/05/cpp-modules-in-visual-studio-2017/]()