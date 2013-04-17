This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0412 : Production bigtent running browserid-bigtent-0.2013.01.17-17.el6_114414.x86_64.rpm
```
instances
{u'i-04667b36': {'Name': u'identity-prod-prod-dbread-univ',
                 'private_ip_address': u'10.148.37.14'},
 u'i-78607d4a': {'Name': u'identity-prod-prod-dbread-univ',
                 'private_ip_address': u'10.148.35.29'},
 u'i-80d7ceb2': {'Name': u'identity-prod-prod-webhead-0412',
                 'private_ip_address': u'10.148.35.202'},
 u'i-86d7ceb4': {'Name': u'identity-prod-prod-keysign-0412',
                 'private_ip_address': u'10.148.37.175'},
 u'i-8ad7ceb8': {'Name': u'identity-prod-prod-dbwrite-0412',
                 'private_ip_address': u'10.148.35.207'},
 u'i-8ed7cebc': {'Name': u'identity-prod-prod-bigtent-0412',
                 'private_ip_address': u'10.148.37.232'},
 u'i-92d7cea0': {'Name': u'identity-prod-prod-proxy-0412',
                 'private_ip_address': u'10.148.35.151'},
 u'i-96d7cea4': {'Name': u'identity-prod-prod-proxy-0412',
                 'private_ip_address': u'10.148.33.73'},
 u'i-acd7ce9e': {'Name': u'identity-prod-prod-admin-0412',
                 'private_ip_address': u'10.148.32.88'},
 u'i-e24d50d0': {'Name': u'identity-prod-prod-db-univ',
                 'private_ip_address': u'10.148.33.176'},
 u'i-f0d7cec2': {'Name': u'identity-prod-prod-bigtent-0412',
                 'private_ip_address': u'10.148.33.168'},
 u'i-f2d7cec0': {'Name': u'identity-prod-prod-bigtent-0412',
                 'private_ip_address': u'10.148.35.220'}}
load balancers
{u'browserid-org-0412': {'dns_name': u'browserid-org-0412-1848803836.us-west-2.elb.amazonaws.com',
                         'instances': []},
 u'bt-login-persona-org-0412': {'dns_name': u'bt-login-persona-org-0412-1871203801.us-west-2.elb.amazonaws.com',
                                'instances': [{'Name': u'identity-prod-prod-bigtent-0412',
                                               'id': u'i-8ed7cebc',
                                               'private_ip_address': u'10.148.37.232'},
                                              {'Name': u'identity-prod-prod-bigtent-0412',
                                               'id': u'i-f0d7cec2',
                                               'private_ip_address': u'10.148.33.168'},
                                              {'Name': u'identity-prod-prod-bigtent-0412',
                                               'id': u'i-f2d7cec0',
                                               'private_ip_address': u'10.148.35.220'}]},
 u'dbwrite-0412': {'dns_name': u'internal-dbwrite-0412-1846556457.us-west-2.elb.amazonaws.com',
                   'instances': [{'Name': u'identity-prod-prod-dbwrite-0412',
                                  'id': u'i-8ad7ceb8',
                                  'private_ip_address': u'10.148.35.207'}]},
 u'keysign-0412': {'dns_name': u'internal-keysign-0412-81970408.us-west-2.elb.amazonaws.com',
                   'instances': [{'Name': u'identity-prod-prod-keysign-0412',
                                  'id': u'i-86d7ceb4',
                                  'private_ip_address': u'10.148.37.175'}]},
 u'persona-org-0412': {'dns_name': u'persona-org-0412-325274653.us-west-2.elb.amazonaws.com',
                       'instances': [{'Name': u'identity-prod-prod-webhead-0412',
                                      'id': u'i-80d7ceb2',
                                      'private_ip_address': u'10.148.35.202'}]},
 u'proxy-0412': {'dns_name': u'internal-proxy-0412-664847413.us-west-2.elb.amazonaws.com',
                 'instances': [{'Name': u'identity-prod-prod-proxy-0412',
                                'id': u'i-96d7cea4',
                                'private_ip_address': u'10.148.33.73'},
                               {'Name': u'identity-prod-prod-proxy-0412',
                                'id': u'i-92d7cea0',
                                'private_ip_address': u'10.148.35.151'}]}}
instance_ip_list
u'10.148.37.14 10.148.37.232 10.148.35.207 10.148.35.151 10.148.33.176 10.148.35.29 10.148.35.220 10.148.35.202 10.148.33.73 10.148.37.175 10.148.33.168 10.148.32.88'
```

# Stack 0409 : Staging full stack
* w-anosrep-org-0409-665401344.us-west-2.elb.amazonaws.com
 * login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.185
* w-login-anosrep-org-0409-435976110.us-west-2.elb.amazonaws.com
 * static.login.anosrep.org
 * verifier.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.185
* diresworb-org-0409-1884788485.us-west-2.elb.amazonaws.com
 * diresworb.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.185
* keysign
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.27.98
* dbwrite
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.25.181 10.148.29.150
* bt-login-anosrep-org-0409-233098278.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.7
* internal-dbread-univ-1694419517.us-west-2.elb.amazonaws.com
 * desired_capacity : 3
 * instance type : m1.large
 * example instance : 10.148.29.40
* 10.148.27.92
 * DB Master
 * desired_capacity : 1
 * instance type : m1.large
 * example instance : 10.148.27.92
* ssh : root@50.112.184.50

# Stack 0416 : Staging stack for load testing
```
instances
{u'i-314fac04': {'Name': u'identity-dev-stage-dbwrite-0416',
                 'private_ip_address': u'10.148.25.39'},
 u'i-6c12005e': {'Name': u'identity-dev-stage-db-univ',
                 'private_ip_address': u'10.148.27.92'},
 u'i-96405da4': {'Name': u'identity-dev-stage-dbread-univ',
                 'private_ip_address': u'10.148.25.68'},
 u'i-c148abf4': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.25.197'},
 u'i-c348abf6': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.25.199'},
 u'i-c548abf0': {'Name': u'identity-dev-stage-dbwrite-0416',
                 'private_ip_address': u'10.148.29.200'},
 u'i-c748abf2': {'Name': u'identity-dev-stage-bigtent-0416',
                 'private_ip_address': u'10.148.25.228'},
 u'i-cd48abf8': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.25.198'},
 u'i-cf48abfa': {'Name': u'identity-dev-stage-dbwrite-0416',
                 'private_ip_address': u'10.148.27.21'},
 u'i-d148abe4': {'Name': u'identity-dev-stage-bigtent-0416',
                 'private_ip_address': u'10.148.27.43'},
 u'i-d748abe2': {'Name': u'identity-dev-stage-keysign-0416',
                 'private_ip_address': u'10.148.25.22'},
 u'i-d948abec': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.27.210'},
 u'i-db48abee': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.27.211'},
 u'i-dd48abe8': {'Name': u'identity-dev-stage-proxy-0416',
                 'private_ip_address': u'10.148.25.24'},
 u'i-df48abea': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.27.209'},
 u'i-e0415cd2': {'Name': u'identity-dev-stage-dbread-univ',
                 'private_ip_address': u'10.148.29.40'},
 u'i-e148abd4': {'Name': u'identity-dev-stage-proxy-0416',
                 'private_ip_address': u'10.148.27.139'},
 u'i-e348abd6': {'Name': u'identity-dev-stage-keysign-0416',
                 'private_ip_address': u'10.148.27.120'},
 u'i-e748abd2': {'Name': u'identity-dev-stage-bigtent-0416',
                 'private_ip_address': u'10.148.29.83'},
 u'i-ed48abd8': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.29.121'},
 u'i-ef48abda': {'Name': u'identity-dev-stage-webhead-0416',
                 'private_ip_address': u'10.148.29.120'},
 u'i-f548abc0': {'Name': u'identity-dev-stage-admin-0416',
                 'private_ip_address': u'10.148.24.137'}}
bastion_ip
u'50.112.190.107'
load balancers
{u'bt-login-anosrep-org-0416': {'dns_name': u'bt-login-anosrep-org-0416-564125982.us-west-2.elb.amazonaws.com',
                                'instances': [{'Name': u'identity-dev-stage-bigtent-0416',
                                               'id': u'i-c748abf2',
                                               'private_ip_address': u'10.148.25.228'},
                                              {'Name': u'identity-dev-stage-bigtent-0416',
                                               'id': u'i-d148abe4',
                                               'private_ip_address': u'10.148.27.43'},
                                              {'Name': u'identity-dev-stage-bigtent-0416',
                                               'id': u'i-e748abd2',
                                               'private_ip_address': u'10.148.29.83'}]},
 u'dbwrite-0416': {'dns_name': u'internal-dbwrite-0416-1643306492.us-west-2.elb.amazonaws.com',
                   'instances': [{'Name': u'identity-dev-stage-dbwrite-0416',
                                  'id': u'i-314fac04',
                                  'private_ip_address': u'10.148.25.39'},
                                 {'Name': u'identity-dev-stage-dbwrite-0416',
                                  'id': u'i-c548abf0',
                                  'private_ip_address': u'10.148.29.200'},
                                 {'Name': u'identity-dev-stage-dbwrite-0416',
                                  'id': u'i-cf48abfa',
                                  'private_ip_address': u'10.148.27.21'}]},
 u'diresworb-org-0416': {'dns_name': u'diresworb-org-0416-260143589.us-west-2.elb.amazonaws.com',
                         'instances': [{'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-c148abf4',
                                        'private_ip_address': u'10.148.25.197'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-c348abf6',
                                        'private_ip_address': u'10.148.25.199'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-cd48abf8',
                                        'private_ip_address': u'10.148.25.198'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-d948abec',
                                        'private_ip_address': u'10.148.27.210'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-db48abee',
                                        'private_ip_address': u'10.148.27.211'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-df48abea',
                                        'private_ip_address': u'10.148.27.209'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-ed48abd8',
                                        'private_ip_address': u'10.148.29.121'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-ef48abda',
                                        'private_ip_address': u'10.148.29.120'}]},
 u'keysign-0416': {'dns_name': u'internal-keysign-0416-1944512658.us-west-2.elb.amazonaws.com',
                   'instances': [{'Name': u'identity-dev-stage-keysign-0416',
                                  'id': u'i-d748abe2',
                                  'private_ip_address': u'10.148.25.22'},
                                 {'Name': u'identity-dev-stage-keysign-0416',
                                  'id': u'i-e348abd6',
                                  'private_ip_address': u'10.148.27.120'}]},
 u'proxy-0416': {'dns_name': u'internal-proxy-0416-1659917513.us-west-2.elb.amazonaws.com',
                 'instances': [{'Name': u'identity-dev-stage-proxy-0416',
                                'id': u'i-dd48abe8',
                                'private_ip_address': u'10.148.25.24'},
                               {'Name': u'identity-dev-stage-proxy-0416',
                                'id': u'i-e148abd4',
                                'private_ip_address': u'10.148.27.139'}]},
 u'w-anosrep-org-0416': {'dns_name': u'w-anosrep-org-0416-878565273.us-west-2.elb.amazonaws.com',
                         'instances': [{'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-c148abf4',
                                        'private_ip_address': u'10.148.25.197'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-c348abf6',
                                        'private_ip_address': u'10.148.25.199'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-cd48abf8',
                                        'private_ip_address': u'10.148.25.198'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-d948abec',
                                        'private_ip_address': u'10.148.27.210'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-db48abee',
                                        'private_ip_address': u'10.148.27.211'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-df48abea',
                                        'private_ip_address': u'10.148.27.209'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-ed48abd8',
                                        'private_ip_address': u'10.148.29.121'},
                                       {'Name': u'identity-dev-stage-webhead-0416',
                                        'id': u'i-ef48abda',
                                        'private_ip_address': u'10.148.29.120'}]},
 u'w-login-anosrep-org-0416': {'dns_name': u'w-login-anosrep-org-0416-959318694.us-west-2.elb.amazonaws.com',
                               'instances': [{'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-c148abf4',
                                              'private_ip_address': u'10.148.25.197'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-c348abf6',
                                              'private_ip_address': u'10.148.25.199'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-cd48abf8',
                                              'private_ip_address': u'10.148.25.198'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-d948abec',
                                              'private_ip_address': u'10.148.27.210'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-db48abee',
                                              'private_ip_address': u'10.148.27.211'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-df48abea',
                                              'private_ip_address': u'10.148.27.209'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-ed48abd8',
                                              'private_ip_address': u'10.148.29.121'},
                                             {'Name': u'identity-dev-stage-webhead-0416',
                                              'id': u'i-ef48abda',
                                              'private_ip_address': u'10.148.29.120'}]}}
instance_ip_list
u'10.148.25.197 10.148.29.40 10.148.29.120 10.148.29.83 10.148.27.211 10.148.25.198 10.148.24.137 10.148.25.199 10.148.27.92 10.148.27.139 10.148.25.39 10.148.25.24 10.148.29.121 10.148.27.120 10.148.27.43 10.148.25.68 10.148.25.22 10.148.27.21 10.148.27.210 10.148.25.228 10.148.27.209 10.148.29.200'
```