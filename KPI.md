# Key Performance Indicators (KPI)

### Contents
1. [Onprem](#Onprem)  
       1. [Alerts](#alert-instances)  
       2. [Anomalies](#raw-anomalies-per-rollup)  
       3. [Metrics](#eps-events-per-second)  
       4. [Composites](#number-of-composites)  
2. [SaaS](#SaaS)
***

## Onprem
### Users
The number of users created within the platform

***Effective Range: no limit***

**Impact**: Informative only, but as number of users increase so does the possibility of stress on services within the platform during concurrent activities

```mongo anodot --quiet --eval "db.users.count()"```
***

### Alert Instances
The number of alerts triggered within the platform

***Effective Range: 0 < per day < 10***

**Impact**: If index becomes too large this could crash ES, can cause delays in processing if upper threshold is breached

```GET elasticsearch-client:9200/alerts_$customer_id/_count```
***
### Configured Alerts
The number of alerts created within the platform

***Effective Range: 0 - 200*** (monitor delta)

Impact: Need to monitor delta to determine if too many alerts are being created causing a  rise in alert instances

```cqlsh -e "select count(*) from events.configuration"```
***
### Simulator Latency
The delay impact of running simulation during alert creation within the user interface

***Effective Range: < 10 secs***

Impact: Timeouts and refresh errors seen in the User Interface

```Work In Progress```
***
### Alert Bounce/Error Counts
Alerts are not sent correctly to the recipient causing a bounce or errors with regards to the processing of the alert itself

***Effective Range: < 5***

Impact: Platform is encountering errors sending alerts after processing which could lead missed notifications and a failure to address issues in a timely manner 

```kubectl logs deploy/anodot-onprem-smtp | egrep -i "\"ERROR\" | wc -l```
***
### Feedback Good/Bad
Provides user experience metrics in regards to usefulness of the alerts the customer has created

***Effective Range: > 0 (monitor delta) ***

Impact: Could indicate user is not gaining enough value or insight from alerts

```Work in Progress```
***

### Raw Anomalies (_per rollup_)
Lists the amount of anomalies currently identified for each type of rollup (1 min, 5 min, hourly, daily, weekly) This also depends on stating rollup range for the customer data

***Effective Range: > 0***

Impact: If anomalies are not present this can indicate a problem with the data itself, the ingestion rate, or our evaluation process.

```curl -X GET "elasticsearch-client:9200/_cat/indices"```
***
### Group Anomalies (_per rollup_)
Provides stats on count, scoring, and duration for grouped anomalies built via correlation within the platform

***Effective Range: > 0***

Impact:  Low counts can indicate possible problems with correlation analysis

```curl -s -X GET elasticsearch-client:9200/_all/anomaly/_search -d <group query expressesions>```

***
### Anomaly Index Size
Lists the current size of anomaly index table in Elasticsearch

***Effective Range: < 1 gb per index (single node)***

Impact:  Possible Out of Memory (OOM) conditions within Elasticsearch if index grows beyond 1 gb

```curl -X GET "elasticsearch-client:9200/_cat/indices"```
***

### Histogram Score
Provides counts of anomalies significance scores based on ranges of 0-100 by 10  

***Effective Range: no large outliers in any scoring category***

Impact:  can indicate adjustments are required to the scoring models within the platform

```curl -s -X GET elasticsearch-client:9200/_all/anomaly/_search -d <group query expressesions>```
***

### Search Anomalies Latency
Point in time p50, p75, p99, p999 latency values for searching anomalies within the provided metric samples

***Effective Range: ???***

Impact:  

```Anodot API (what=search_anomaly_latency stat=p* role=arnold-detection```
***

### Insert Anomalies Latency
Point in time p50, p75, p99, p999 latency values for detecting anomalies within the provided metric samples

***Effective Range: ???***

Impact:  

```Anodot API (what=search_anomaly_latency stat=p* user_id=<customer id>```
***

### Kafka Lag
Indicates how many records Kafka consumer still has to process in order to be completely caught up with producer

***Effective Range: < 10k messages***

Impact:  Consumer is stuck in processing causing delays in data flows to the user interface

```kafka-consumer-groups --describe --zookeeper kafka-zookeeper:2181 --group anodotd ```
***

### Failed Detection Tasks
Lists current rate of failures in the anomaly detection processes within the platform 

***Effective Range: > 5***

Impact: Indicates possible services issues or communication between services issues  

```Anodot API (what=failed tasks, role=arnold_detection)```
***

### EPS (Events Per Second)
Indicates the amount of processing the Anodot platform is ingesting over time

***Effective Range: < 80% of Customer Defined Threshold***

Impact: If this threshold is breached the platform will begin to throttle down ingesting rates which could have negative impact on current metric analysis 

```Anodot API (what=API-RPM-Anodot, Sum Series and Scale to secs)```
***

### Anodotd Queue Size
Provides a count of per rollup point in time queue size value for processing

***Effective Range < 100K***

Impact: Can delay the processing of metrics thus impacting real time alerting and time series analysis

```Anodot API (what=queue_size, rollup=*, server=current anodotd pod)```
***

### Metrics Indexed

Count of current metrics retained within Elasticsearch. This count includes both active and inactive metrics 

***Effective Range: < 250 K (per instance)***

Impact: Too many metrics can cause degradation in metric and anaomaly queries as well as indicate KPI is too loosely defined

```curl -X GET "elasticsearch-client:9200/_cat/indices" | grep $customer_id```
***

### Metric Index Size
Lists the current size of anomaly index table in Elasticsearch 

***Effective Range: < 1 gb***

Impact:  Possible Out of Memory (OOM) conditions within Elasticsearch if index grows beyond 1 gb

```curl -X GET "elasticsearch-client:9200/_cat/indices" | grep $customer_id```
***

### Metrics Cached 
Count of current metrics actively used within Anodot services 

***Effective Range: < 80% of Customer Defined Threshold***

Impact: When this value is breached metrics will be dropped from the platform and can lead to inaccurate results with anomaly detection   

```Anodot API (what=metrics user_id=<customer id>)```
***

### Cassandra Samples (_per rollup_)
Provides percentile rank for 50%, 99%, Max of SSTables, read and write latency values, partition size, and cell counts

***Effective Range: ss_table < 3, write latency < 1,< read latency <1 for p75***

Impact:  Slow processing time in cassandra will impact the user interface most analysis functions

```kubectl exec -it cassandra-0 -c cassandra -- nodetool cfhistograms <rollup type> rollup```
***

### Metric Search Latency
Provides single point in time search latency within several of the core services within the Anodot platform 

***Effective Range: < 0.30***

Impact: can produce very slow repsonse times with the user interface and constat refresh alerts

```Anodot API (what=search_metric_latency interval=last_15m search=NOT correlations userid=<customer id>```
***

### Samples Fetch Latency

```Work In Progress```
***

### Samples Insert Latency

```Work In Progress```
***

### Concurrent Searches/Users
Provides p50, p75, p99, and p999 statistics for concurrent requests within the platform

***Effective Range: < 10***

Impact:  Can put an overall resource strain on the platform causing issues in different services and functionality of user iterface 

```Anodot API (what=execute_concurrent_requests stat=p* server=<anodotd webapp pod>```
***

### Out of Order Metrics (ooo)
Determines the rate of metrics coming into the platform that are not in time series order

***Effective Range: < 1% of EPS***

Impact:  Vitale to metric visualization and the establishment of meaningful baselines 

```Anodot API (what=ooo_samples interval=last_15m user_id=<customer id>)```
***

### Number of Composites
Indicates the number of composites (combined metrics) created by the customer

***Effective Range: > 0 (monitor delta)***

Impact:  Verifies customer is creating and using composite capabilities within the application platform

```Anodot API (mtype=composites)```
***

### Composite Sample Rate
Provides indication of the rate of the creation of composite samples within the Anodot Platform

***Effective Range: < 1***

Impact:  Can indicate the creation of too many composites within the plaform which will eventually lead to stress in other services

```Anodot API (what=samples_rate interval=last_15m user_id=<customer id>```
***

### Composite Sample Latency
Provides point in time p50, p75, p99, and p999 statistics for composite sample creation within the platform

***Effective Range: < 100***

Impact:  Indicates possible issues with creating too complex of composite metrics

```Anodot API (what=submitter_latency stat=p* server=<composite pod>)```

***
### Deployment Logs - Error Category Counts
need definition

***Effective Range: < 10 in each error category per deployment***

Impact: 

```kubectl logs --since 24h deploy/<service> | egrep <types> | egrep -v "INFO|WARN|graphite" | wc -l```

```types: "ERROR", ^java, failed:```

***

## SaaS

### EPS Rate (Events per Second)

need definition

***Alert Threshold: 50% drop***

Severity: High

Impact: 

Components: ```anodotd``` ```nginx``` ```cassandra```

***

### Composite Sample Rate 

need definition

***Alert Threshold: 50% drop***

Severity: High

Impact: 

Components: ```composite``` ```alerts``` 

***

### Index Rate

need definition

***Alert Threshold: 50% drop***

Severity: High

Impact: 

Components: ```alerts``` ```anomolies``` 

***

### Latency UI + API

need definition

***Alert Threshold: 30% drop***

Severity: High

Impact: 

Components: ```user interface``` ```anodotd``` 

***

### Lost Sample Rate

need definition

***Alert Threshold: > 0***

Severity: High

Impact: 

Components: ```anodotd``` ```cassandra``` 

***

### Stop Sending Metrics to S3

need definition

***Alert Threshold: > 3-4 hr gap***

Severity: Medium

Impact: 

Components: ```anodotd``` ```fluentd``` 

***

### Eviction From Metrics Cache 

need definition

***Alert Threshold: > 0***

Severity: High

Impact: 

Components: ```anodotd```

***

### Error 5xx/4xx 

need definition

***Alert Threshold: 50% increase***

Severity: Medium

Impact: 

Components: ```anodotd```

***

### Kafka Partition Consumption Rate 

need definition

***Alert Threshold: = 0***

Severity: High

Impact: 

Components: ```cross system```

***

### Redis Failures 

need definition

***Alert Threshold: > 0 for +30 mins***

Severity: High

Impact: 

Components: ```composite``` ```alerts```

[Top](#key-performance-indicators-kpi)


