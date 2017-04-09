## Generating summary info in BigDL
To enable visualization, you need to [install tensorboard](https://github.com/intel-analytics/BigDL/wiki/Visulization-with-TensorBoard#installing-tensorboard) first, then new TrainSummary and ValidationSummary to your optimizer with `setTrainSummary()` and `setValidationSummary()` before you call `optimize()`:
```scala
val logdir = "mylogdir"
val appName = "myapp"
val trainSummary = TrainSummary(logdir, appName)
val talidationSummary = ValidationSummary(logdir, appName)
optimizer.setTrainSummary(trainSummary)
optimizer.setValidationSummary(validationSummary)
```
After you start to run your spark job, the train and validation log will be saved to "mylogdir/myapp/train" and "mylogdir/myapp/validation". Notice: please change the appName before you start a new job, or the log files will conflict.

## Visualizing training with TensorBoard
* TrainSummary will show "Loss" and "Throughput" each iteration by default. You can use `setSummaryTrigger()` to enable "LearningRate" and "Parameters", or change the "Loss" and "Throughput"'s trigger:
```scala
trainSummary.setSummaryTrigger("LearningRate", Trigger.severalIteration(1))
trainSummary.setSummaryTrigger("Parameters", Trigger.severalIteration(20))
```
Notice: "Parameters" show the histogram of parameters and gradParameters in the model. But getting parameters from workers is a heavy operation, recommend setting the trigger interval to at least 10 iterations. For a better visualization, please give names to the layers in model.

* ValidationSummary will show the result of ValidationMethod set in optimizer.setValidation(), like "Loss" and "Top1Accuracy".

* Summary also provide readScalar function to read scalar summary by tag name. Reading "Loss" from summary:
```scala
val trainLoss = trainSummary.readScalar("Loss")
val validationLoss = validationSummary.readScalar("Loss")
```

### Installing TensorBoard
Use
```pip install tensorboard==1.0.0a4```
to install Tensorboard.<br>
See [installing tensorboard](https://github.com/intel-analytics/BigDL/blob/master/spark/dl/src/main/scala/com/intel/analytics/bigdl/visualization/README.md) for more details.

### Launching TensorBoard
You can use command `tensorboard --logdir mylogdir` to start tensorboard. Then open http://[your ip address]:6006 to watch the training.

### Visualizations in TensorBoard
After launch tensorboard, you can see the train summaries in the webUI, like Loss and Throughput:
![Scalar](https://github.com/intel-analytics/BigDL/blob/branch-0.1/pyspark/dl/example/tutorial/simple_text_classification/tensorboard_scalar.png)
Also the parameters and gradparameters in each layer:
![histogram1](https://github.com/intel-analytics/BigDL/blob/branch-0.1/pyspark/dl/example/tutorial/simple_text_classification/tensorboard_histo1.png)

![histogram2](https://github.com/intel-analytics/BigDL/blob/branch-0.1/pyspark/dl/example/tutorial/simple_text_classification/tensorboard_histo2.png)