## Ubuntu 14.04 LTS

We're currently on 12.04.5 LTS which will be fine for a few more years (EOL is April 2017). However it'd be nice to update to 14.04 at some point. Hopefully this will not require many changes to the puppet configuration but would require a plan to either upgrade or replace the production servers.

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

## DNS

DNS is currently duplicated on loopia.se and pointhq.com which means we have multiple 'sources of truth' and the DNS records will update and propagate at different speeds. For better reliability we should have one single DNS host.

## Load Balancing
* Take into account the potential benefits of using load balancing
* [HAproxy](http://www.haproxy.org/) seems the best option
* About RSR: it is completely stateless, but we would need to move away images from local storage