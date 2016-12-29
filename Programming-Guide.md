## Overview
Before starting the programming guide, you may have checked out the [Getting Started Page](https://github.com/intel-analytics/BigDL/wiki/Getting-Started) and the [Tutorial page](https://github.com/intel-analytics/BigDL/wiki/Tutorial). This section will introduce the BigDL concepts and APIs for building deep learning applications on Spark.
* [Tensor](#tensor)
* Module
* Criterion
* DataSet
  * MiniBatch
* Optimizer
* Validator

##Tensor
Modeled after the [Tensor](https://github.com/torch/torch7/blob/master/doc/tensor.md) class in [Torch](http://torch.ch/), the ```Tensor``` [package](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/tensor) (written in Scala and leveraging [Intel MKL](https://software.intel.com/en-us/intel-mkl)) in BigDL provides numeric computing support for the deep learning applications.

A ```Tensor``` is essentially a multi-dimensional array of numeric types (e.g., ```Int```, ```Float```, ```Double```, etc.); you may check it out in the interactive Scala shell (by typing ```scala -cp bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar```), for instance:
```scala
scala> val tensor = Tensor[Double](2, 3)
tensor: com.intel.analytics.bigdl.tensor.Tensor[Double] =
0.0     0.0     0.0
0.0     0.0     0.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x3]
```