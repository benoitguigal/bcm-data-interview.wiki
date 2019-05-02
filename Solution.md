## TLDR 

### Time spent
~ 8 hours

### Challenges 
- [x] The application wrote works properly. 
- [x] The code is tested (50%) 
- [x] Use the real definitions of the regions
- [x] Scalability (use MySQL for most computations)
- [] Error handling 
- [] Continiuous integration 
- [] Backup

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


* Http connectors allow to retrive and parse data from *Mockaroo* and *Datanova*
* Geographic frontiers for french regions (from *Datanova*) are loaded to the `MySQL` table `region`. We use the geometry data type to store polygons and multipolygons. They are converted using the MySQL function `GeomFromGeoJSON`.
* Mock temperature data from *Mockaroo* are transformed using a set of recipes:
  * `filter_country`: remove non french records
  * `filter_null`: remove null records
  * `add_geo_json`: convert (lon, lat) to the string "POINT($lon $lat)"
  * `add_current_hour`: add current hour at import time
* This data is then loaded to the MySQL table `temperature` where we use the geometry data type to store geographic points. 
* We join the table `temperature` with the table `region` taking advantage of spatial capabilities of MySQL to compute in which region is a temperature record. 
* We compute the mean temperature for every hour with a `GROUP_BY`

