# Assignment 7
**Issue:** [Jira](https://issues.apache.org/jira/browse/AIRAVATA-2073)

**Pull:** [PR](https://github.com/apache/airavata/pull/139)

## Status
- Completed the automation of setting up Kafka and ELK stack using Ansible

### Steps:
1. Check out the Kafka branch of Airavata 
```
git clone -b kafka https://github.com/jeffreypeter/airavata.git
```
2. Setup ansible-playbook on Centos 7 machine. [Installation](https://github.com/jeffreypeter/airavata/tree/kafka/dev-tools/ansible)
3. Add the following line in /etc/ansible/hosts. (Optional) instead of localhost IP of remote system can be provided but public key of your current machine should be added to the authorized key list(/home/{{user}}/.ssh/authorized_keys).
```
[test-servers]
localhost
```
4. Ensure that there is a "docker" group. As it is not created using ansible script
5. Go to ansible folder and run the following commands.
```
cd airavata/dev-tools/ansible
ansible-playbook kafka.yml --connection=local
ansible-playbook kafka.yml (optional - in case of remote system)
```
6. Testing in a new terminal
```
KAFKA_IP=$(docker inspect --format '{{ .NetworkSettings.IPAddress }}' kafka)
docker run --rm --interactive airavata/kafka kafka-console-producer.sh --topic test_all_logs --broker-list $KAFKA_IP:9092
```
7. Paste following in the same terminal to send message to Kafka
```
{"serverId":{"serverId":"149.165.169.78","hostName":"149.165.169.78","version":"airavata-0.16-1163-gbea07df","roles":["all"]},"message":"Listening to Profile Service Server clients ....","timestamp":"2017-11-14T02:42:49.373Z","level":"INFO","loggerName":"org.apache.airavata.service.profile.server.ProfileServiceServer","mdc":{},"threadName":"Thread-25"}
```
8. Open Browser - http://localhost:5601
9. Create index and choose timestamp. THe resulting parsed log can be seen on the "Discover" Section.


## Progress for & 6
**Issue:** [Jira](https://issues.apache.org/jira/browse/AIRAVATA-2073)

**Documentation:** [README.md](https://github.com/jeffreypeter/airavata/tree/kafka/dev-tools/docker/kafka)

### Current Status
**13/10/2017**
- Kafka ELK integration is complete
- Configured airavata to emit logs which are collected by Kafka 
- With Logstash integration, these logs can be analyzed using Kibana

## **Assignment 5**
**06/10/2017**
- Configured airavata to generate emit logs to Kafka
- Local Setup of Kafka.

**30/10/2017**
- Understanding the Kafka implementation in airavata
- Understood basics of Kafka architecture

### Reference 
- https://github.com/ches/docker-kafka
- https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+09+-+How+to+setup+centralized+logging+for+Airavata


 

