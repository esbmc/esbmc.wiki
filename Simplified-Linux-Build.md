This page contains information about a simplified building process for ESBMC on Linux. We consider that the user has the ubuntu-20.04 OS. 

1) ESBMC source code is publicly available in [Github](https://github.com/esbmc/esbmc). You can get the latest version using the following __git__ command: `git clone https://github.com/esbmc/esbmc`.

2) In order to install dependencies, the user needs to run the following command: `sudo apt-get update && sudo apt-get install gperf libgmp-dev cmake bison flex gcc-multilib linux-libc-dev libboost-all-dev ninja-build python3-setuptools libtinfo-dev`

3) The user should download Clang 11 from `https://github.com/llvm/llvm-project/releases/download/llvmorg-11.0.0/clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04.tar.xz` and then extract it as `tar xf clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04.tar.xz && mv clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04 clang`

4) Install the SMT solver Boolector as `git clone https://github.com/boolector/boolector && cd boolector && git reset --hard 3.2.0 && ./contrib/setup-lingeling.sh && ./contrib/setup-btor2tools.sh && ./configure.sh --prefix $PWD/../boolector-release && cd build && make -j9 && make install`

5) Obtain the current folder and files using: `pwd && ls`

6) Go to the ESBMC directory and configure CMake using the following command: `mkdir build && cd build && cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -GNinja -DClang_DIR=$PWD/../clang -DLLVM_DIR=$PWD/../clang -DBUILD_STATIC=On -DBoolector_DIR=$PWD/../boolector-release -DZ3_DIR=$PWD/../z3`

7) Build ESBMC as follows: `cd esbmc && mkdir build && cd build && cmake .. -GNinja -DBUILD_TESTING=On -DENABLE_REGRESSION=On -DClang_DIR=$PWD/../../clang11 -DLLVM_DIR=$PWD/../../clang11 -DBUILD_STATIC=On -DBoolector_DIR=$PWD/../../boolector-release -DGMP_DIR=$PWD/../../gmp -DCMAKE_INSTALL_PREFIX:PATH=$PWD/../../release`

8) Finally, we can trigger the build process, by using the following command: `cmake --build . && ninja install`

Once it is finished, ESBMC should be available in the `release` folder.
