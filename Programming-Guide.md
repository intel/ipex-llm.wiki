## Overview
Before starting the programming guide, you may have checked out the [Getting Started Page](https://github.com/intel-analytics/BigDL/wiki/Getting-Started) and the [Tutorial page](https://github.com/intel-analytics/BigDL/wiki/Tutorial). This section will introduce the BigDL concepts and APIs for building deep learning applications on Spark.
* [Tensor](#tensor)
* Module
* Criterion
* DataSet
* Optimizer
* Validator

##Tensor
Modeled after the [Tensor](https://github.com/torch/torch7/blob/master/doc/tensor.md) class in [Torch](http://torch.ch/), the ```Tensor``` [package](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/tensor) (written in Scala and leveraging [Intel MKL](https://software.intel.com/en-us/intel-mkl)) in BigDL provides numeric computing support. 

A ```Tensor``` is essentially a multi-dimensional array of numeric types (e.g., ```Int```, ```Float```, ```Double```, etc.).