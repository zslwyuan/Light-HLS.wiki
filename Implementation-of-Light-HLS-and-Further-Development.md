### The Overview of Light-HLS Implementation

As shown in **[Light_HLS_Top.cc](https://github.com/zslwyuan/Light-HLS/blob/master/Tests/Light_HLS_Top/Light_HLS_Top.cc)**, the procedure of Light-HLS contains mainly four steps:

1. [Clang part for Front-End Processing](https://github.com/zslwyuan/Light-HLS/wiki/Implementation-of-Light-HLS-and-Further-Development#1-clang-part-for-front-end-processing): 

         extract the information of arrays in the source code   
         set labels for each loop in the source code   

2. [Front-End Passes for FPGA-Oriented Optimizations and Transformation](https://github.com/zslwyuan/Light-HLS/wiki/Implementation-of-Light-HLS-and-Further-Development#2-front-end-passes-for-fpga-oriented-optimizations-and-transformation):     

         
         Function Level: Function Instantiation     
         Loop Level: Loop Extraction / Loop Simplification / Index Variable Simplify / Loop Stregnth Reducation / Loop Unrolling                               
         General Instruction Level:  Duplicated Instruction Removal / Multiplication Optimization / Reduction Optimization / Instruction Hoisting / Bitwidth Reduction / etc..      
         Memory Access Level:  GEPLowering / Redundant Access Removal


3. [Front-End Passes just before Back-End Analysis](https://github.com/zslwyuan/Light-HLS/wiki/Implementation-of-Light-HLS-and-Further-Development#3-front-end-passes-just-before-back-end-analysis):

         map the IR loops to the loop labels in the source code for the configurations of loops. 
         mainly account for inserting MUX for the accesses to array partitions.   

4. [Backend-end Pass](https://github.com/zslwyuan/Light-HLS/wiki/Implementation-of-Light-HLS-and-Further-Development#4-backend-end-pass)

         for scheduling and binding       
         After running this Pass, the information will be stored in
         The public variables of the Pass pointer.                 
         such as function latencies, loop tripcounts and etc.  

### 1. Clang part for Front-End Processing

**A. For Arrays**

In this part, we need to extract the information of arrays in the source code, which might be lost in the IR code after the Clang processing. For example, if declared in the interface of functions, the information of the arrays' first dimension might be removed in the IR code. This may lead to the situation that we cannot apply the partitioning to specific dimensions properly. In the processing at Clang level, we can [extract such informantion from the Abstract Syntax Tree (AST) with HI_FunctionInterfaceInfo](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_FunctionInterfaceInfo).

**B. For Loops**

From another perspective, the loops in IR codes are named according to LLVM rules, which might not be easy to map them to the original source code. Therefore, we need to [set label for each loop with Hi_LoopLabeler](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_LoopLabeler), so designers can easier specify the loops for configurations.
    
*WARNING: Currently, Light-HLS cannot process the type of struct/class in C/C++. We are working on them!*

### 2. Front-End Passes for FPGA-Oriented Optimizations and Transformation

In this part, Light-HLS will transform the IR code according to the FPGA characteristics for optimization. 

**A. Function Level:** 

(A.1) Function Instantiation: In C/C++ source code, a function might be reused to process different data. For CPU, the function can be consistent for different data source during compilation. However, for FPGA, if the function processes data with different structures, e.g. they are partitioned with different factors, [the function needs to be instantiated by Light-HLS for different data](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_FunctionInstantiation), for different analysis and optimizations.

**B. Loop Level:**

(B.1) Loop Extraction: This is an optimization for loop level optimization. In HLS, the functions processing independent objects can be run concurrently. Therefore, extracting the loops into functions can help to raise the parallelism among loops. In LLVM-9.0.0, [LoopExtractor Pass](https://llvm.org/doxygen/LoopExtractor_8cpp.html) has been implemented.

(B.2) Loop Simplification / Index Variable Simplify: For further analysis of loops, e.g. tripcount evaluation and header/exit detection, Light-HLS needs to canonicalize natural loops. [What is canpnical loops?](https://en.wikipedia.org/wiki/Normalized_loop) *WARNING: Currently, Light-HLS cannot process non-canpnical loop, for which we are dealing with.*

(B.3) Loop Strength Reduction (LSR): In the loops, there could be some expressions involving the index variables of the loops. Loop strength reduction will try to transform those operations into more efficient operations, e.g. from multiplication to addition, (A = i*30  =>  A = A + 30 (i is a index of loop)). LLVM provides [LSR Pass](https://llvm.org/doxygen/LoopStrengthReduce_8cpp.html) but [some multiplications, used in address calculation, may stay after loop strength reduction, if the target machine has scaled index addressing mode.](http://lists.llvm.org/pipermail/llvm-dev/2019-April/131826.html) However, FPGA is not one of the target machine of official LLVM. In order to enforce the LSR for HLS, Light-HLS includes [its own LSR Pass](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_AggressiveLSR_MUL).

(B.4) Loop Unrolling: Unrolling a loop could be benificial to FPGA parallelism, since after unrolling, those independent instructions can be executed concurrently. LLVM provides [Loop Unrolling Pass](https://llvm.org/doxygen/LoopUnroll_8cpp.html) which targets at CPU-like devices and unrolls loops according to specific criterias. However, for FPGA, we want to enforce loop unrolling for some loops and therefore, referring to the LLVM Pass, Light-HLS provides [a loop unroller](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_LoopUnroll) which will unroll loop according to the configuration file, which specifies the unrolling factor and the label of the loops should be unrolled.

**C. General Instruction Level:**

(C.1) Duplicated Instruction Removal: Duplicated instructions are those instructions with the same opcode and the same operands in the IR code. This kind of situations may usually occur after loop unrolling and GER lowering, since there could be the similar instructions in different iterations or the calculation of different addresses. Light-HLS will [remove those duplicated ones to reduce the cost for FPGA implementation](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_HLSDuplicateInstRm).

(C.2) Multiplication Optimization: A series of multiplication operations (reduction) can be [transformed into a multiplier tree]((https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_MulOrderOpt)) or [just ordered them to postpone the accesses](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_LoadALAP/HI_LoadALAP.cc) to reduce computation latency. Moreover, some multiplication with constant can be [transformed into shift operation](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_Mul2Shl) to reduce overhead.

(C.3) Addition Optimization: A series of addition operations (reduction) can be [ordered them to postpone the accesses](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_LoadALAP/HI_LoadALAP.cc).

(C.4) Instruction Hoisting: There could be instructions in branches: some of them are actually independent with the branch PHI operations or some of them are shared among branches. For these situations, [the instructions might be hoisted from the branches to their dominant nodes](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_IntstructionMoveBackward), so the instructions could be executed in advance or in parallel with other previous operations, to lower the latency.

(C.5) Bitwidth Optimization: On FPGA, the arbitrary precision integers are supported and the overhead of the operations are sensitive to the bitwidth of the operations. Therefore, [bitwidth optimization is important for FPGA HLS, which is implemented by Light-HLS](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_VarWidthReduce).

**D. Memory Access Level:**

(D.1) GEPLowering: GEP is an operation in LLVM to get the element pointer for the accesses to arrays. An array could have multiple dimensions and GEP helps to map the accesses to array to the exact memory address. However, the on-chip memory of FPGA are mainly BRAMs, which are actually "single-dimension". In order to ensure that the instructions can get data from BRAMs, Light-HLS lowers the GEP to those exact operations of address calculation. For example, for the access B\[i\]\[j\] to the array B\[70\]\[20\], Light-HLS will [transform the GEP operation into the multiplication and addition](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_SeparateConstOffsetFromGEP), e.g. i*20+j.

(D.2) Redundant Access Removal: There could be many redundant memory accesses in IR code, especially after loop unrolling. Here, [Light-HLS removes those some of accesses](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_RemoveRedundantAccess), assuming that FPGA is the only one device processing those data. 

### 3. Front-End Passes just before Back-End Analysis

**A. For the Loops:**

Since during HLS, Light-HLS needs to map the configuration of loops to the IR code, such as pipeline II and unroll factor, for scheduling. Therefore, Light-HLS uses a Pass [to extract related information from the debug metadata](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_IR2SourceCode).

**B. For the Arrays:**

For array partitioning, some accesses might fail to be mapped to certain partition during compilation. Therefore, Light-HLS need to [insert MUX for them](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_MuxInsertionArrayPartition) to support runtime selection and introduce MUX delay in scheduling. Moreover, sometimes, the partition selection requires remainder calculation which will lead to extra delay, considered by Light-HLS in scheduling part.

### 4. Backend-end Pass

**A. [Scheduling](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_WithDirectiveTimingResourceEvaluation):** 

During scheduling, Light-HLS map the instructions to exact cycle in the runtime so they can be controlled by the FSM in FPGA implementation. The scheduling is processed at different levels, including [functions](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_FunctionEvaluation.cc), [loops](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_LoopEvaluation.cc), [basic blocks](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_BlockEvaluation.cc) and [individual instructions](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_InstructionEvaluation.cc). [Loop pipelining](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_LoopEvaluation.cc#L627-L772), [dataflow](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_FunctionEvaluation.cc#L376-L591)  and [instruction chaining](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_InstructionEvaluation.cc#L321-L339) are considered during scheduling. Those partitioned arrays will be [properly scheduled accesses to them](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_BramInfo.cc#L257-L605) without visible partitioning transformation in LLVM IR code.  Moreover, sometimes, the partition selection requires remainder calculation which will lead to extra delay. Light-HLS will [detect which MUX will need remainder calculation and consider that during scheduling](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_InstructionEvaluation.cc#L249-L277).

**B. [Binding](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_WithDirectiveTimingResourceEvaluation):**

Each operation is realized on FPGA with certain resource. Light-HLS can help designers [collect the information of each type of operation from VivadoHLS](https://github.com/zslwyuan/Light-HLS/tree/master/HLS_Lib_Generator). Then, during resource binding, [Light-HLS will map the operation to specific resource cost, according to the requirement of timing and the type and bitwidth of operands](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_InstructionEvaluation.cc#L553-L834). In the binding, [resource reuse](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_BlockEvaluation.cc#L584-L750), [buffers for dataflow](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_FunctionEvaluation.cc#L376-L591) and [operation chaining](https://github.com/zslwyuan/Light-HLS/blob/master/Implementations/HI_WithDirectiveTimingResourceEvaluation/HI_WithDirectiveTimingResourceEvaluation_InstructionEvaluation.cc#L321-L339) are considered.



***


