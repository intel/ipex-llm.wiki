Programming Guide
===
## Overview
Before starting the programming guide, you may have finished the [Getting Started](https://github.com/intel-analytics/BigDL/wiki/Getting-Started). This section will introduce some usage of the main packages of BigDL. To construct pipeline to train a neural network, we need several components. At beginning the data need to be loaded and go through some pre-processing steps locally or in distributed mode by Spark. The classes in [dataset](#dataset) package would take these functions. And the data flows in the neural network are saved as a format of tensors or tables of [tensors](#tensor). Neural Networks can be created by a sequence or graph of modules in the [nn](#nn) package including many useful modules(layers) and criterion(cost functions). In terms of optimization, [optimizers](#optimizer) in optim package can be used to train the neural networks with different optimization algorithms. In this page, we introduce the usage of these main components, and at last a simple example will be given.

## Tensor
`Tensor` is the main data structure storing the data and flows forward and backward through the networks. If you want to use tensors, you need add code `import com.intel.analytics.bigdl.tensor.Tensor` first. 
Next let's go through some simple usage of tensors on interactive console by typing `scala -cp bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar`. 

```scala
scala> import com.intel.analytics.bigdl.tensor.Tensor
import com.intel.analytics.bigdl.tensor.Tensor
```

You can create a tensor with given dimension sizes. For example, if you want to create a two-dimensional tensor with size 2 and 3 respectively, you can program like following:

```scala
scala> val tensor = Tensor[Double](2, 3)
tensor: com.intel.analytics.bigdl.tensor.Tensor[Double] =
0.0     0.0     0.0
0.0     0.0     0.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x3]
```

You can fill the tensor with specific contents, such as fill all elements to 1

```scala
scala> tensor.fill(1)
res1: com.intel.analytics.bigdl.tensor.Tensor[Double] =
1.0     1.0     1.0
1.0     1.0     1.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x3]

scala> tensor
res2: com.intel.analytics.bigdl.tensor.Tensor[Double] =
1.0     1.0     1.0
1.0     1.0     1.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x3]
```

You may find that after the fill method was called, the contents of the tensor has been changed rather than return a new tensor.




The input of a module typically is `Tensor`, but sometimes it can be `Table` of `Tensor`. Table is a data structure widely used in BigDL. It contains key-value pairs. For the detailed methods of Table, please refer to [Table Documentation]().


Tensor as the main data structure in our neural network graph, it has many operations. If your development need to use some more tensor operations you do not know please refer to [Tensor Page]() 

## NN
[NN page]()

## DataSet
[DataSet Page]()

## Optimizer
[Optimizer Page]()