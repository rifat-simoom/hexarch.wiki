To get started with this project, you will need to have .NET 7 and Databases installed on your local machine.   
Once you have those installed, follow these steps:  

The following tools will be needed to run the project

* [Rider](https://www.jetbrains.com/rider/) or [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)
* [.Net Core 7 or later](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
* [Docker Desktop](https://www.docker.com/products/docker-desktop)
* [DBeaver](https://dbeaver.io/)

1. Clone the repository to your local machine under /Hexarch directory
 ```console
git clone https://github.com/rifat-simoom/hexarch.git

```
2. Make sure Docker Desktop is running on your local machine.  
   Then run the following command on terminal at the root of the project to start the services on Docker:

 ```console 
 docker-compose -f docker-compose.yml -f docker-compose.override.yml up -d
```
 
6. In Docker Desktop you will be able to see the containers.   

![Docker desktop running containers](images/dockerdesktop_running_containers.png)

   You can also check the containers on terminal with the following command:  
```console
docker ps
```
![Docker ps command](images/docker_ps_command.png)   

7. Then you can see the swagger pages of the microservices.
  
> **Identity** Microservice [http://localhost:5001/swagger/index.html](http://localhost:5001/swagger/index.html)  

> **Assessment** Microservice [http://localhost:5003/swagger/index.html](http://localhost:5003/swagger/index.html) 
 
> **Account** Microservice [http://localhost:5005/swagger/index.html](http://localhost:5005/swagger/index.html)  

> **Subscription** Microservice [http://localhost:5007/swagger/index.html](http://localhost:5007/swagger/index.html)  

> **Payment** Microservice [http://localhost:5009/swagger/index.html](http://localhost:5009/swagger/index.html)  

> **Discount** Microservice [http://localhost:5010/swagger/index.html](http://localhost:5010/swagger/index.html)  

> **Notification** Microservice [http://localhost:5013/swagger/index.html](http://localhost:5013/swagger/index.html)  

> **Order** Microservice [http://localhost:5015/swagger/index.html](http://localhost:5015/swagger/index.html)     
  

* Use the following url to see the health status of each microservice  
**HealthCheck**  [http://localhost:5020/healthchecks-ui#/healthchecks](http://localhost:5020/healthchecks-ui#/healthchecks)    
Click on the **Expand All** button to see the details of the health status of each microservice.  

[//]: # (  ![health_check_expanded]&#40;images/health_check_expanded.png&#41;)

  ![health_check_collapsed](images/health_check_collapsed.png)     


* Proceed to  [http://localhost:9200/](http://localhost:9200/) to get to the **ElasticSearch** page.  
If you see the following screen, it means that ElasticSearch is up and running.  

![elastic_up](images/elastic_up.png)  

* Use the following url to see the logs of each microservice on **Kibana**.   
> [http://localhost:5601/app/home#/](http://localhost:5601/app/home#/)   

Use default credentials to login to Kibana.  

> user: elastic  
> password: changeme

Then click on **Discover** button to see the logs of each microservice.

![kibana_up](images/kibana_up.png)

* Also check the following url to see the **RabbitMq** management page.   
> [http://localhost:15672/](http://localhost:15672/)  

With the following credentials you can login to RabbitMq.:
> user: user  
> password: password

![rabbit_up](images/rabbit_up.png)
