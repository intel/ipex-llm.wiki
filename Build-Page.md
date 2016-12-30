## Linking
BigDL is available from Maven Central. You can use it in your applications by adding the following lines to your maven pom definition:
```xml
<dependency>
    <groupId>com.intel.analytics.bigdl</groupId>
    <artifactId>bigdl-0.1</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</dependency>
```
Note: the BigDL lib in Maven Central only supports Spark 1.5.x and 1.6.x; you will need to build BigDL yourself for Spark 2.x support (see details below).

## Download
BigDL source code is available at [GitHub](https://github.com/intel-analytics/BigDL)

```{r, engine='sh'}
$ git clone https://github.com/intel-analytics/BigDL.git
```

## Build
Maven 3 is needed to build BigDL, you can download it from the [maven website](https://maven.apache.org/download.cgi) 

### Build with ```make-dist.sh```
It is highly recommended that you build BigDL using the [make-dist.sh script](https://github.com/intel-analytics/BigDL/blob/master/make-dist.sh).

Once downloaded, you can build BigDL into a package with the following commands:
```{r, engine='sh'}
$ bash make-dist.sh
```
After that, you can find a folder `dist`, who has all the BigDL packages. With the `dist` folder, you can run BigDL on any other supported platform. The files in `dist` contain:
* **dist/bin/bigdl.sh** A script to setup environment variables.
* **dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies.jar** This jar package contains all dependencies except Spark.
* **dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar** This jar package contains all dependencies including Spark. 

### Build with Spark Version
BigDL support both spark 1.5 and 2.0. 
Note that `make-dist.sh` use `-P 1.5-plus` to specify spark-1.5 by default.
Use `-P 2.0` to specify the spark-2.0 version, for example:
```{r, engine='sh'}
$ bash make-dist.sh -P 2.0
```
This option works with [Build with Maven](https://github.com/intel-analytics/BigDL/wiki/Build-Page#build-with-maven) too.

### Build with Maven
```{r, engine='sh'}
$ mvn clean package -DskipTests
```
After that, you can find that the three jar packages in `PATH_To_BigDL`/target/, where `PATH_To_BigDL` is the path to the directory of the BigDL. They are:
* **bigdl-0.1.0-SNAPSHOT.jar** This is a jar package without any dependency in it.
* **bigdl-0.1.0-SNAPSHOT-jar-with-dependencies.jar** This jar package contains all dependencies except Spark 
* **bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar** This jar package contains all dependencies including Spark 

### Full Build

Note that the instructions above will skip the build of native library code, and pulled the corresponding library from Maven Central.

If you want to build the the native library code by yourself, it can be done following the steps below as Full Build:

1.  Download install [Intel Parallel Studio XE](https://software.intel.com/en-us/intel-parallel-studio-xe) in your Linux box, BigDL need icc to build the native code.

2.  Prepare MKL build environment as follows:
    ```{r, engine='sh'}
    $ source PATH_TO_MKL/bin/mklvars.sh intel64
    ```
    where the `PATH_TO_MKL` is the installation directory of the MKL.
    If the Intel MKL is not installed to the default path `/opt/intel`, please link your libiomp5.so to project with the following command:
    ```{r, engine='sh'}
    $ ln -sf PATH_TO_INTEL_HOME/lib/intel64/libiomp5.so  PATH_To_BigDL/native/jni/src/main/resources/intel64
    ```

3.  Full build
    ```{r, engine='sh'}
    $ mvn clean package -DskipTests -P full-build
    ```

Once the build process has been done, you can start by [Getting Started](https://github.com/intel-analytics/BigDL/wiki/Getting-Started) page

