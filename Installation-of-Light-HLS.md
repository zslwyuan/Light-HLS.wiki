
## [Installation of Light-HLS](https://github.com/zslwyuan/Light-HLS#installation-of-light-hls)

1. Install LLVM-9.0.0 or LLVM-11.0.0: 

    (1) Download LLVM-1 (or LLVM-11 by git clone https://github.com/llvm/llvm-project.git), 

`
git clone -b master https://github.com/llvm/llvm-project.git
git checkout 1ab092b75859137c48d279a137fe5dce61a925b6
`

    (2) generate build configuration

`
cmake -G "Unix Makefiles" -DLLVM_ENABLE_PROJECTS="clang;lldb;compiler-rt;lld;polly;debuginfo-tests" ../LLVM_src/llvm/
`

    (3) build LLVM


`
make -j8
`


    (4) and install it. 


`
sudo make install
`



    (5) If you have problems in building the LLVM package or applying the patch, we provide **[a source code repository of LLVM-9](https://github.com/zslwyuan/LLVM-9-for-Light-HLS)** with the patch applied. [A bash shell script](https://github.com/zslwyuan/LLVM-9-for-Light-HLS/tree/master/LLVM_build) in that repo can help you to build the LLVM properly. 

2. In the directory **[Tests](https://github.com/zslwyuan/Light-HLS/tree/master/Tests)**, a series of experiments are conducted during development. The standard Light-HLS is implemented in **[Light_HLS_Top](https://github.com/zslwyuan/Light-HLS/tree/master/Tests/Light_HLS_Top)**

3. In the directory **[Light_HLS_Top](https://github.com/zslwyuan/Light-HLS/tree/master/Tests/Light_HLS_Top)**, a bash script **[Build.sh](https://github.com/zslwyuan/Light-HLS/blob/master/Tests/Light_HLS_Top/Build.sh)** will help to build the project.

4. You can find the built Light-HLS in the directory "build", in which you can test it with the following command:

            ./Light_HLS_Top ../../../App/conv/conv.cc convs ../config_conv.txt DEBUG
   
 