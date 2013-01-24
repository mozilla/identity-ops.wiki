## Q1 roadmap

2/4
* 1/28 - 2/4 : chef server built and working
* 1/28 - 2/4 : completed a mini provisioning test and plan

2/11
* 2/4 - 2/11 : written the webhead chef provisioning logic
* 2/4 - 2/11 : written the zenoss server provisioning logic and have a running zenoss server

2/18
* 2/4 - 2/18 : established 1 region VPC with VPN to PHX1 and full security group logic in place replicating existing physical network
* 2/11 - 2/18 : written keysigner and swebhead chef provisioning logic
* 2/11 - 2/18 : have replicated nagios plugin monitoring in zenoss

2/25
* 2/18 - 2/25 : written dbwriter and db chef provisioning logic
* 2/18 - 2/25 : determined how to do log processing (logstash?) and pump data into zenoss

3/4
* 2/18 - 3/4 : migrated zeus logic into nginx and ELB
* 2/25 - 3/4 : written bigtent and squid proxy chef provisioning logic
* 2/25 - 3/4 : written auto provisioning logic to call AWS and spin up instances, assign them roles, and pass them to chef for provisioning

3/11
* 3/4 - 3/11 : spun up region 2 AWS
* 3/4 - 3/11 : moved master from PHX1 to region 1 AWS
* 3/4 - 3/11 : load tested/validated that region 1 is ready for prod traffic
* dynect is changed to balance between AWS region 1 and PHX1

3/18
* 3/11 - 3/18 : load tested/validated that region 2 is ready for prod traffic
* dynect is changed to balance between AWS region 1 and AWS region 2

### State at end of Q1:
* SCL, PHX gone
* in prod in 2 AWS regions
* runbooks for AWS deployments & core troubleshooting
* move stage to AWS
  * key differences: server localization & access
* monitoring: existing minus some cepmon rate-of-change monitors, implemented in zenoss
* alerting: existing minus cepmon-triggered stuff

## First month of Q2 (or end of Q1):
**Remaining tasks to get us to a truly highly available architecture, ready to graduate from beta:**

4/29
* Modify DB architecture to remove single point of failure (single write master)
  * This is *not* re-evaluating our choice of persistence. It's just making our existing architecture truly fault-tolerant and highly available.
* Add more performance monitoring to enable later platform improvements
  * There are many ways we could further scale. To make intelligent choices, we need to gather information about the performance and behavior of our servers.

## Possible future changes

### These are unordered possible improvements we could prioritize into the roadmap in the future. Some are sort of duplicates of the others.

* Backup DNS provider
  * Currently our single DNS provider is a single point of failure
* Continuous integration/release engineering
  * One tool to handle unit testing and selenium testing new PRs, building RPMs, and deploying built artifacts to a managed environment.
* Extract compute jobs/PHX1 as compute cluster
* Monitoring improvements
  * Deep synthetic
  * Derivative/rate of change
  * Event correlation
* Auto scale
  * Adding additional nodes quickly, whether manually or programmatically in response to additional load
* CDN
* Gomez/Catchpoint/Watchmouse
* Automate disaster failover via automatic new AWS region provisioning
* Evaluate scaling approaches
  * Need moar data to do this logically
* Chaos monkey in test environment
  * Break stuff, verify that alerting monitors fire, verify that app fails as expected
* Find good email provider
* Log aggregation
* Bring up AWS region 3