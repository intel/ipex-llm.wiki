##Overview
Before starting the programming guide, you may have checked out the [Getting Started Page](https://github.com/intel-analytics/BigDL/wiki/Getting-Started) and the [Tutorial page](https://github.com/intel-analytics/BigDL/wiki/Tutorial). This section will introduce the BigDL concepts and APIs for building deep learning applications on Spark.
* [Tensor](#tensor)
* [Table](#table)
* [Module](#module)
  * [Create modules](#create-modules)
  * [Construct complex networks](#construct-complex-networks)
  * [Build neural network models](#build-neural-network-models)
* [Criterion](#criterion)
* Transformer(WIP)
* Sample / MiniBatch(WIP)
* Engine(#engine)
* Optimizer(WIP)
* Validator(WIP)
* Spark MLPipeline(WIP)
* Model Persist(WIP)
* Load Caffe / Torch Model(WIP)
* [Logging](#logging)

##Tensor
Modeled after the [Tensor](https://github.com/torch/torch7/blob/master/doc/tensor.md) class in [Torch](http://torch.ch/), the ```Tensor``` [package](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/tensor) (written in Scala and leveraging [Intel MKL](https://software.intel.com/en-us/intel-mkl)) in BigDL provides numeric computing support for the deep learning applications (e.g., the input, output, weight, bias and gradient of the neural networks).

A ```Tensor``` is essentially a multi-dimensional array of numeric types (e.g., ```Int```, ```Float```, ```Double```, etc.); you may check it out in the interactive Scala shell (by typing ```scala -cp bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar```), for instance:
```scala
scala> import com.intel.analytics.bigdl.tensor.Tensor
import com.intel.analytics.bigdl.tensor.Tensor

scala> val tensor = Tensor[Float](2, 3)
tensor: com.intel.analytics.bigdl.tensor.Tensor[Float] =
0.0     0.0     0.0
0.0     0.0     0.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x3]
```

##Table
Modeled after the [Table](https://github.com/torch/nn/blob/master/doc/table.md) class in [Torch](http://torch.ch/), the ```Table``` class (defined in package ```com.intel.analytics.bigdl.utils```) is widely used in BigDL (e.g., a ```Table``` of ```Tensor``` can be used as the input or output of neural networks). In essence, a ```Table``` can be considered as a key-value map, and there is also a syntax sugar to create a ```Table``` using ```T()``` in BigDL.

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

##Module
Modeled after the [nn](https://github.com/torch/nn) package in [Torch](http://torch.ch/), the ```Module``` class in BigDL represents individual layers of the neural network (such as ```ReLU```, ```Linear```, ```SpatialConvolution```, ```Sequential```, etc.).

###Create modules
For instance, we can create a ```Linear``` module as follows:
```scala
scala> import com.intel.analytics.bigdl.numeric.NumericFloat // import global float tensor numeric type
import com.intel.analytics.bigdl.numeric.NumericFloat

scala> import com.intel.analytics.bigdl.nn._
import com.intel.analytics.bigdl.nn._

scala> val f = Linear(3,4) // create the module
mlp: com.intel.analytics.bigdl.nn.Linear[Float] = nn.Linear(3 -> 4)

// let's see what f's parameters were initialized to. ('nn' always inits to something reasonable)
scala> f.weight
res5: com.intel.analytics.bigdl.tensor.Tensor[Float] =
-0.008662592    0.543819        -0.028795477
-0.30469555     -0.3909278      -0.10871882
0.114964925     0.1411745       0.35646403
-0.16590376     -0.19962183     -0.18782845
[com.intel.analytics.bigdl.tensor.DenseTensor of size 4x3]
```

###Construct complex networks
We can use the ```Container``` module (e.g., ```Sequential```, ```Concat```, ```ConcatTable```, etc.) to combine individual models to build complex networks, for instance
```scala
scala> val g = Sum()
g: com.intel.analytics.bigdl.nn.Sum[Float] = nn.Sum

scala> val mlp = Sequential().add(f).add(g)
mlp: com.intel.analytics.bigdl.nn.Sequential[Float] =
nn.Sequential {
  [input -> (1) -> (2) -> output]
  (1): nn.Linear(3 -> 4)
  (2): nn.Sum
}
```

###Build neural network models
We can create neural network models, e.g., [LeNet-5](http://yann.lecun.com/exdb/lenet/), using different ```Module``` as follows:

```scala
import com.intel.analytics.bigdl._
import com.intel.analytics.bigdl.numeric.NumericFloat
import com.intel.analytics.bigdl.nn._

object LeNet5 {
  def apply(classNum: Int): Module[Float] = {
    val model = Sequential()
    model.add(Reshape(Array(1, 28, 28)))
      .add(SpatialConvolution(1, 6, 5, 5))
      .add(Tanh())
      .add(SpatialMaxPooling(2, 2, 2, 2))
      .add(Tanh())
      .add(SpatialConvolution(6, 12, 5, 5))
      .add(SpatialMaxPooling(2, 2, 2, 2))
      .add(Reshape(Array(12 * 4 * 4)))
      .add(Linear(12 * 4 * 4, 100))
      .add(Tanh())
      .add(Linear(100, classNum))
      .add(LogSoftMax())
  }
}
```

##Criterion
Modeled after the [Criterion](https://github.com/torch/nn/blob/master/doc/criterion.md) class in [Torch](http://torch.ch/), the ```Criterion``` class in BigDL will compute loss and gradient (given prediction and target).
```scala
scala> val mse = MSECriterion() // mean square error lost, usually used for regression loss
mse: com.intel.analytics.bigdl.nn.MSECriterion[Float] = com.intel.analytics.bigdl.nn.MSECriterion@0

scala> val target = Tensor(3).rand() // create a target tensor randomly
target: com.intel.analytics.bigdl.tensor.Tensor[Float] =
0.33631626
0.2535103
0.94784033
[com.intel.analytics.bigdl.tensor.DenseTensor$mcF$sp of size 3]

scala> val prediction = Tensor(3).rand() // create a predicted tensor randomly
prediction: com.intel.analytics.bigdl.tensor.Tensor[Float] =
0.91918194
0.6019384
0.38315287
[com.intel.analytics.bigdl.tensor.DenseTensor$mcF$sp of size 3]

scala> mse.forward(prediction, target) // use mse to get the loss, returns 1/n sum_i (yhat_i - t_i)^2
res11: Float = 0.2600022

```

##Engine
Engine will initialize executor environment variables and spark properties appropriately, to get a good performance for your deep learning application on spark cluster. BigDL leverage Intel MKL kernels, and some special env variable need to be set in executors for a better performance; in training process, BigDL prefer to one task per executor, and it has its own multi-thread engine, some parameter(e.g. executor cores number) need be passed in and some spark properties need be set correctly.

**How to do it in your code?**

It is based on how you run your program, generally there are three cases:

* Submitted by `spark-submit`(RECOMMENDED).

Create `SparkContext` and `SparkConf` like this
```scala
val conf = Engine.init.get
val sc = new SparkContext(conf)
```

Submit your job with executor and cores information like this
```bash
spark-submit --master local[n] ...

spark-submit --master local[*] ...

spark-submit --master spark://xxx:xxx --total-executor-cores M --executor-cores C ...

spark-submit --master yarn --num-executors N --executor-cores C ...
```

* In `spark-shell`, `pyspark` and `notebook`

Invoke this at the beginning of your code
```scala
val conf = Engine.init
```
Start your spark-shell or pyspark with executor and cores information like case 1 and extra options. Don't forget to replace `executor_core_number` and `executor_number`
```bash
spark-shell ...
    --conf spark.executorEnv.DL_ENGINE_TYPE=mklblas
    --conf spark.executorEnv.MKL_DISABLE_FAST_MM=1
    --conf spark.executorEnv.KMP_BLOCKTIME=0
    --conf spark.executorEnv.OMP_WAIT_POLICY=passive
    --conf spark.executorEnv.OMP_NUM_THREADS=1
    --conf spark.executorEnv.DL_CORE_NUMBER=`executor_core_number`
    --conf spark.executorEnv.DL_NODE_NUMBER=`executor_number`
    --conf spark.executorEnv.ON_SPARK=true
    --conf spark.shuffle.reduceLocality.enabled=false
    --conf spark.shuffle.blockTransferService=nio
    --conf spark.scheduler.minRegisteredResourcesRatio=1.0
    ...
```
* Directly start a spark session in code

Create a `SparkConf` like this
```scala
val conf = Engine.init(executor_number, executor_core_number, onSpark = true).get
val sc = new SparkContext(conf)
```

##Logging
In the training, BigDL provide a straight forward logging like this. You can see epoch/iteration/loss/throughput directly from the log.
```
2017-01-10 10:03:55 INFO  DistriOptimizer$:241 - [Epoch 1 0/5000][Iteration 1][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:03:58 INFO  DistriOptimizer$:241 - [Epoch 1 512/5000][Iteration 2][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:04:00 INFO  DistriOptimizer$:241 - [Epoch 1 1024/5000][Iteration 3][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:04:03 INFO  DistriOptimizer$:241 - [Epoch 1 1536/5000][Iteration 4][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:04:05 INFO  DistriOptimizer$:241 - [Epoch 1 2048/5000][Iteration 5][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
```
The DistriOptimizer log level is INFO. On spark, we suggest that set log level like this
```scala
Logger.getLogger("org").setLevel(Level.ERROR)
Logger.getLogger("akka").setLevel(Level.ERROR)
Logger.getLogger("breeze").setLevel(Level.ERROR)
Logger.getLogger("com.intel.analytics.bigdl.optim").setLevel(Level.INFO)
```