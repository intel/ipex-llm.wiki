This page shows how to run a BigDL program, including 
* [Interactive Scala Shell](#interactive-scala-shell)
* [Interactive Spark Shell](#interactive-spark-shell)
* [Local Java Program (single node)](#local-java-program-single-node)
* [Spark Program (local mode and cluster mode)](#spark-program-local-mode-and-cluster-mode)
* [Known Issues](#known-issues)
* [Next Steps](#next-steps)

## Before running a BigDL program
Before running a BigDL program, you need to set proper environment variables first.

### Setting Environment Variables.
To achieve high performance, BigDL uses Intel MKL and multi-threaded programming; therefore, you need to first set the environment variables by running the provided script in `PATH_To_BigDL/scripts/bigdl.sh` as follows:
```{r, engine='sh'}
$ source PATH_To_BigDL/scripts/bigdl.sh
```
Alternatively, you can also use the `PATH_To_BigDL/scripts/bigdl.sh` script to launch your BigDL program; see the details below.

## Interactive Scala shell
You can quickly experiment with BigDL codes as a **local** Scala/Java program using the interactive Scala shell by running:
```{r, engine='sh'}
$ source PATH_To_BigDL/scripts/bigdl.sh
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
For more details about the BigDL APIs, please refer to the [Programming Guide](https://github.com/intel-analytics/BigDL/wiki/Programming-Guide).

## Interactive Spark shell
You can quickly experiment with BigDL codes as a **Spark** program using the interactive Spark shell by running:
```{r, engine='sh'}
$ source PATH_To_BigDL/scripts/bigdl.sh
$ SPARK_HOME/bin/spark-shell --jars bigdl-0.1.0-SNAPSHOT-jar-with-dependencies.jar
```

## Local Java Program (single node)
You may run a BigDL program, e.g., the [VGG](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/vgg) training, as a local Java program that runs on a single node (machine) as follows:

1. Download the CIFAR-10 data from [here](https://www.cs.toronto.edu/%7Ekriz/cifar.html). Remember to choose the binary version.

2. Use the `bigdl.sh` script to launch the example as a local Java program as follows:

  ```bash
  ./dist/bin/bigdl.sh -- \
  java -cp dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar \
  com.intel.analytics.bigdl.models.vgg.Train \
  --core core_number \
  --node 1 \
  --env local \
  -f cifar10_folder \
  -b batch_size
  ```

  The parameters used in the above command are:

  * --core: The number of _**physical**_ cores of your machine used in the training.

  * --node: The number of nodes (machines) used in the training. As the example runs as a local Java program in this case, it is set to 1.

  * --env: Either "local" or "spark". In this case, it is set to "local"

  * -f: The folder where your put the CIFAR-10 data set

  * -b: The mini-batch size. It is expected that the mini-batch size is a multiple of `node_number * core_number`. In this example, `node_number` is 1 and the mini-batch size is suggested to be set to `core_number * 4`

## Spark Program (local mode and cluster mode)
You can run a BigDL program, e.g., the [VGG](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/vgg) training, as a standard Spark program (running in either local mode or cluster mode) as follows:

1. Download the CIFAR-10 data from [here](https://www.cs.toronto.edu/%7Ekriz/cifar.html). Remember to choose the binary version.

2. Use the `bigdl.sh` script to launch the example as a Spark program as follows:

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

  The parameters used in the above command are:

  * --core: The number of physical cores used in each executor (or container) of the Spark cluster.

  * --node: The number of executor (container) number of the Spark cluster. When running in Spark local mode, it should be set to 1.

  * --env: Either "local" or "spark". In this case, it is set to "spark"

  * -f: The folder where your put the CIFAR-10 data set. Note in this example, this is just a local file folder on the Spark driver; as the CIFAR-10 data is somewhat small (about 120MB), we will directly send it from the driver to executors in the example.

  * -b: The mini-batch size. It is expected that the mini-batch size is a multiple of `node_number * core_number_per_node`. In this example, the mini-batch size is suggested to be set to `node_number * core_number_per_node * 4`

## Known issues
* Currently, BigDL uses synchronous mini-batch SGD in model training, and it will launch a single Spark task (running in multi-threaded mode) on each executor (or container) when processing a mini-batch.
  * It is expected that ```Engine.nodeNumber``` is set to the number of executors in the Spark cluster
  * It is expected that each Spark executor has the same number of cores (```Engine.coreNumber```)
  * The mini-batch size is expected to be a multiple of ```nodeNumber * coreNumber```

* You may observe very poor performance when running BigDL for Spark 2.0 with Java 7; it is highly recommended to use Java 8 when building and running BigDL for Spark 2.0.

* On Spark 2.0, please use default Java serializer instead of Kryo because of [Kryo Issue 341](https://github.com/EsotericSoftware/kryo/issues/341). The issue has been fixed in Kryo 4.0. However, Spark 2.0 uses Kryo 3.0.3. Spark 1.5 and 1.6 do not have this problem.

* On CentOS 6 and 7, please increase the max user processes to a larger value (e.g., 514585); otherwise, you may see errors like "unable to create new native thread".

* Currently, BigDL will load all the training and validation data into memory during training. You may encounter errors if it runs out of memory.

## Next Steps
* To learn how to create practical neural networks using BigDL in a couple of minutes, you can check out the [Tutorials Page](https://github.com/intel-analytics/BigDL/wiki/Tutorials)
* you can check out the [Document Page](https://github.com/intel-analytics/BigDL/wiki/Documents) for more details (including Tutorials, Examples, Programming Guide, etc.)
* You can join the [BigDL Google Group](https://groups.google.com/forum/#!forum/bigdl-user-group) (or subscribe to the [mail list](mailto:bigdl-user-group+subscribe@googlegroups.com)) for more questions and discussions on BigDL
* You can post bug reports and feature requests at the [Issue Page](https://github.com/intel-analytics/BigDL/issues)