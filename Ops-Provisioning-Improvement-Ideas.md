## Install and use [RunDeck](http://rundeck.org/) for semi-automatic common tasks.
* Anything that is currently done from the commandline could go into RunDeck and therefore be run by anyone.
* Examples:
    * creating RSR base boxes
    * updating provisioning on environments
    * bootstrapping new nodes
    * updating system packages
    * deployment (fits better in RunDeck than TeamCity)

## Replace Tessera with Grafana

## Centralised Logging Aggregation
* [ELK stack](http://www.elasticsearch.org/webinars/elk-stack-devops-environment/) seems the best idea

## Better user management
* Currently all users go into a single manifest in puppet. Every user goes on every machine.
* Something complicated like LDAP may be useful but may be overkill
* A mildly better solution would be to include lists of users in the heira JSON config so that live machines get very few users.