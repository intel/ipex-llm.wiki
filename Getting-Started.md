This page shows how to run a program with BigDL. There are three ways to run a BigDL program, which are:
* [Interactive programming with the BigDL Shell](#interactive-programming-with-the-bigdl-shell)
* [Local](#local)
* [Spark](#spark)

## Before running a BigDL program
We need to do something before we run a BigDL program

### Setting Environment Variables.
Because of using MKL-blas and multi-threading, you need to set the environment variables by means of running the provided script in `PATH_To_BigDL`/scripts/bigdl.sh with following command:
```{r, engine='sh'}
$ source PATH_To_BigDL/scripts/bigdl.sh
```

## Interactive programming with the Scala Shell
In order to make the user quick start by hand, the interactive session is supported. 
Before running the shell, users are expected have set the environment variable by sourcing a script, please refer to [Setting Environment Variables](https://github.com/intel-analytics/BigDL/wiki/Getting-Started#setting-environment-variables)
Users can do experiments with interactive programming by enter the following command on the terminal.
```{r, engine='sh'}
$ scala -cp bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar
```
Then you can see something like this:
```{r, engine='sh'}
Welcome to Scala 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_91).
Type in expressions for evaluation. Or try :help.

scala> 
```

The following code is an example of using interactive session:
```scala
scala> import com.intel.analytics.bigdl.tensor.Tensor
import com.intel.analytics.bigdl.tensor.Tensor

scala> Tensor[Double](2,2).fill(1.0)
res9: com.intel.analytics.bigdl.tensor.Tensor[Double] =
1.0     1.0
1.0     1.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x2]
```
To exit the interactive session, type ^-c -- the control key together with the c key, or type `:q` or `sys.exit`.

To evaluate expressions written in a source file file.scala, write dofile "file.scala".

To run code in a file non-interactively, you can give it as the first argument to the `scala -cp bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar` such as 
```{r, engine='sh'}
$ scala -cp bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar file.scala
```

For more API introduction please refer the [Programming Guide](https://github.com/intel-analytics/BigDL/wiki/Programming-Guide)

## Local
// TODO

## Spark
// TODO

### Next steps:
In addition to this manual, there are various other resources that may help new users get started with BigDL. You can looks the [Tutorials with Demos](https://github.com/intel-analytics/BigDL/wiki/Tutorial) that shows how to create practical neural networks in several minutes or [Programming Guide](https://github.com/intel-analytics/BigDL/wiki/Programming-Guide). The Programming Guide contains package documentations and how to use them. Model examples are available at [Example Page](https://github.com/intel-analytics/BigDL/wiki/Example-Page).

If you have a question, please come join the [BigDL users mailing list]() -- TO DO
