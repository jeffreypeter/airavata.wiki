# Science Gateway Architecture

## Contribution

### 1. Containerize Airavata Module
- [Jira](https://issues.apache.org/jira/browse/AIRAVATA-2524) - https://issues.apache.org/jira/browse/AIRAVATA-2524
- [PR](https://github.com/apache/airavata/pull/127) - https://github.com/apache/airavata/pull/127

### 2. Kafka ELK Stack
- [Jira](https://issues.apache.org/jira/browse/AIRAVATA-2073) - https://issues.apache.org/jira/browse/AIRAVATA-2073
- [PR](https://github.com/apache/airavata/pull/139) - https://github.com/apache/airavata/pull/139


## Containerize Airavata Module
To improve availability, flexibility and CI efficiency can be improved by using container. Docker has adopted to containerize airavata. Docker makes it easier to create, deploy and run applications in containers. This can not only ensure the environment remains the same from development to production. Owing to the popularity of docker there is an increase in support for dockers in container provisioning services. Dockers can be integrated with provisioning systems such as Helios, Kubernetes and can also be provisioned through Ansible scripts.

**Technologies:** Docker, Docker-compose, Ansible

**Documentation:** [Build instructions](https://github.com/jeffreypeter/airavata/tree/develop/dev-tools/docker)

### Multi Instance Airavata using containers
[[/images/arch.png|Architecture]]

### Assignment 3
* Learnt the current implementation of the ansible scripts.
* Understood the underlying architecture of Airavata.
* Created the pilot Airavata middleware docker

### Assignment 4
* Have orchestrated the local build and setup of dockers (Middleware, MariaDB, Zookeeper, RabbitMQ) using docker-compose
* Explored the feasibility of using dockers in the production environment.  

### Future Implementation
* Provisioning of docker using Kubernetes or Ansible

## Log Aggregation Using Kafka-ELK stack
As Airavata has microservice architecture, the application would be greatly benefited by the centralized logging system. Currently, the logs are stored on the local machine. This makes it harder for debugging and analyzing issues. Logback logging framework supports Kafka appenders. Using this appender, the logs can be sent to Kafka through RPC calls. Kafka provides a coupling mechanism as well as a buffer for the logs. This logs can be pulled by the ELK stack for parsing and analyzing.

**Documentation:** [Build Instructions](https://github.com/jeffreypeter/airavata/wiki/Kafka-ELK-stack)

**Technologies:** Docker, Kafka, Ansible, Zookeeper, EKL Stack

[[/images/log.png|Architecture]]

### Assignment 5
- Understanding the Kafka implementation in airavata
- Understood basics of Kafka architecture
- Configured airavata to generate emit logs to Kafka
- Local Setup of Kafka.

### Assignment 6
- Kafka ELK integration is complete
- Configured airavata to emit logs which are collected by Kafka 
- With Logstash integration, these logs can be analyzed using Kibana

### Assignment 7
- Provisioned ELK & Kafka Docker using Ansible scripts

### Reference 
- https://github.com/ches/docker-kafka
- https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+09+-+How+to+setup+centralized+logging+for+Airavata