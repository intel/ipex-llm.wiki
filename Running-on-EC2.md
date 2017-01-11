## 1. AMI
To make it easier to try out BigDL examples on Spark using EC2, a public AMI is provided. It will automatically retrieve the latest BigDL package, download the necessary input data, and then run the specified BigDL example (using Java 8 on a Spark cluster). The details of the public AMI are shown in the table below.

|BigDL version |AMI version|Date        |AMI ID      |AMI Name         |
|--------------|-----------|------------|------------|-----------------|
|0.1.0-SNAPSHOT|0.1S       |Jan 10, 2017|ami-97bb09f7|BigDL Client 0.1S|

## 2. Before You Start
Before running the BigDL examples, you need to launch a Spark cluster on EC2; you may refer to https://github.com/amplab/spark-ec2 for more instructions.

In addition, to run the Inception-v1 example, you also need to start a HDFS cluster on EC2 to store the input image data.

## 3. Run BigDL examples
You can run BigDL examples using the `run.example.sh` script in **TODO: LOCATION** with the following parameters:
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
  * `-e|--max-epoch` the maximum number of epoch (i.e., going through all the input data once) used in the training

  * `-p|--spark` by default the example will run with Spark 1.5 or 1.6; to use Spark 2.0, please specify "spark_2.0" here (it is highly recommended to use _**Java 8**_ when running BigDL for Spark 2.0, otherwise you may observer very poor performance)

  * `-l|--learning-rate` by default the the example will use an initial learning rate of "0.01"; you can specify a different value here.

After the training, you can check the log files and generated models in **TODO: LOCATION**

## Run inception train with Spark 1.6.3 using small data set
(run this only if you just want to know the throughput, full data set please follow BigDL wiki to prepare data)
* Download and prepare data: (where ip-172-31-31-149 is the HDFS namenode hostname)
```bash
./download.sh ip-172-31-31-149 
```
If the downloads fail with error "Unable to establish SSL connection." please check your network and retry this later.

* Train: train inception: 
```bash
nohup bash ./run.example.sh --model inception --class train --spark-url spark://ip-172-31-31-149.us-west-2.compute.internal:7077 --cores 32 --memory 200g --nodes 4 --batch-size 512 --learning-rate 0.0898 --hdfs-data-dir hdfs://ip-172-31-31-149:9000/seq > incep.log 2>&1 &
```

* View throughput: 
```bash
cat incep.log | egrep -o "Throughput is [0-9.]+" | awk '{ tn = tn + $3; c = c + 1;  } END {print "Average", tn/c,  c; }'
```

## Run inception train and test with Spark 2.0.2 using full data set
* Prepare data by [inception example doc](https://github.com/intel-analytics/BigDL/tree/master/dl/src/main/scala/com/intel/analytics/bigdl/models/inception)
* Upload data to HDFS
```bash
$HADOOP_HOME/bin/hadoop fs -mkdir -p /imagenet/
$HADOOP_HOME/bin/hadoop fs -copyFromLocal imagenet/* /imagenet/
```

* Train: train inception
```bash
nohup bash ./run.example.sh --spark 2 --model inception --class train --spark-url spark://ip-172-31-31-149.us-west-2.compute.internal:7077 --cores 32 --memory 200g --nodes 16 --batch-size 2048 --learning-rate 0.0898 --hdfs-data-dir hdfs://ip-172-31-31-149:9000/imagenet > incep.log 2>&1 &
```

* Test: test inception
```bash
./run.example.sh --spark 2 --model inception --class test --spark-url spark://ip-172-31-31-149.us-west-2.compute.internal:7077 --cores 32 --memory 200g --nodes 16 --batch-size 2048 --hdfs-data-dir hdfs://ip-172-31-31-149:9000/imagenet --trained-model ./model/model.8989 > test.log 2>&1
```
where ./model/model.8989 is the latest model trained at step "Train: train inception"

* View throughput: 
```bash
cat incep.log | egrep -o "Throughput is [0-9.]+" | awk '{ tn = tn + $3; c = c + 1;  } END {print "Average", tn/c,  c; }'
```

## other example
```bash
ME=./run.example.sh
```

* train lenet: 
```bash
$ME --model lenet --class train --spark-url spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 4 --batch-size 512
```

* test lenet:
```bash
$ME --model lenet --class test --spark-url spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 4 --batch-size 512 --trained-model ./model/model.8989
```

* train vgg:
```bash
$ME --model vgg --class train --spark-url spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 4 --batch-size 512
```

* test vgg:
```bash
$ME --model vgg --class test --spark-url spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 4 --batch-size 512 --trained-model ./model/model.8989
```

* train inception:
```bash
$ME --model inception --class train spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 16 --batch-size 2048 --learning-rate 0.0898 --hdfs-data-dir hdfs://10.0.0.1:9000/imagenet"
```

* test inception:
```bash
$ME --model inception --class test spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 16 --batch-size 2048 --hdfs-data-dir hdfs://10.0.0.1:9000/imagenet --trained-model ./model/model.8989
```

* run inception performance:
```bash
$ME --model perf --spark-url spark://10.0.0.1:7077 --cores 32 --memory 200g --nodes 4
```