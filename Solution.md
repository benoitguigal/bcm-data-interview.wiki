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




