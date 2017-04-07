## BigDL Python API
Python is one of the most widely used language in the big data and data science community, and BigDL provides full support for Python APIs (built on top of PySpark), which are similar to the Scala interface (including layers, criterion, optimizer, etc.). 

With the full Python API support in BigDL, users can use deep learning models in BigDL together with existing Python libraries (e.g., Numpy and Pandas), which automatically runs in a distributed fashion to process large volumes of data on Spark.

### Text Classification using BigDL Python API
This tutorial describes the [textclassifier](https://github.com/intel-analytics/BigDL/tree/master/pyspark/dl/models/textclassifier) example written using BigDL Python API, which builds a text classifier using a simple convolutional neural network (CNN) model. (It was first described by [this Keras tutorial](https://blog.keras.io/using-pre-trained-word-embeddings-in-a-keras-model.html))

The example first creates the `SparkContext` using the SparkConf` return by the `create_spark_conf()` method, and then initialize the engine:
```python
  sc = SparkContext(appName="text_classifier",
                    conf=create_spark_conf())
  init_engine()
```

It then loads the [20 Newsgroup dataset](http://www.cs.cmu.edu/afs/cs.cmu.edu/project/theo-20/www/data/news20.html) into RDD:
```python
  texts = news20.get_news20()
  data_rdd = sc.parallelize(texts, 2)
```

After that it loads the the pre-trained [GloVe word embeddings](https://nlp.stanford.edu/projects/glove/) and broadcasts the relevant data across the Spark cluster:
```python
  w2v = news20.get_glove_w2v(dim=embedding_dim)
  filtered_w2v = {w: v for w, v in w2v.items() if w in word_to_ic}
  bfiltered_w2v = sc.broadcast(filtered_w2v)
```

## Running BigDL Python Program
### Packaging Python Dependency
## Running BigDL Python code in notebook