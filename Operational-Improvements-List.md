These are unordered possible improvements we could prioritize into the roadmap in the future. Some are sort of duplicates of the others.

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