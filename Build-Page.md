## Linking
BigDL is available from Maven Central. You can use it in your applications by adding the following lines to your maven pom definition:
```xml
<dependency>
    <groupId>com.intel.analytics.bigdl</groupId>
    <artifactId>bigdl-0.1</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</dependency>
```
Note: the BigDL lib in Maven Central only supports Spark 1.5.x and 1.6.x; you will need to build BigDL yourself for Spark 2.0 support (see details below).

## Download
BigDL source code is available at [GitHub](https://github.com/intel-analytics/BigDL)

```{r, engine='sh'}
$ git clone https://github.com/intel-analytics/BigDL.git
```

## Build
Maven 3 is needed to build BigDL, you can download it from the [maven website](https://maven.apache.org/download.cgi). 

After installing Maven 3, please set a environment variable MAVEN_OPTS:
```{r, engine='sh'}
$ export MAVEN_OPTS="-Xmx2g -XX:ReservedCodeCacheSize=512m"
```
When compiling with Java 7, an additional option “-XX:MaxPermSize=1G” is required. 

### Build with `make-dist.sh`
It is highly recommended that you build BigDL using the [make-dist.sh script](https://github.com/intel-analytics/BigDL/blob/master/make-dist.sh).

Once downloaded, you can build BigDL with the following commands:
```{r, engine='sh'}
$ bash make-dist.sh
```
After that, you can find a `dist` folder, which contains all the needed files to run a BigDL program. The files in `dist` include:
* **dist/bin/bigdl.sh** A script to setup environment variables.
* **dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies.jar** This jar package contains all dependencies except Spark.
* **dist/lib/bigdl-0.1.0-SNAPSHOT-jar-with-dependencies-and-spark.jar** This jar package contains all dependencies including Spark. 

#### Build for Spark 2.0
The instructions above will build BigDL with Spark 1.5.x and 1.6.x; for Spark 2.0, pass `-P 2.0` to the `make-dist.sh` script:
```{r, engine='sh'}
$ bash make-dist.sh -P 2.0
```
This option works with [Build with Maven](https://github.com/intel-analytics/BigDL/wiki/Build-Page#build-with-maven) too.

#### Full Build
That the instructions above will skip the build of native library code, and pull the corresponding library from Maven Central. If you want to build the the native library code by yourself, you need to first install [Intel Parallel Studio XE](https://software.intel.com/en-us/intel-parallel-studio-xe) in your Linux box, and then pass `-P full-build` to the `make-dist.sh` script:
script:
```{r, engine='sh'}
$ bash make-dist.sh -P full-build
```

### Build with Maven
To build BigDL directly using Maven, run the command below:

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

