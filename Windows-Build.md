This page contains info on building ESBMC on Windows, for other OS's use the [BUILDING.md](https://github.com/esbmc/esbmc/blob/master/BUILDING.md) document.

# Preliminaries

First you need to Download and configure the dependencies.

- If you downloaded the repository or cloned be sure that all line endings are following LF notation. CRLF will not work.
- [Visual Studio](https://visualstudio.microsoft.com/). When selecting the workload go for the C++ Desktop Development. **Note:**
 If you are installing a non-english version, install the English language pack.
- [Chocolatey](https://chocolatey.org/)
- [vcpkg](https://github.com/microsoft/vcpkg). Follow the instructions and integrate it to your system if you want to use Visual Studio or if you want to use CMake directly get the toolchain command (vcpkg docs).
- [Z3](https://github.com/Z3Prover/z3/releases)
- Prebuilt LLVM 9. You can manually compile it or use [this](https://www.dropbox.com/s/0b6tw7uo5dx5p5h/llvm9d-win.zip?dl=0)
- Boost filesystem dll. You can extract one from vcpkg (after the next step) or use [this](https://www.dropbox.com/s/n6846t9q9wxmzvi/boost-dll.zip?dl=0)

## Installing libraries
 
- `vcpkg.exe install boost-filesystem:x64-Windows boost-date-time:x64-windows boost-test:x64-windows boost-multi-index:x64-windows boost-crc:x64-windows boost-property-tree:x64-windows boost-uuid:x64-windows`
- `chocolatey install winflexbison gnuwin32-coreutils.portable`

# Building

1. Open Visual Studio and import the CMake project.
1. Open CMake configuration window
1. Mark the Configuration type as Release.
1. If you know what you are doing you can select any toolchain you want (reflecting into vcpkg). If you followed the instructions so far, you should use msvc_x64_x64
1. In cmake configuration flags you should add the path to where you downloaded Z3 and LLVM e.g `-DLLVM_DIR=C:\\Deps\\llvm9d -DClang_DIR=C:\\Deps\\llvm9d -DZ3_DIR=C:\\Deps\\z3`
1. You should also add the `-DBOOST_DLL_FILE` to the downloaded file, if you want to use yours, it should be available at `<VCPKG_ROOG>\buildtrees\boost-filesystem\x64-windows-rel\stage\lib` 
1. On vcpkg-target-triples mark as `x64-windows`. If you know what you are doing you should be able to use any triplet you want.

# Linux Build on Windows

By using Windows [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) you can build and install ESBMC as if you were using an `Ubuntu`