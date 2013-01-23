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