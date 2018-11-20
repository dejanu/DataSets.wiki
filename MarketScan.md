## Build your own Data Science Platform    


![Unicornish](https://cdn-images-1.medium.com/max/1750/1*a6UAjooAxPyzpyX4Y9ca5Q.png)

1. Source: [Beyond Jupyter](https://github.com/jgoerner/)  

**Tool-stack:** Jupyter (notebooks), Superset (visual analytics tool), Postgres(db), Docker Compose (orchestrator for container communication), Minio (object storage server with Amazon S3 compatible API), API Star (wrapper in order to expose the model: https://github.com/encode/apistar), Airflow (Scheduling Engine aka Cron Alternative for Data pipelines)        

* Containerize your notebook: `docker run -d -p 8888:8888 jupyter/scipy-notebook`  
* Containerize your superset server: `docker run -d -p 8088:8088 tylefowler/superset`  
* Create connection string to db: `postgresql://username:password@host` eg: `postgresql://postgres:postgres@postgres`   

2. Source: [Iris Model](https://gitlab.com/dejdej/iris_ml)   


**Tool-stack:** Gitlab (Source Version Control and Docker registry), Heroku or Openshift (Paas), Nameko (wrapper in order to expose the model)  
 

***

### Algorithmia  

[Website](https://algorithmia.com/)    

**Description**:  deploy machine and deep learning models at scale using Serverless AI Layer (serverless microservice architecture)  

![Algorithmia features](https://cdn.algorithmia.com/static/images/serverless-ai-layer-architecture.4d381b0.png)  

**Features**:   
* ML Models are containerized and expose as API endpoints. 
* Connect to Dropbox, Amazon S3, or Algorithmia's Hosted Data for data ingestion . 
* Private/Internal Git repositories for model versioning.
* Model Evaluations aka. Algorithmia’s model comparison tool, which allows you to compare similar algorithms based on some kind of criteria (e.g Comparing label accuracy)   
* Marketplace with over 5,000 pre-trained models, algorithms, and functions.

**Architecture**:   OpenStack with Kubernetes and Docker  

_Fun Facts_:   

"Experience rapid growth in the first AI startup to be funded by Google" - stated in job description   
State of ML report from Algorithmia regarding ML use-cases: "Generating customer insights and intelligence (#1), improving the customer
experience (#2), interacting with customers (#5), increasing customer
satisfaction (#6), and retaining customers (#7)"    

***

### Floydhub     

[Website](https://www.floydhub.com/)  

**Description**: use FloydHub Workspace a fully configured development environment for deep learning in the cloud    

**Features**:   
* Models are exposed via REST APIs
* GPU-enabled workspace (Latest NVIDIA Tesla GPUs and powerful CPU tiers. Fully configured with high performance SSD and high bandwidth network)  
* Integration with Github  
* Built-In metrics and alerts (CPU or GPU utilization or training accuracy, loss)    

![floydhub cloud IDE](https://www.floydhub.com/static/media/workspace-2.9632c42f.png)

_Fun Facts_:   

CEO Sai Prashanth Soundararaj was Deep Learning Researcher at Microsoft   

***

### Nanontes

[Website](https://nanonets.com/)     

**Description**: upload Data and get a ML API instantly 










