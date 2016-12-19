Getting Started
===
## Interactive programming with the BigDL Shell
In order to make the user quick start by hand, the interactive console is supported. 
Users can make the interactive programming by type the following command on the terminal.
```{r, engine='sh'}
$ scala -cp bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar
```
Then you can see something like this:
```{r, engine='sh'}
Welcome to Scala 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_91).
Type in expressions for evaluation. Or try :help.

scala> 
```

```scala
scala> Tensor[Float](T(T(1f,2f), T(3f, 4f)))
res13: com.intel.analytics.bigdl.tensor.Tensor[Float] =
1.0     2.0
3.0     4.0
[com.intel.analytics.bigdl.tensor.DenseTensor of size 2x2]
```
For more API introduction please refer the [Programming Guide]()
## Local

## Spark

### Next steps:
In addition to this manual, there are various other resources that may help new users get started with BigDL. You can looks the [Tutorials with Demos]() or [Programming Guide](). The Programming Guide contain package documentations and how to use them.

If you have a question, please come join the [BigDL users mailing list]() -- TO DO
