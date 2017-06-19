## Java Properties

| Property Name          | Default                                          | Meaning                                                                                              |
| ---------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| bigdl.localMode        | false                                            | Runs without spark.                                                                                  |
| bigdl.coreNumber       | `Runtime.getRuntime().availableProcessors() / 2` | Runs with the number of cores user specified.                                                        |
| bigdl.mklBlockTime     | 0                                                | Uses by mkl library. Sets the time (milliseconds) that a mkl thread should wait before sleeping.     |
| bigdl.mklNumThreads    | 1                                                | Ues by mkl library. How many parallel threads omp will use. Do not suggest to change.                |
| bigdl.mklDisableFastMM | true                                             | Uses by mkl library. Turns off the MKL Memory Allocator if setted to true. Do not suggest to change. |
| bigdl.mklWaitPolicy    | passive                                          | Uses by mkl library. Sets omp wait policy to passive. Do not suggest to change.                      |
