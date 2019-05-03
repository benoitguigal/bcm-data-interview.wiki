## TLDR 

### Time spent
~ 8 hours

### Challenges 
- [x] The application wrote works properly. 
- [x] The code is tested (50%) 
- [x] Use the real definitions of the regions
- [x] Scalability (use MySQL for most computations)
- [ ] Explanation of the architecture/technology with details
- [ ] Error handling 
- [ ] Continuous integration 
- [ ] Backup


### Tech choices 
I used Python with different libraries:
- `requests` for making http requests 
- `peewee` as ORM
- `geojson` 

I tried to push most of the computations to the db engine for increased performance and scalability. In particular, temperature data is matched against region data using MySQL spatial data types and function. 

## Run the code 

### Requirements 
Virtualenv with Python 3.6 

### Installation 
```
pip install -r requirements.txt
source env.sh
```
 where `env.sh` export the environment variables `MOCKAROO_API_KEY`, `MYSQL_HOST`, `MYSQL_PWD`

### Run the tests
`python -m unittest` 

### Run the data pipeline for current hour 
`python -m bcm_data_interview.pipeline`

## SQL  

The following SQL will return the desired dataset
```
SELECT t1.temperature, t1.hour, t1.region_name, t2.temperature as temperature3HoursBefore
FROM `temperaturebyregion` as t1
LEFT JOIN `temperaturebyregion` as t2
on TimeDiff(t1.hour, t2.hour) = MAKETIME(1, 0, 0) and t1.region_name = t2.region_name
```

## Architecture 
![](https://github.com/benoitguigal/bcm-data-interview/raw/master/images/pipeline.jpeg)


* Http connectors retrieve and parse data from *Mockaroo* and *Datanova*
* Geographic frontiers for french regions (from *Datanova*) are loaded to the `MySQL` table `region`. We use the geometry data type to store polygons and multipolygons. They are converted using the MySQL function `GeomFromGeoJSON`.
* Mock temperature data from *Mockaroo* are transformed using a set of Python recipes:
  * `filter_country`: remove non french records
  * `filter_null`: remove null records
  * `add_geo_json`: convert (lon, lat) to the string "POINT($lon $lat)"
  * `add_current_hour`: add current hour at import time
* This data is then loaded to the MySQL table `temperature` where we use the geometry data type to store geographic points. 
* The table `temperature` is joined with the table `region` using Peewee ORM and the spatial capabilities of MySQL.  
* The mean temperature for every hour is computed with a `SELECT AVG(temperature) GROUP_BY(region, hour)`
* For every run of the pipeline, we only perform the computation on the new data.

## Questions 

#### *If you were to develop the same application where the temperatures dataset grows by 1Go per minute, what would you do differently?*

It depends if we want to store the input data (to apply different aggregation on historic data later on for example)
* If we do not want to store the input data, I would just keep MySQL, create temporary tables for every hour and discard them when the computations are done. 
* If we want to store the input data, I would switch to distributed storage like Hadoop or Cassandra and use MapReduce, Hive or Spark as a computation framework.  

#### *If our data source was to emit multiple versions (corrections for instance) of the same data, what could be the different applicable strategies?*

I would to keep historic data in order to re-run the computation for the region and hour concerned en update the final table.  

#### *What infrastructure, products, workflow scheduler, would you use to make sure the whole pipeline runs fine in production?*

* Infrastructure: Google Cloud or AWS for dynamic resizing, fault tolerance and backups. Given that the pipeline is run once very hour, I would consider using a serverless compute service like AWS Lambda.
* Continuous integration and deployment: Jenkins
* Monitoring: DatadogHQ
* Incident response: PagerDuty  
* Worflow scheduler: Apache Airflow 

#### *Some months later, we think to apply another aggregation/model to the input data. How would your architecture evolve to integrate this challenge?*

If we do not want to apply the model on historical data, we can just make a new branch in the pipeline, making sure we have enough memory to perform all the computations with the same speed as before. 
If we want to apply the aggregation on historical data, we can run it as a background task with low priority. 

