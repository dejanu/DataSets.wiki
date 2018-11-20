### Build your own Data Science Platform   
Source: [Beyond Jupyter](https://github.com/jgoerner/)  

**Tool-stack:** Jupyter (notebooks), Superset (visual analytics tool), Postgres(db), Docker Compose (orchestrator for container communication), Minio (object storage server with Amazon S3 compatible API), API Star (wrapper in order to expose the model: https://github.com/encode/apistar), Airflow (Scheduling Engine aka Cron Alternative for Data pipelines)        

* Containerize your notebook: `docker run -d -p 8888:8888 jupyter/scipy-notebook`  
* Containerize your superset server: `docker run -d -p 8088:8088 tylefowler/superset`  
* Create connection string to db: `postgresql://username:password@host` eg: `postgresql://postgres:postgres@postgres`




