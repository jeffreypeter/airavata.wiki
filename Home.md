# Project 3 - Dockerization of Airavata
**Issue:** [Jira](https://issues.apache.org/jira/browse/AIRAVATA-2524)
### Current Status:
**10/02/2017**
* Have dockerized middleware java components.
* Implemented developing **docker-compose** component for aiding rapid development.
* Exploring Docker-swam for multi-host deployment and management.

**09/25/2017**
* Understood current ansible Scripts of airavata.

### Testing
1. Check out my current Repository
```
git clone https://github.com/jeffreypeter/airavata.git
```
2. Move to the Docker folder
```
cd airavata/dev-tools/docker/
```
3. Execute Docker Compose testing
```
(optional - can be skipped if docker-compose already installed)
sudo curl -L https://github.com/docker/compose/releases/download/1.16.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```
```
docker-compose up
```

