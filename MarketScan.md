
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
You will be charged for the entire duration that your workspace is running . 

***

### Nanonets

[Website](https://nanonets.com/)     

**Description**: upload Data and get a ML API instantly   

***      

### Cognitive Computing

[Website](http://www.cognub.com/index.php/cognitive-computing/)     

**Description**: We build and deploy domain-specific AI solutions powered by machine learning models and NLP. Our solutions are driven by API’s which can easily get integrated with your existing applications and business processes with KPI measurements built on top of it.   

***   
### Microsoft Azure ML Services  

[Azure ML services](https://docs.microsoft.com/en-us/azure/machine-learning/service/overview-what-is-azure-ml)  

* Develop, train and deploy models in a cloud based environment   

![Deployment workflow](https://docs.microsoft.com/en-us/azure/machine-learning/service/media/overview-what-is-azure-ml/aml.png)   

* Start training on local machine and then scale out to cloud  
* Deploy you model as a Docker container in Azure Container Instances or Azure Kubernetes Service  
* Manage the deployed models using Azure portal or the Azure Machine Learning Instances   

**Basic workflow**  

![Azure ML workflow](https://docs.microsoft.com/en-us/azure/machine-learning/service/media/concept-azure-machine-learning-architecture/workflow.png#lightbox)  

1. Develop ML training scripts in Python
2. Create and configure a compute target
3. Submit the scripts to compute target in order for them to run into the environment, during training the compute target stores the run records to a datastore (more exactly they are saved to an experiment)
4. Query the experiment for logged metrics  
5. Register the  model in the model registry  
6. Develop a scoring script  
7. Create an Image and register it in the image registry 
8. Deploy the image as a web service in Azure

Generate ML model using automated machine learning.  
![automated ML](https://docs.microsoft.com/en-us/azure/machine-learning/service/media/tutorial-auto-train-models/flow2.png)
***

## Build your own Data Science Platform    


![Unicornish](https://cdn-images-1.medium.com/max/1750/1*a6UAjooAxPyzpyX4Y9ca5Q.png)

1. Source: [Beyond Jupyter](https://github.com/jgoerner/)  

**Tool-stack:** Jupyter (notebooks), Superset (visual analytics tool), Postgres(db), Docker Compose (orchestrator for container communication), Minio (object storage server with Amazon S3 compatible API), API Star (wrapper in order to expose the model: https://github.com/encode/apistar), Airflow (Scheduling Engine aka Cron Alternative for Data pipelines)        

* Containerize your notebook: `docker run -d -p 8888:8888 jupyter/scipy-notebook`  
* Containerize your superset server: `docker run -d -p 8088:8088 tylefowler/superset`  
* Create connection string to db: `postgresql://username:password@host` eg: `postgresql://postgres:postgres@postgres`   

2. Source: [Iris Model](https://gitlab.com/dejdej/iris_ml)   


**Tool-stack:** Gitlab (Source Version Control and Docker registry), Heroku or Openshift (Paas), Nameko (wrapper in order to expose the model)    

**Custom AI Layers**:  

*  Facebook has [FBLearner](https://code.fb.com/core-data/introducing-fblearner-flow-facebook-s-ai-backbone/)
* Google has [TFX](https://www.kdd.org/kdd2017/papers/view/tfx-a-tensorflow-based-production-scale-machine-learning-platform)
* Netflix has  [Notebook Data Platform](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233)
* Uber has [Michelangelo](https://eng.uber.com/michelangelo/)
* Twitter has [Cortex](https://blog.twitter.com/engineering/en_us/topics/insights/2018/ml-workflows.html)
* Airbnb has [Bighead](https://www.slideshare.net/databricks/bighead-airbnbs-endtoend-machine-learning-platform-with-krishna-puttaswamy-and-andrew-hoh)
 

















