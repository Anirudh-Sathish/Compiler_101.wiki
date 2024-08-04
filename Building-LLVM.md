### How to build llvm, mlir and clang

P.S: Assumption is that you have sudo access, if you dont have sudo access you will have to install the binaries

1. Ensure you have gcc, g++ installed( a higher version)
2. Ensure you have cmake installed
3. Ensure you have ninja installed

Now you are ready to start
1. Clone the LLVM MonoRepository (https://llvm.org/docs/GettingStarted.html, link to a started guide)
2. Navigate to llvm-project directory {cd llvm-project}
3. mkidr build install
4. cd build
5. `cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=../install -DCMAKE_BUILD_TYPE="Debug" -DLLVM_TARGETS_TO_BUILD="host" ../llvm -DLLVM_ENABLE_PROJECTS="clang;mlir;llvm" -DCMAKE_CXX_FLAGS=" -ggdb3 -gdwarf-4 " -DLLVM_INCLUDE_EXAMPLES=ON `
6. The above command also builds examples
7. ninja install ( Use -j 1, when you dont have many cores, or else you might have errors in linking process)
8. For faster builds, you can use shared build features: -DBUILD_SHARED_LIBS=On

The command for the same:
`cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=../install -DCMAKE_BUILD_TYPE="Debug" -DLLVM_TARGETS_TO_BUILD="host" ../llvm -DLLVM_ENABLE_PROJECTS="clang;mlir;llvm" -DCMAKE_CXX_FLAGS=" -ggdb3 -gdwarf-4 " -DBUILD_SHARED_LIBS=On
`
