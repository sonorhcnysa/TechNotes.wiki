Order of attributes relative to other components of method declaration
```
    template <...>
    requires (...)
    [[nodiscard]]   // attributes
    static | inline | virtual | extern | explicit | constexpr | consteval | friend
    return_type
    f();
```
## msvc
`me:`\
Can I direct msvc (Microsoft C/C++ compiler), when it reports an error in a header file, to print the chain of #include files that lead there from the translation unit (.cpp) file?

`claude:`
> Yes — use the `/showIncludes` flag. It prints the full nesting of every #include as the compiler processes them, indented by depth, so when an error fires in a header you can trace the chain back up to the originating .cpp.
```
cl /showIncludes /c foo.cpp
```
> If you only want the chain for a specific failure and don't want to wade through everything, `/P` (preprocess to .i file) is the heavier alternative — the `#line` directives in the preprocessed output also tell you exactly where each region came from.
