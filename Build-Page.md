Build Page
===
## Download
BigDL is available on [GitHub](https://github.com/intel-analytics/BigDL)

```{r, engine='sh'}
$ git clone https://github.com/intel-analytics/BigDL.git
```

## Build
Maven 3 is needed to build BigDL, you can download it from [maven website](https://maven.apache.org/download.cgi) 

Once downloaded, you can build BigDL into a jar package with the following commands:
```{r, engine='sh'}
$ mvn clean package -DskipTests
```
After that, you can find that the jar package in `Path_To_BigDL`/BigDL/target/bigdl_0.1-0.1.0-SNAPSHOT-jar-with-dependencies.jar, where `Path_To_BigDL` is the path to the directory of the BigDL.
## 

