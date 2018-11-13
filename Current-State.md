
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


***
Generate ML model using automated machine learning.  
![automated ML](https://docs.microsoft.com/en-us/azure/machine-learning/service/media/tutorial-auto-train-models/flow2.png)





