First, we need a list of the datasets to be read, their path and configuration. For this example, we will use a csv to contain this information. Then, our csv will look like this:

````
dataset,path,delimiter
dataset1,/home/nextiajd/datasets/,","
dataset2,/home/javier/datasets/,","
dataset3,/home/nextiajd/datasets/,","
````

Then, we read this dataset in Spark with the following code:
````

val datasetInfo = spark.read.option("header","true").option("inferSchema","true").option("escape", "\"")
      .csv("C:\\Users\\User\\Desktop\\TFG\\information_csv.csv")
```` 

First, you need to create a method that given a path and some configuration returns a DataFrame. We will use the following method:

````
def readDataset(spark: SparkSession, pathCSV:String, delim : String ):DataFrame = {
    spark.read
      .option("header", "true").option("inferSchema", "true")
      .option("delimiter", delim)
      .csv(s"$pathCSV")
}
````

Then, we will need to read this file and for each row, we will read the dataset with the readDataset() method using the row's information. 


````
var datasets = Map[String, DataFrame]()
 dsInfo.select("filename","path","delimiter").collect()
      .foreach{
            
       case Row( filename: String, path: String, delimiter: String ) =>
          datasets = mapDS + (filename -> readDataset(spark, source,delimiter,multiline,ignoreTrailing))
      }
````




