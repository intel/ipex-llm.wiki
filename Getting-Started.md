This page shows how to run a BigDL program, including 
* [Interactive Scala Shell](#interactive-scala-shell)
* [Local (single node)](#local-single-node)
* [Spark (local mode and cluster mode)](#spark-local-mode-and-cluster-mode)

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

## Local (single node)
// TODO

## Spark (local mode and cluster mode)
// TODO

## Next Steps
* To learn how to create practical neural networks using BigDL in a couple of minutes, please refer to the [Tutorials Page](https://github.com/intel-analytics/BigDL/wiki/Tutorial)
* For more examples of building complex deep learning models and applications using BigDL, please refer to the [Example Page](https://github.com/intel-analytics/BigDL/wiki/Example-Page) 
* For the detailed descriptions of BigDL APIs, please refer to the [Programming Guide](https://github.com/intel-analytics/BigDL/wiki/Programming-Guide) 
* You may join the [BigDL users mailing list](**TODO**) for more questions and discussions on BigDL, and raise issues and feature requests at the [Issue Page](https://github.com/intel-analytics/BigDL/issues).
