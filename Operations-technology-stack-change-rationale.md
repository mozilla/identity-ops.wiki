Why change from provisioning BrowerID with [Puppet](https://puppetlabs.com/puppet/puppet-open-source/) to provisioning it with [Chef](http://www.opscode.com/chef/)? Why change from monitoring with the current monitoring stack to monitoring with [Zenoss](http://community.zenoss.org/index.jspa)?

# Background
In October 2011 puppet provisioning code for Browserid began being developed by PeteF. This puppet code was built on top of the existing puppet provisioning framework in use by Mozilla Services Operations that was started in May 2010 to provision Firefox Sync, at the time called Weave. The "weave" puppet code was built on top of a fork of the minimal existing puppet code developed by IT Infrastructure.

The current availability monitoring stack consists of a combination of :
* nagios plugins that monitor the mysql db health by querying mysql, running under [nagios](http://www.nagios.org/) which sends alerts
* simple nagios http checks against heartbeat URLs looking for http 200 response, running under nagios which sends alerts
* [logstash](http://logstash.net/) parsing [zeus load balancer](http://www.riverbed.com/us/products/stingray/) access logs and emitting [statsd](https://github.com/etsy/statsd/) metrics which are consumed by [cepmon](https://github.com/fetep/cepmon), a tool developed by PeteF to apply [esper](http://esper.codehaus.org/) processing and [complex event processing](http://en.wikipedia.org/wiki/Complex_event_processing) logic to these metrics, which is interrogated by a [nagios plugin of PeteF's](https://github.com/fetep/cepmon-nagios), running under nagios which sends alerts

The current performance monitoring stack consists of :
* statsd metrics either being emitted by logstash or by browserid directly
* [graphite](https://github.com/graphite-project/graphite-web) consumes these statsd metrics and renders graphs of the data as well as passing the metrics to [carbon](https://github.com/graphite-project/carbon) to be stored on disk in a [whisper](https://github.com/graphite-project/whisper) data store.
* [pencil](https://github.com/fetep/pencil) assembles these graphite graphs into dashboards viewable on the web

# Provisioning
## Node classification and role definition
Puppet classifies hosts using [external node classifiers](http://docs.puppetlabs.com/guides/external_nodes.html). This enables you to develop your own integration between puppet and an existing inventory system or homegrown host-to-function mapping datastore. Puppet Enterprise also includes a graphical web UI driven ENC. Our ENC is a homegrown perl script that is difficult to maintain and uses host name munging to determine node classification. 

Chef provides a role based host classification system that enables for the grouping of nodes into roles after which point all management is done to the roles instead of the nodes. This role classification information is stored in the Chef server along with the other datastores. To continue with our installation of Puppet would require either continuing to use our current homegrown ENC or to migrate to using a different one we either developed or acquired.

## Search
In Puppet, during a puppet agent run, the data that is available to the agent are the current [facter](https://puppetlabs.com/puppet/related-projects/facter/) facts about the system as well as the data contained in the manifests that apply to that node. Puppet can be architected to use [exported resources](http://docs.puppetlabs.com/guides/exported_resources.html) if it has [stored configurations](http://projects.puppetlabs.com/projects/1/wiki/Using_Stored_Configuration) enabled, allowing one hosts puppet agent run influence another hosts future puppet agent runs. This effectively enables you to make data on one host available to another host. 

In Chef, during a chef client run, all data from all hosts is available to the client through Chef's indexed search functionality. This means that all discovered [ohai](http://wiki.opscode.com/display/chef/Ohai) information for all hosts as well as all data generated from every hosts chef client run is available to every chef client. This "pull" model for data instead of the "push" model in puppet enables more rapid development of config management logic that requires interaction of entire tiers of hosts (e.g. A host discovering what other hosts of it's role are, and if they are currently available and ready to take traffic to know if it should stay available or if it's allowed to go down for maintenance). To achieve this in puppet we would need to begin using exported resources and begin using stored configurations, at which point we would need to call out each piece of data we want to share from one host to another.

## Dependencies
Puppet manifests are an unordered collection of asserted "types" (e.g. a file to be delivered to a client, a package to be installed, a service to be started). Each type should have a dependency or relationship defined for any "types" that should be interpreted and applied before it (e.g. an assertion to start a service should depend on the package that installs the service). In the absence of dependencies, Puppet applies the types in a non-deterministic order. 

Chef recipes are ordered ruby code which create declarative resources. Dependency is indicated through order. Our current puppet manifests are missing dependency assertions in many places, and until all dependencies that exist are indicated in the manifests we will continue to have non-deterministic execution order. With physical long lived hosts, as we have currently, this problem is masked by the fact that typically a host will eventually converge to it's correct state after a number of puppet runs, failing fewer and fewer times each run. To run in the cloud with short lived ephemeral instances using Puppet we would need to modify all existing manifests to represent all dependency information that's missing so that a host would converge in a single puppet run.

## DSL
Puppet manifests are written in the Puppet [DSL](http://en.wikipedia.org/wiki/Domain-specific_language). The manifests create a graph of dependent resources which the PuppetMaster then compiles into a catalog which it sends to the agent. Introducing functionality to manifests beyond what's made available by Puppet can be done but is difficult. 

Chef recipes are pure ruby with additional functionality made available through the Chef DSL. Extending Chef functionality is consequently simple and intuitive since, at all times, the entire Ruby language is available for use.

## Environments
The design pattern currently used to localize our application configurations delivered by Puppet is that for each file which has different values based on it's environment (e.g. the database user and password in staging is different than in production) a separate file is created with a ".ENVIRONMENTNAME" suffix to indicate it's environment. These are then referenced in the manifest based on the environment of the node. This makes maintaining the configuration files difficult as changes which apply to all environments must go in all files and promoting changes from staging to production requires manual copy and paste adaptation from one file to another. 

Chef natively understands the concept of environment and has localization of attributes per environment built in. This enables managing localization differences between environment in structured data as opposed to embedded in multiple files or in hand built logic in manifests.

# Monitoring
## Availability and Performance monitoring : Unified or Separate
In our current monitoring setup, in order to establish a new data point which we'd like to both visualize in graphs and record as well as alert on when it exceeds some threshold, you must create the data point, the graph, the cepmon threshold and the nagios alert in four different places in four different syntaxes (logstash config, pencil config, cepmon config, nagios configs). There also exists no binding between that data point in the web interface of the performance monitoring (graphite/pencil) and the web interface of the availability monitoring (nagios) for the same data point. This means any annotation in one interface (e.g. an indication that the source of a given data point is undergoing maintenance) is not available in the other. Maintenance schedules recorded in nagios is not visible in graphite/pencil.

Zenoss is a monitoring framework which provides a unified interface to both performance and availability monitoring. The same interface shows the event generated by a data point exceeding thresholds, the alerts that were triggered by a given event meeting alert requirements and the graph of that data point over time. Data points are added in one location in one syntax.

## Hierarchical Application of Templates to Hosts
Our current monitoring system sees each different data point as a discrete unrelated object. By convention we group data points into statsd namespaces to imply relationships. However, none of the consumers of the statsd data (graphite/pencil, cepmon) understand the relationships implied by the statsd naming conventions. All grouping of data points for purposes of visualizing them together or ease of management is done by hand (pencil dashboard configs, nagios service groups).

Zenoss applies data point, threshold and data visualization configuration in templates which are applied to hierarchal groups. These groups allow you to apply a template once to a group of devices and begin gathering data and alerting on those new data points for all devices at that point in the hierarchy and below. This makes it very easy to manage the relationship between what data points you want to monitor and the what devices you want to monitor those data points on.

## Synthetic Monitoring
