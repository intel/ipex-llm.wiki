This page shows how to run a BigDL program, including 
* [Interactive Scala Shell](#interactive-scala-shell)
* [Local Java Program (single node)](#local-java-program-single-node)
* [Spark Program (local mode and cluster mode)](#spark-program-local-mode-and-cluster-mode)
* [Known Issues](#known-issues)

## Before running a BigDL program
Before running a BigDL program, we first need to set proper environment variables.

### Setting Environment Variables.
To achieve high performance, BigDL uses Intel MKL and multi-threaded programming; therefore, you need to first set the environment variables by running the provided script in `PATH_To_BigDL`/scripts/bigdl.sh as follows:
```{r, engine='sh'}
$ source PATH_To_BigDL/scripts/bigdl.sh
```
Alternatively, you can also use the `PATH_To_BigDL`/scripts/bigdl.sh script to launch your BigDL program; see the details below.

## Interactive Scala shell
You can quickly experiment with BigDL codes using the interactive Scala shell by running:
```{r, engine='sh'}
$ scala -cp bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar
```
Then you can see something like:
```{r, engine='sh'}
Welcome to Scala 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_91).
Type in expressions for evaluation. Or try :help.

scala> 
```

For instance, to experiment with the ````Tensor```` APIs in BigDL, you may then try:
```scala
scala> import com.intel.analytics.bigdl.tensor.Tensor
import com.intel.analytics.bigdl.tensor.Tensor

scala> Tensor[Double](2,2).fill(1.0)
res9: com.intel.analytics.bigdl.tensor.Tensor[Double] =
1.0     1.0
1.0     1.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x2]
```
For more details on the BigDL APIs, please refer to the [Programming Guide](https://github.com/intel-analytics/BigDL/wiki/Programming-Guide).

## Local Java Program (single node)
You may run the [VGG](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/vgg) as a local Java program running on a single machine as follows:

1. Download the CIFAR-10 data from [here](https://www.cs.toronto.edu/%7Ekriz/cifar.html). Remember to choose the binary version.

2. Use the `bigdl.sh` script to launch the example as a local Java program follows:

```bash
./dist/bin/bigdl.sh -- \
java -cp dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar \
com.intel.analytics.bigdl.models.vgg.Train \
--core physical_core_number \
--node 1 \
--env local \
-f cifar10_folder \
-b batch_size
```

In the above command:

* --core: How many cores of your machine will be used in the training. Note that the core number should be physical core number. If your machine turn on hyper threading, one physical core will map to two OS core.

* --node: Node number. When you run as Java local program, it should be 1.

* --env: It can be local/spark. In this case, it is local

* -f: folder where your put the cifar10 data set

* -b: Batch size. The batch size should be divided by the core number. We suggest one core run 4 samples, which is batch size = core number * 4

## Spark Program (local mode and cluster mode)
Steps to train a vgg model on Cifar10 dataset

1. Download data from [here](https://www.cs.toronto.edu/%7Ekriz/cifar.html). Remember choose the binary version.

2. Use the `bigdl.sh` script to launch the Run this command to start the training.

```bash
./dist/bin/bigdl.sh -- \
spark-submit --class com.intel.analytics.bigdl.models.vgg.Train \
dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies.jar \
--core core_number_per_node \
--node node_number \
--env spark \
-f cifar10_folder/ \
-b batch_size
```

In the above command:

* --core: How many cores of each node will be used in the training. Note that the core number should be physical core number. If your machine turn on hyper threading, one physical core will map to two OS core.

* --node: Node number.

* --env: It can be local/spark. In this case, it is spark

* -f: Where your put the cifar10 data set. Note that this is a local folder. Because cifar10 data set is small(about 120M), we just put it in a local folder and the data will be send from driver to workers.

* -b: Batch size. The batch size should be divided by the total core number. We suggest one core run 4 samples, which is batch size = node number * core number * 4

## Known issues
* On CentOS 6 and 7, please increase the max user processes to a larger value (e.g., 514585); otherwise, you may see errors like "unable to create new native thread".

* Currently, BigDL uses synchronous mini-batch SGD in model training, and it will launch a single Spark task (running in multi-threaded mode) on each executor (or container) when processing a mini-batch.
  * It is expected that ```Engine.nodeNumber``` is set to the number of executors (or containers) in the cluster
  * It is expected that each executor (or container) has the same number of cores (```Engine.coreNumber```)
  * The mini-batch size is expected to be a multiple of ```nodeNumber* coreNumber```

* Currently, BigDl will load all the training and validation data into memory during training. You may encounter errors if when it runs out of memory.

## Next Steps
* you can check out the [Document Page](https://github.com/intel-analytics/BigDL/wiki/Document) for more details (including Tutorials, Examples, Programming Guide, etc.)
* You can join the [BigDL Google Group](https://groups.google.com/forum/#!forum/bigdl-user-group) (or subscribe to the [mail list](mailto:bigdl-user-group+subscribe@googlegroups.com)) for more questions and discussions on BigDL
* You can post bug reports and feature requests at the [Issue Page](https://github.com/intel-analytics/BigDL/issues)