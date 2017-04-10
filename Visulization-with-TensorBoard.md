## Generating summary info in BigDL
To enable visualization support, you need first properly configure the `Optimizer` to generate summary info for training (`TrainSummary`) and/or validation (`ValidationSummary`) before invoking `Optimizer.optimize()`, as illustrated below: 

_**Generating summary info in Scala**_
```scala
val optimizer = Optimizer(...)
...
val logdir = "mylogdir"
val appName = "myapp"
val trainSummary = TrainSummary(logdir, appName)
val talidationSummary = ValidationSummary(logdir, appName)
optimizer.setTrainSummary(trainSummary)
optimizer.setValidationSummary(validationSummary)
...
val trained_model = optimizer.optimize()
```
_**Generating summary info in Python**_
```python
optimizer = Optimizer(...)
...
log_dir = 'mylogdir'
app_name = 'myapp'
train_summary = TrainSummary(log_dir=log_dir, app_name=app_name)
val_summary = ValidationSummary(log_dir=log_dir, app_name=app_name)
optimizer.set_train_summary(train_summary)
optimizer.set_val_summary(val_summary)
...
trainedModel = optimizer.optimize()
```
After you start to run your spark job, the train and validation summary will be saved to `mylogdir/myapp/train` and `mylogdir/myapp/validation` respectively (Note: you may want to use different `appName` for different job runs to avoid possible conflicts.) You may then read the summary info as follows:

_**Reading summary info in Scala**_
```scala
val trainLoss = trainSummary.readScalar("Loss")
val validationLoss = validationSummary.readScalar("Loss")
...
```

_**Reading summary info in Python**_
```python
loss = np.array(train_summary.read_scalar('Loss'))
valloss = np.array(val_summary.read_scalar('Loss'))
...
```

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
The parameters and gradparameters in each layer:
![histogram1](https://github.com/intel-analytics/BigDL/blob/branch-0.1/pyspark/dl/example/tutorial/simple_text_classification/tensorboard_histo1.png)

![histogram2](https://github.com/intel-analytics/BigDL/blob/branch-0.1/pyspark/dl/example/tutorial/simple_text_classification/tensorboard_histo2.png)