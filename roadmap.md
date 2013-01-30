 
***

# DRAFT Q1 roadmap
2/4
* 1/28 - 2/4 : roadmap defined and signed off
* 1/28 - 2/4 : technology stack justification written and shared

2/11
* 2/4 - 2/11 : chef server built and working

2/18
* 2/4 - 2/18 : completed a mini provisioning test and plan
* 2/11 - 2/18 : written the webhead chef provisioning logic

2/25
* 2/11 - 2/25 : written the zenoss server provisioning logic and have a running zenoss server
* 2/11 - 2/25 : established 1 region VPC with VPN to PHX1 and full security group logic in place replicating existing physical network
* 2/18 - 2/25 : written keysigner and swebhead chef provisioning logic

3/4
* 2/25 - 3/4 : written dbwriter and db chef provisioning logic
* 2/25 - 3/4 : have replicated nagios plugin monitoring in zenoss

3/11
* 2/25 - 3/11 : determined how to do log processing (logstash?) and pump data into zenoss
* 2/25 - 3/11 : migrated zeus logic into nginx and ELB
* 3/4 - 3/11 : written bigtent and squid proxy chef provisioning logic

3/18
* 3/4 - 3/18 : written auto provisioning logic to call AWS and spin up instances, assign them roles, and pass them to chef for provisioning
* 3/11 - 3/18 : moved master from PHX1 to region 1 AWS

3/25
* 3/18 - 3/25 : load tested/validated that region 1 is ready for prod traffic
* dynect is changed to balance between AWS region 1 and PHX1
* 3/11 - 3/25 : spun up region 2 AWS

4/1
* 3/25 - 4/1 : load tested/validated that region 2 is ready for prod traffic
* dynect is changed to balance between AWS region 1 and AWS region 2

4/30
* Final day to turn down servers at SCL2

## State at end of Q1:
* SCL, PHX gone
* in prod in 2 AWS regions
* runbooks for AWS deployments & core troubleshooting
* move stage to AWS
  * key differences: server localization & access
* monitoring: existing minus some cepmon rate-of-change monitors, implemented in zenoss
* alerting: existing minus cepmon-triggered stuff

# Q2 roadmap

## First month of Q2 (or end of Q1):
**Remaining tasks to get us to a truly highly available architecture, ready to graduate from beta:**

4/29
* Modify DB architecture to remove single point of failure (single write master)
  * This is *not* re-evaluating our choice of persistence. It's just making our existing architecture truly fault-tolerant and highly available.
* Add more performance monitoring to enable later platform improvements
  * There are many ways we could further scale. To make intelligent choices, we need to gather information about the performance and behavior of our servers.

## Beyond the first month
[Additional Operational Improvements](https://github.com/mozilla/identity-ops/wiki/Operational-Improvements-List)