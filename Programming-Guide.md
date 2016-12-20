    <script src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML" type="text/javascript">
    </script>
    <script type="text/javascript">
      init_mathjax = function() {
        if (window.MathJax) {
          // MathJax loaded
          MathJax.Hub.Config({
            TeX: {
              equationNumbers: {
                autoNumber: "AMS",
                useLabelIds: true
              }
            },
            tex2jax: {
              inlineMath: [ ['$','$'], ["\\(","\\)"] ],
              displayMath: [ ['$$','$$'], ["\\[","\\]"] ],
              processEscapes: true,
              processEnvironments: true
            },
            displayAlign: 'center',
            "HTML-CSS": {
              styles: {'.MathJax_Display': {"margin": 0}},
              linebreaks: { automatic: true }
            }
          });
          MathJax.Hub.Queue(["Typeset", MathJax.Hub]);
        }
      }
      init_mathjax();
    </script>
<p>Recall</p>
\begin{align*}
L_{hinge}(\hat{\mathbf{y}}, \mathbf{y}) = \max\{0, 1 - (\hat{\mathbf{y}}_c - \hat{\mathbf{y}}_{c'})\}
\end{align*}<p>,</p>
<p>where $c' = \mathrm{argmax}_{i \in \mathcal{C} - \{c\}} \hat{y}_i$</p>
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
where the `Double` means the numeric type of the elements in the tensor, which can also be declared as `Float`. To date, only double and float numeric type are supported.
 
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

You may find that after the fill method was called, the contents of the tensor has been changed rather than returning a new tensor. There are also many other constructors to create tensors, for more details, please refer to [Tensor Page]().

The input of a module typically is `Tensor`, but sometimes it can be `Table` of `Tensor`. Table is a data structure widely used in BigDL, defined in `package com.intel.analytics.bigdl.utils`. It contains key-value pairs. If the key is omitted, the default key will be the index of the elements. For the detailed methods of Table, please refer to [Table Documentation](). There is a syntax sugar to create a `Table` with `T()` constructor. 

For instance, you can create a table containing embedded float tensors like following:

```scala
scala> import com.intel.analytics.bigdl.utils.T
import com.intel.analytics.bigdl.utils.T

scala> T(Tensor[Float](2,2), Tensor[Float](2,2))
res2: com.intel.analytics.bigdl.utils.Table =
 {
        2: 0.0  0.0
           0.0  0.0
           [com.intel.analytics.bigdl.tensor.DenseTensor of size 2x2]
        1: 0.0  0.0
           0.0  0.0
           [com.intel.analytics.bigdl.tensor.DenseTensor of size 2x2]
 }

```

Tensor as the main data structure in our neural network graph, it has many operations. If your development need to use some more tensor operations you do not know please refer to [Tensor Page]() 

## NN
NN is the abbreviation of neural networks, which is the most important concept in BigDL. It consists of two main parts, one is `Module` and the other one is `Criterion`. Modules can be used to created as the layer of the neural networks, and the criterion as the objective function to evaluate the networks. They are in the `com.intel.analytics.bigdl.nn` package. A simple example is given here.

First, we can create a linear module like following:
```scala
scala> import com.intel.analytics.bigdl.nn._
import com.intel.analytics.bigdl.nn._

scala> Linear[Double](2,2)
res3: com.intel.analytics.bigdl.nn.Linear[Double] = nn.Linear(2 -> 2)
```
If you see some warnings, you may need to set the environment variable introduced in [environment setting section](https://github.com/intel-analytics/BigDL/wiki/Build-Page#setting-environment-variables)


For more detailed modules and criterion, please look at the [NN page]()

## DataSet
[DataSet Page]()

## Optimizer
[Optimizer Page]()