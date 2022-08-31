Operational models play an important role in both C and C++ verification. This page aims to help the developers to understand the build and usage of C Operational models.

# Build process: 
![c2goto drawio](https://user-images.githubusercontent.com/32592800/187096399-233971b6-ed34-4c5f-8f62-9bc6d751831b.png)

[WIP]: 
**Q: Why do we use array representation? **

# Adding C operational models: 
[WIP]:
**Q: Explain how C operational models are added to the context? (see relevant code snippets below)**

https://github.com/esbmc/esbmc/blob/74b1ce7cd6ecca91a2012f105f821a50f3130303/src/c2goto/cprover_library.cpp#L127-L130

https://github.com/esbmc/esbmc/blob/74b1ce7cd6ecca91a2012f105f821a50f3130303/src/clang-c-frontend/clang_c_language.cpp#L278-L282

[WIP]:
**Q: Use an example to explain how C operational models helps us to verify a program? (`strlen` example: regression/cbmc/01_cbmc_String_Abstraction3/main.c)**