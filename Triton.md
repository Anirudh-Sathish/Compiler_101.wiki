#### Things to remember
1. Download and follow the procedure from triton repository
2. Use a virtual env
3. Try to have a python version higher than 3.8
4. The triton-cpu repository, lets you run things on the cpu backend
5. If you create new folder for your passes make sure to register them in your register Dialects
6. For faster builds you can use MAKE_JOBS = $num.
7. [My fork of Triton CPU](https://github.com/Anirudh-Sathish/triton-cpu-anirudh?tab=readme-ov-file)
8. The build command : `MAKE_JOBS=12 DEBUG=1 LLVM_INCLUDE_DIRS=$LLVM_BUILD_DIR/include   LLVM_LIBRARY_DIR=$LLVM_BUILD_DIR/lib   LLVM_SYSPATH=$LLVM_BUILD_DIR   pip install -e python
`
