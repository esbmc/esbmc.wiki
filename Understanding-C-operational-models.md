Operational models play an important role in both C and C++ verification. This page aims to help the developers to understand the build and usage of C Operational models.

# Build process: 
![c2goto drawio](https://user-images.githubusercontent.com/32592800/187096399-233971b6-ed34-4c5f-8f62-9bc6d751831b.png)

ESBMC is built in two phases:
1. the `c2goto` binary, it is a compiler from C to GOTO and shares the Clang frontend with `esbmc`
2. the `esbmc` binary, which bundles operational models as binary data; in both formats: pre-compiled by `c2goto` and verbatim sources

The pre-compiled models are bundled in order to speed up verification runs of ESBMC for C/C++ code.
`c2goto` and `esbmc` share the Clang frontend and many utility classes as well as the design in stages `parse()`, `typecheck()` and `final()`.
The latter stage involves linking any operational models to the given translated source files.
Due to the build in two phases, the pre-compiled models are not available for `c2goto`,
so its internal library of operational models is empty.
`c2goto` only bundles the header files of ESBMC's operational models and uses them for compilation of C to GOTO.
`esbmc` on the other hand bundles headers, sources and pre-compiled versions.

**Q: Why do we use array representation?**

The C/C++ language families currently do not have a way to include the binary content of separate files into a translation unit,
see also the rationale provided in [n2499](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2499.pdf) submitted for inclusion to C23.
Commonly used methods are either platform-specific (e.g. by invoking `ld` or `objcopy`) or encode the binary content as an array of bytes (or chars) in a new translation unit. The latter approach is taken by ESBMC's build system via `scripts/flail.py`.

# Adding C operational models: 
The reason for bundling headers in `esbmc` is the same as for `c2goto`: consistency of types defined in these models.
On the other hand the models' source files are bundled, too,
in order for `esbmc` to be able to reason about programs using library functions such as `strlen()` or `pthread_create()`.
For this purpose, `final()` links the operational models to the translations of the given sources:
either a pre-compiled version if the translation parameters match (e.g., `--32 --floatbv`),
or, as a fallback if no matching pre-compiled version has been bundled,
the bundled sources of the operational models are extracted to a temporary directory and translated using the Clang frontend.

[WIP]:
**Q: Explain how C operational models are added to the context? (see relevant code snippets below)**

https://github.com/esbmc/esbmc/blob/74b1ce7cd6ecca91a2012f105f821a50f3130303/src/c2goto/cprover_library.cpp#L127-L130

https://github.com/esbmc/esbmc/blob/74b1ce7cd6ecca91a2012f105f821a50f3130303/src/clang-c-frontend/clang_c_language.cpp#L278-L282

[WIP]:
**Q: Use an example to explain how C operational models helps us to verify a program? (`strlen` example: regression/cbmc/01_cbmc_String_Abstraction3/main.c)**