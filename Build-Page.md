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
BigDL source code is available on [GitHub](https://github.com/intel-analytics/BigDL)

```{r, engine='sh'}
$ git clone https://github.com/intel-analytics/BigDL.git
```

## Build
Maven 3 is needed to build BigDL, you can download it from [maven website](https://maven.apache.org/download.cgi) 

Once downloaded, you can build BigDL into a jar package with the following commands:
```{r, engine='sh'}
$ mvn clean package -DskipTests
```
After that, you can find that the three jar packages in `PATH_To_BigDL`/target/, where `PATH_To_BigDL` is the path to the directory of the BigDL. They are:
* **bigdl-0.1.0-SNAPSHOT.jar** This is a jar package without any dependency in it.
* **bigdl-0.1.0-SNAPSHOT-jar-with-dependencies.jar** This jar package contains all dependencies except Spark 
* **bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar** This jar package contains all dependencies including Spark 

(**TODO: Spark Version Supported?**)

### Full Build

Note that the instructions above will skip the build of native library code, and pulled the corresponding library from nexus website. (**TODO: verify nexus website?**)

If you want to build the the native library code by yourself, it can be done following the steps below as Full Build:

1.  Download [Intel MKL](https://software.intel.com/en-us/intel-mkl) and install [Intel Parallel Studio XE](https://software.intel.com/en-us/qualify-for-free-software/opensourcecontributor) in your Linux box

2.  Prepare MKL build environment as follows:
    ```{r, engine='sh'}
    $ source PATH_TO_MKL/bin/mklvars.sh intel64
    ```
    where the `PATH_TO_MKL` is the installation directory of the MKL.
    If the Intel MKL is not installed to the default `path /opt/intel`, please link your libiomp5.so to project with the following command:
    ```{r, engine='sh'}
    $ ln -sf PATH_TO_INTEL_HOME/lib/intel64/libiomp5.so  PATH_To_BigDL/native/jni/src/main/resources/intel64
    ```

3.  Full build
    ```{r, engine='sh'}
    $ mvn clean package -DskipTests -P full-build
    ```

Once the build process has been done, you can start by [Getting Started](https://github.com/intel-analytics/BigDL/wiki/Getting-Started) page

**(TODO: jars?)**
