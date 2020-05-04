# 2020-05-04

* Windows builds were failing on agent2, with a sccache timout. The other agents are doing fine so far.
  * I've seen that before and wasn't able to reproduce it.
  * Hypothesis 1: If the sccache on disk cache is getting too big, it takes too long to start a new sccache process.
    * On disk cache sizes:
      * agent1: 55k files, 3.0 GB
      * agent2: 62k files, 3.9 GB
* One Linux agent ran out of disk space, created issue [174](https://github.com/google/llvm-premerge-checks/issues/174) for this.