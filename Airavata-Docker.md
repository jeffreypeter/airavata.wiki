# Dockerization of Airavata
**Issue:** [Jira](https://issues.apache.org/jira/browse/AIRAVATA-2524)


**Pull:** [PR](https://github.com/apache/airavata/pull/127)


**Technologies:** Docker, Docker-compose

### Current Status
**16/02/2017**
* Have orchestrated the local build and setup of dockers(Middleware, MariaDB, Zookeeper, RabbitMQ)
* Have explored the feasibility of using dockers in the production environment.  

**Next Milestone:** Fixing warning runtime warnings and errors. Automate Service Discovery.

**10/02/2017**
* Have dockerized middleware java components.
* Implemented developing **docker-compose** component for aiding rapid development.
* Exploring Docker-swam for multi-host deployment and management.

**09/25/2017**
* Understood current ansible Scripts of airavata.

### Blocked - Clarification needed:
1. Configuration for the creation of Exchanges on rabbitmq? (ApiServer fails to connect with docker rabbitmq) 
Tested the docker rabbitmq with a java rabbitmq client - it worked. 
2. [ERROR] Security Manager class could not be found.(org.apache.airavata.service.security.SecurityManagerFactory.getSecurityManager)

### Testing
1. Check out my current Repository
```
git clone https://github.com/jeffreypeter/airavata.git
git checkout develop
```
2. Move to the Docker folder
```
cd airavata/dev-tools/docker/
```
3. (Optional) Installation of docker-compose.
```sh
sudo curl -L https://github.com/docker/compose/releases/download/1.16.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```
4. Docker Compose testing
```
docker-compose up -d
(or) 
docker-compose up
```
### Output
Build should be successful.
