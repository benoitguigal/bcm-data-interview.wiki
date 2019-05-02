## 
[]

## Run the code 

### Requirements 
Virtualenv with Python 3.6 

### Installation 
```
pip install requirements.txt
source env.sh
```
 where `env.sh` export the variables `MOCKAROO_API_KEY`, `MYSQL_HOST`, `MYSQL_PWD`

### Run the tests
`python -m unittest` 

### Run the data pipeline for current hour 
`python -m bcm_data_interview.pipeline`

## Architecture 
![](https://github.com/benoitguigal/bcm-data-interview/raw/master/images/pipeline.jpeg)

* `connectors.py` contains classes to retrieve and parse data from *Mockaroo* and *Datanova*
* Geographic frontiers for french regions (from *Datanova*) are loaded to the `MySQL` table `region`. We use the geometry data type to store polygons and multipolygons. They are converted using the MySQL function `GeomFromGeoJSON`.
* Mock temperature data from *Mockaroo* are transformed using a set of recipes:
  * `filter_country`: remove non french records
  * `filter_null`: remove null records
  * `add_geo_json`: convert (lon, lat) to the string "POINT($lon $lat)"
  * `add_current_hour`: add current hour at import time
* This data is then loaded to the MySQL table `temperature` where we use the geometry data type to store geographic points. 
* We join the table `temperature` with the table `region` taking advantage of spatial engine of MySQL to compute in which region is a temperature record.

