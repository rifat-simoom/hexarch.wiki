In order to track the flow of events among various microservices, distributed logging is a crucial component   
of microservices design. Applications are divided into smaller, independent services in a microservices environment,   
and these services interact with one another over a network. To obtain insights into the behavior and   
performance of the system, log data from each service must be gathered and examined.

Distributed tracking requires collecting log information from various services and consolidating it in one place.   
A logging framework that allows distributed tracing, like **ElasticSearch** and **Kibana**, is typically used to accomplish this.   
These frameworks offer APIs that enable programmers to instrument their applications to record trace data,   
which contains details about the system's requests and responses.

Distributed logging captures monitoring data from multiple services, allowing us to identify the root cause of problems  
and optimize the performance of the system as a whole. It also enables to watch the system in real-time   
and address problems as they come up.

Distributed logging, though, can also present some difficulties. For instance, the sheer amount of log data that   
microservices produce can be overwhelming, making it challenging to handle and analyze.   
Additionally, logging infrastructure must be dependable and scalable, which can be difficult to execute,   
in order to collect log data from numerous services.
---
In the Hexarch project, distributed logging is implemented with **ElasticSearch**, **Kibana**, and **SeriLog**.  
SeriLog is a logging framework that allows distributed tracing in .NET.  
ElasticSearch is a distributed, open-source search and analytics engine for all types of data.  
Kibana is an open-source data visualization plugin for ElasticSearch.

**SeriLog** can be installed with the following Nuget packages.
![serilog_packages.png](images/serilog_packages.png)  
*SeriLog Nuget packages*

After that, we can configure SeriLog in the Logging project like below.
![serilog_config.png](images/serilog_config.png)    
*https://github.com/rifat-simoom/hexarch/blob/master/src/BuildingBlocks/Logging/SeriLogger.cs*

Here you can find descriptions of some of the settings properties.  

* **Enrich.FromLogContext():** Enriches the log events with property values from the log context.   
This is useful for adding context-specific information to the logs.
* **Enrich.WithMachineName():** Enriches the log events by adding the name of the machine generating the logs.
* **WriteTo.Debug():** Log messages are sent to the Debug output. This can be useful during development.
* **WriteTo.Console():** Log messages are also sent to the Console.
* **WriteTo.Elasticsearch():** Log messages are sent to the specified Elasticsearch endpoint defined by **elasticUri**.

Inside the ElasticsearchSinkOptions:  
* **IndexFormat:** Defines the format of the index name in the Elasticsearch server.
* **AutoRegisterTemplate:** If set true, the sink will make sure a template is registered in the Elasticsearch server   
which matches the logs. This is used to optimize the Elasticsearch storage and search capabilities for logs.
* **NumberOfShards and NumberOfReplicas:** These options control how many shards and replicas the logs should be   
stored in on the Elasticsearch server.


**ElasticSearch** and **Kibana** can be installed using the following Docker files. More information about the installation is here:  [Getting Started](https://github.com/rifat-simoom/hexarch/wiki/GettingStarted)

![elastic_docker.png](images/elastic_docker.png)  
*https://github.com/rifat-simoom/hexarch/blob/master/docker-compose.yml*
 
![elastic_docker_override.png](images/elastic_docker_override.png)  
*https://github.com/rifat-simoom/hexarch/blob/master/docker-compose.override.yml*
 
Then proceed to  [http://localhost:9200/](http://localhost:9200/) to get to the **ElasticSearch** page.  
If you see the following screen, it means that ElasticSearch is up and running.  

![elastic_up](images/elastic_up.png)

 Use the following URL to see the logs of each microservice on **Kibana**.
> [http://localhost:5601/app/home#/](http://localhost:5601/app/home#/)

You can use default credentials to log in to Kibana.

> user: elastic  
> password: changeme

Once you log in, you can create your index like below. Define it like "hexarch*". You can get all logs starting with   
"hexarch" by putting * at the end.  

![kibana_create_index.png](images/kibana_create_index.png)  
*http://localhost:5601/app/management/kibana/indexPatterns/create*

After creating an index pattern you can view it here:
![kibana_index_display.png](images/kibana_index_display.png)  
*http://localhost:5601/app/management/kibana/indexPatterns/management/kibana/settings*  

By clicking the index you can display all log fields and refresh them.
![kibana_index_fields.png](images/kibana_index_fields.png)  
*Log fields*

Then click on the **Discover** button to see the logs of each microservice.

![kibana_up](images/kibana_up.png)

A process can from start to end can be tracked with the help of **CorrelationId**.  
A CorrelationId is a unique identifier that is added to a transaction as it enters a microservice-based system.  
This identifier is then passed along to each service that participates in the transaction. By including this identifier   
in the logs generated by each service, it becomes possible to trace the entire transaction across the entire system.  

In distributed logging, the use of CorrelationId aids in locating and resolving problems in a microservices design.  
It enables tracking of the transaction's path through various services, assisting in determining which system or   
service is responsible for the problem. This is particularly helpful in highly distributed environments where various services and   
systems may produce logs. Below you can see the **CorrelationId** field logged in Kibana.

![correlationId](images/correlationId.png)

### References

[ElasticSearch](https://www.elastic.co/guide/index.html)  
[Kibana](https://www.elastic.co/guide/en/kibana/8.6/index.html)  
[SeriLog](https://github.com/serilog/serilog/wiki/Configuration-Basics)