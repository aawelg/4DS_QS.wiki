
## Getting the data and creating the RDD
> `%livy.pyspark
path = "/user/p087194/MyData/kddcupData/kddcup.data_10_percent.gz" 
kddcup_data10perc = sc.textFile(path) 
// change path by your own path : "/user/p*****/*****/kddcup.data_10_percent.gz"`
***
> `%livy.pyspark
kddcup_data10perc.count()`
***
