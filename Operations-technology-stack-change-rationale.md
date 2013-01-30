Why change from provisioning BrowerID with [Puppet](https://puppetlabs.com/puppet/puppet-open-source/) to provisioning it with [Chef](http://www.opscode.com/chef/)? Why change from monitoring with the current monitoring stack to monitoring with [Zenoss](http://community.zenoss.org/index.jspa)?

# Background
In October 2011 puppet provisioning code for Browserid began being developed by PeteF. This puppet code was built on top of the existing puppet provisioning framework in use by Mozilla Services Operations that was started in May 2010 to provision Firefox Sync, at the time called Weave. The "weave" puppet code was built on top of a fork of the minimal existing puppet code developed by IT Infrastructure.

The current availability monitoring stack consists of a combination of :
* nagios plugins that monitor the mysql db health by querying mysql, running under [nagios](http://www.nagios.org/) which sends alerts
* simple nagios http checks against heartbeat URLs looking for http 200 response, running under nagios which sends alerts
* [logstash](http://logstash.net/) parsing [zeus load balancer](http://www.riverbed.com/us/products/stingray/) access logs and emitting [statsd](https://github.com/etsy/statsd/) metrics which are consumed by [cepmon](https://github.com/fetep/cepmon), a tool developed by PeteF to apply [esper](http://esper.codehaus.org/) processing and [complex event processing](http://en.wikipedia.org/wiki/Complex_event_processing) logic to these metrics, which is interrogated by a [nagios plugin of PeteF's](https://github.com/fetep/cepmon-nagios), running under nagios which sends alerts

The current performance monitoring stack cosists of :
* statsd metrics either being emitted by logstash or by browserid directly
* [graphite](https://github.com/graphite-project/graphite-web) consumes these statsd metrics and renders graphs of the data as well as passing the metrics to [carbon](https://github.com/graphite-project/carbon) to be stored on disk in a [whisper](https://github.com/graphite-project/whisper) data store.
* [pencil](https://github.com/fetep/pencil) assembles these graphite graphs into dashboards viewable on the web
