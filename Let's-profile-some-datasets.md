First, you will need a Spark session to work with NextiaJD. If you have not created it, you can use the following code

````
val spark = SparkSession
      .builder()
      .master("local[*]")
      .getOrCreate()
````
## Profiling your first dataset

Now, let's get started with our first profile. We will need to read a dataset using Apache Spark read method. For reading a csv file, you can use the following method: 
 
```
val path = "/home/nextiajd/datasets/"
val dataset = spark.read.option("header", true).option("inferSchema",true).csv(s"${path}ds1.csv")
```
Note that depending on your dataset, you might need more configurations to read it. For example, Spark assumes the separator "," for csv files, but if your csv uses as separator the following ";", you will need to add the method .option("delimiter",";") in the read method. For more configurations on how to read a csv file go to [here](https://spark.apache.org/docs/latest/sql-data-sources-csv.html#csv-files). Therefore, it is always a good idea to display a preview of the dataset data. You can do this with the following code:

````
dataset.show()
// +-----+---+---------+
// | name|age|      job|
// +-----+---+---------+
// |Jorge| 30|Developer|
// |  Bob| 32|Developer|
// +-----+---+---------+
````

After reading a dataset, profiling is as simple as calling the method `attProfile()` from a dataframe object. For this example, to make a profile will be:

````
val profile = dataset.attProfile()

````



