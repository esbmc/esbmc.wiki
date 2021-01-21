This page contains information about a simplified building process for ESBMC on Linux. We consider that the user has the ubuntu-20.04 OS. 

1) You can get the latest version using the following __git__ command: 

`git clone https://github.com/esbmc/esbmc`

2) In order to install dependencies, the user needs to run the following command: 

`sudo apt-get update && sudo apt-get install gperf libgmp-dev cmake bison flex gcc-multilib linux-libc-dev libboost-all-dev ninja-build python3-setuptools libtinfo-dev build-essential`

3) The user should download Clang 11 as follows:

`wget https://github.com/llvm/llvm-project/releases/download/llvmorg-11.0.0/clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04.tar.xz --no-check-certificate` 

and then extract it one level up of the `esbmc` directory as 

`tar xf clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04.tar.xz && mv clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04 clang`

**Note that you should visualize `esbmc` and `clang` directories when you type `ls`.**

4) Install the SMT solver Boolector as 

`git clone https://github.com/boolector/boolector && cd boolector && git reset --hard 3.2.0 && ./contrib/setup-lingeling.sh && ./contrib/setup-btor2tools.sh && ./configure.sh --prefix $PWD/../boolector-release && cd build && make -j9 && make install`

**Note that you should visualize `esbmc`, `clang`, `boolector`, and `boolector-release` directories when you type `ls`.**

5) Go to the ESBMC directory (using `cd esbmc`) and configure CMake using the following command: 

`mkdir build && cd build && cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -GNinja -DClang_DIR=$PWD/../../clang -DLLVM_DIR=$PWD/../../clang -DBUILD_STATIC=On -DBoolector_DIR=$PWD/../../boolector-release -DCMAKE_INSTALL_PREFIX:PATH=$PWD/../../release`

6) Finally, we can trigger the build process, by using the following command from the `build` directory: 

`cmake --build . && ninja install`

Once it is finished, ESBMC should be available in the `release` folder.
