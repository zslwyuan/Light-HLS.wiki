### 3. Front-End Passes just before Back-End Analysis

**A. For the Loops:**

Since during HLS, Light-HLS needs to map the configuration of loops to the IR code, such as pipeline II and unroll factor, for scheduling. Therefore, Light-HLS uses a Pass [to extract related information from the debug metadata](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_IR2SourceCode).

**B. For the Arrays:**

For array partitioning, some accesses might fail to be mapped to certain partition during compilation. Therefore, Light-HLS need to [insert MUX for them](https://github.com/zslwyuan/Light-HLS/tree/master/Implementations/HI_MuxInsertionArrayPartition) to support runtime selection and introduce MUX delay in scheduling. Moreover, sometimes, the partition selection requires remainder calculation which will lead to extra delay, considered by Light-HLS in scheduling part.