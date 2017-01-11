## 1. AMI
To make it easier to try out BigDL examples on Spark using EC2, a public AMI is provided. It will automatically retrieve the latest BigDL package, download the necessary input data, and then run the specified BigDL example (using Java 8 on a Spark cluster). The details of the public AMI are shown in the table below.

|BigDL version |AMI version|Date        |AMI ID      |AMI Name         |
|--------------|-----------|------------|------------|-----------------|
|0.1.0-SNAPSHOT|0.1S       |Jan 11, 2017|ami-2552e045|BigDL Client 0.1S|

## 2. Before You Start
Before running the BigDL examples, you need to launch a Spark cluster on EC2; you may refer to https://github.com/amplab/spark-ec2 for more instructions.

In addition, to run the Inception-v1 example, you also need to start a HDFS cluster on EC2 to store the input image data.

## 3. Run BigDL examples
You can run BigDL examples using the `run.example.sh` script in home directory of your BigDL Client instance (e.g. /home/ubuntu/) with the following parameters:
* Mandatory parameters:
  * `-m|--model` which model to train, including
    * lenet: train the [LeNet](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/lenet) example
    * vgg: train the [VGG] (https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/vgg) example
    * inception-v1: train the [Inception v1](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/inception) example
    * perf: test the training performance of [Inception v1](https://github.com/intel-analytics/BigDL/blob/master/dl/src/main/scala/com/intel/analytics/bigdl/models/inception/Model.scala) model using dummy data

  * `-n|--nodes` number of Spark slave nodes

  * `-s|--spark-url` Spark cluster url for running the example

  * `-o|--cores` number of cores used on each node

  * `-r|--memory` memory used on each node, e.g. 200g

  * `-b|--batch-size` batch size when training the model; it is expected to be a multiple of "nodes * cores"

  * `-f|--hdfs-data-dir` HDFS directory for the input images (for the inceptionv1 model training only)

* Optional parameters:
  * `-e|--max-epoch` the maximum number of epoch (i.e., going through all the input data once) used in the training; default to 90 if not specified

  * `-p|--spark` by default the example will run with Spark 1.5 or 1.6; to use Spark 2.0, please specify "spark_2.0" here (it is highly recommended to use _**Java 8**_ when running BigDL for Spark 2.0, otherwise you may observer very poor performance)

  * `-l|--learning-rate` by default the the example will use an initial learning rate of "0.01"; you can specify a different value here.

After the training, you can check the log files and generated models in following path:
* training log: /home/ubuntu/incep.log (file name depends on which file you redirect ./run.example.sh's output)
* models for lenet: /home/ubuntu/lenet_model/
* models for vgg: /home/ubuntu/vgg_model/
* models for inception-v1: /home/ubuntu/inception_model/

## Prepare input images for Inception v1
You can refer to the [Inception v1](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/inception) example to prepare [ImageNet](http://image-net.org/index) data for the example. In addition, you can optionally download just a small set of images (with dummy labels) to run the example as follows, which can be useful if you only want to try it out to see the training throughput on a Spark cluster.

* Download and prepare the input image data (a subset of the [Flickr Style](http://sergeykarayev.com/files/1311.3715v3.pdf) data)
```bash
./download.sh $HDFS-NAMENODE
```
If the download fails with error "Unable to establish SSL connection." please check your network connection and retry this later.

* Pass the location of the downloaded images (`hdfs://HDFS-NAMENODE:9000/seq`) to the training, e.g.,
```bash
nohup bash ./run.example.sh --model inception-v1  \
         --spark-url spark://SPARK-MASTER:7077    \
         --nodes 4 --cores 32 --memory 200g       \
         --batch-size 512 --learning-rate 0.0898  \
         --hdfs-data-dir hdfs://HDFS-NAMENODE:9000/seq \
         > incep.log 2>&1 &
```

* View output of the training in the log file generated at previous step,
```bash
$ tail -f incep.log
2017-01-10 10:03:55 INFO  DistriOptimizer$:241 - [Epoch 1 0/5000][Iteration 1][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:03:58 INFO  DistriOptimizer$:241 - [Epoch 1 512/5000][Iteration 2][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:04:00 INFO  DistriOptimizer$:241 - [Epoch 1 1024/5000][Iteration 3][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:04:03 INFO  DistriOptimizer$:241 - [Epoch 1 1536/5000][Iteration 4][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
2017-01-10 10:04:05 INFO  DistriOptimizer$:241 - [Epoch 1 2048/5000][Iteration 5][Wall Clock XXX] Train 512 in XXXseconds. Throughput is XXX records/second. Loss is XXX.
```