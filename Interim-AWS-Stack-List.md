This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0412 : Production bigtent running 2013.01.17-17
browserid-bigtent-0.2013.01.17-17.el6_114414.x86_64.rpm
## us-west-2
```
instances
{
    "i-04667b36": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.14"
    },
    "i-78607d4a": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.29"
    },
    "i-80d7ceb2": {
        "Name": "identity-prod-prod-webhead-0412",
        "private_ip_address": "10.148.35.202"
    },
    "i-86d7ceb4": {
        "Name": "identity-prod-prod-keysign-0412",
        "private_ip_address": "10.148.37.175"
    },
    "i-8ad7ceb8": {
        "Name": "identity-prod-prod-dbwrite-0412",
        "private_ip_address": "10.148.35.207"
    },
    "i-8ed7cebc": {
        "Name": "identity-prod-prod-bigtent-0412",
        "private_ip_address": "10.148.37.232"
    },
    "i-92d7cea0": {
        "Name": "identity-prod-prod-proxy-0412",
        "private_ip_address": "10.148.35.151"
    },
    "i-96d7cea4": {
        "Name": "identity-prod-prod-proxy-0412",
        "private_ip_address": "10.148.33.73"
    },
    "i-acd7ce9e": {
        "Name": "identity-prod-prod-admin-0412",
        "private_ip_address": "10.148.32.88"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    },
    "i-f0d7cec2": {
        "Name": "identity-prod-prod-bigtent-0412",
        "private_ip_address": "10.148.33.168"
    },
    "i-f2d7cec0": {
        "Name": "identity-prod-prod-bigtent-0412",
        "private_ip_address": "10.148.35.220"
    }
}
load balancers
{
    "browserid-org-0412": {
        "dns_name": "browserid-org-0412-1848803836.us-west-2.elb.amazonaws.com",
        "instances": []
    },
    "bt-login-persona-org-0412": {
        "dns_name": "bt-login-persona-org-0412-1871203801.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0412",
                "id": "i-8ed7cebc",
                "private_ip_address": "10.148.37.232"
            },
            {
                "Name": "identity-prod-prod-bigtent-0412",
                "id": "i-f0d7cec2",
                "private_ip_address": "10.148.33.168"
            },
            {
                "Name": "identity-prod-prod-bigtent-0412",
                "id": "i-f2d7cec0",
                "private_ip_address": "10.148.35.220"
            }
        ]
    },
    "dbwrite-0412": {
        "dns_name": "internal-dbwrite-0412-1846556457.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0412",
                "id": "i-8ad7ceb8",
                "private_ip_address": "10.148.35.207"
            }
        ]
    },
    "keysign-0412": {
        "dns_name": "internal-keysign-0412-81970408.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0412",
                "id": "i-86d7ceb4",
                "private_ip_address": "10.148.37.175"
            }
        ]
    },
    "persona-org-0412": {
        "dns_name": "persona-org-0412-325274653.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0412",
                "id": "i-80d7ceb2",
                "private_ip_address": "10.148.35.202"
            }
        ]
    },
    "proxy-0412": {
        "dns_name": "internal-proxy-0412-664847413.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0412",
                "id": "i-96d7cea4",
                "private_ip_address": "10.148.33.73"
            },
            {
                "Name": "identity-prod-prod-proxy-0412",
                "id": "i-92d7cea0",
                "private_ip_address": "10.148.35.151"
            }
        ]
    }
}
instance_ip_list
"10.148.37.14 10.148.37.232 10.148.35.207 10.148.35.151 10.148.33.176 10.148.35.29 10.148.35.220 10.148.35.202 10.148.33.73 10.148.37.175 10.148.33.168 10.148.32.88"
```
## us-east-1
```
instances
{
    "i-312d1959": {
        "Name": "identity-prod-prod-admin-0412",
        "private_ip_address": "10.146.36.93"
    },
    "i-352d195d": {
        "Name": "identity-prod-prod-proxy-0412",
        "private_ip_address": "10.146.37.22"
    },
    "i-3b2d1953": {
        "Name": "identity-prod-prod-webhead-0412",
        "private_ip_address": "10.146.37.106"
    },
    "i-3b7c4059": {
        "Name": "identity-prod-prod-proxy-0412",
        "private_ip_address": "10.146.33.199"
    },
    "i-4675fe23": {
        "Name": "identity-prod-prod-bigtent-0412",
        "private_ip_address": "10.146.35.131"
    },
    "i-54c68e3f": {
        "Name": "identity-prod-prod-keysign-0412",
        "private_ip_address": "10.146.33.252"
    },
    "i-68e94f03": {
        "Name": "identity-prod-prod-bigtent-0412",
        "private_ip_address": "10.146.33.22"
    },
    "i-76e94f1d": {
        "Name": "identity-prod-prod-dbwrite-0412",
        "private_ip_address": "10.146.33.196"
    },
    "i-d1baa3b9": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.33.213"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    },
    "i-f888ab99": {
        "Name": "identity-prod-prod-bigtent-0412",
        "private_ip_address": "10.146.37.151"
    }
}
load balancers
{
    "browserid-org-0412": {
        "dns_name": "browserid-org-0412-1804145172.us-east-1.elb.amazonaws.com",
        "instances": []
    },
    "bt-login-persona-org-0412": {
        "dns_name": "bt-login-persona-org-0412-198838778.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0412",
                "id": "i-4675fe23",
                "private_ip_address": "10.146.35.131"
            },
            {
                "Name": "identity-prod-prod-bigtent-0412",
                "id": "i-68e94f03",
                "private_ip_address": "10.146.33.22"
            },
            {
                "Name": "identity-prod-prod-bigtent-0412",
                "id": "i-f888ab99",
                "private_ip_address": "10.146.37.151"
            }
        ]
    },
    "dbwrite-0412": {
        "dns_name": "internal-dbwrite-0412-1289992602.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0412",
                "id": "i-76e94f1d",
                "private_ip_address": "10.146.33.196"
            }
        ]
    },
    "keysign-0412": {
        "dns_name": "internal-keysign-0412-2025986634.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0412",
                "id": "i-54c68e3f",
                "private_ip_address": "10.146.33.252"
            }
        ]
    },
    "persona-org-0412": {
        "dns_name": "persona-org-0412-1922840836.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0412",
                "id": "i-3b2d1953",
                "private_ip_address": "10.146.37.106"
            }
        ]
    },
    "proxy-0412": {
        "dns_name": "internal-proxy-0412-787986314.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0412",
                "id": "i-352d195d",
                "private_ip_address": "10.146.37.22"
            },
            {
                "Name": "identity-prod-prod-proxy-0412",
                "id": "i-3b7c4059",
                "private_ip_address": "10.146.33.199"
            }
        ]
    }
}
instance_ip_list
"10.146.35.131 10.146.37.151 10.146.33.213 10.146.37.106 10.146.33.196 10.146.33.252 10.146.37.43 10.146.37.22 10.146.33.22 10.146.36.93 10.146.35.96 10.146.33.199"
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

# Stack 0417 : Staging stack for load testing with detailed cloudwatch monitoring
```
instances
{
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-832ec3b6": {
        "Name": "identity-dev-stage-keysign-0417",
        "private_ip_address": "10.148.25.31"
    },
    "i-892ec3bc": {
        "Name": "identity-dev-stage-dbwrite-0417",
        "private_ip_address": "10.148.29.48"
    },
    "i-8b2ec3be": {
        "Name": "identity-dev-stage-bigtent-0417",
        "private_ip_address": "10.148.29.199"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-9b2ec3ae": {
        "Name": "identity-dev-stage-keysign-0417",
        "private_ip_address": "10.148.29.91"
    },
    "i-d12ec3e4": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.25.222"
    },
    "i-d32ec3e6": {
        "Name": "identity-dev-stage-proxy-0417",
        "private_ip_address": "10.148.27.87"
    },
    "i-d52ec3e0": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.27.33"
    },
    "i-d72ec3e2": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.25.221"
    },
    "i-db2ec3ee": {
        "Name": "identity-dev-stage-admin-0417",
        "private_ip_address": "10.148.24.185"
    },
    "i-df2ec3ea": {
        "Name": "identity-dev-stage-proxy-0417",
        "private_ip_address": "10.148.25.165"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e12ec3d4": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.29.225"
    },
    "i-e32ec3d6": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.29.224"
    },
    "i-e72ec3d2": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.29.226"
    },
    "i-e92ec3dc": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.27.34"
    },
    "i-eb2ec3de": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.27.35"
    },
    "i-f12ec3c4": {
        "Name": "identity-dev-stage-dbwrite-0417",
        "private_ip_address": "10.148.27.145"
    },
    "i-f32ec3c6": {
        "Name": "identity-dev-stage-bigtent-0417",
        "private_ip_address": "10.148.27.167"
    },
    "i-fd2ec3c8": {
        "Name": "identity-dev-stage-dbwrite-0417",
        "private_ip_address": "10.148.25.139"
    },
    "i-ff2ec3ca": {
        "Name": "identity-dev-stage-bigtent-0417",
        "private_ip_address": "10.148.25.95"
    }
}
bastion_ip
"50.112.131.231"
load balancers
{
    "bt-login-anosrep-org-0417": {
        "dns_name": "bt-login-anosrep-org-0417-1841867625.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0417",
                "id": "i-8b2ec3be",
                "private_ip_address": "10.148.29.199"
            },
            {
                "Name": "identity-dev-stage-bigtent-0417",
                "id": "i-f32ec3c6",
                "private_ip_address": "10.148.27.167"
            },
            {
                "Name": "identity-dev-stage-bigtent-0417",
                "id": "i-ff2ec3ca",
                "private_ip_address": "10.148.25.95"
            }
        ]
    },
    "dbwrite-0417": {
        "dns_name": "internal-dbwrite-0417-403787680.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0417",
                "id": "i-f12ec3c4",
                "private_ip_address": "10.148.27.145"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0417",
                "id": "i-892ec3bc",
                "private_ip_address": "10.148.29.48"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0417",
                "id": "i-fd2ec3c8",
                "private_ip_address": "10.148.25.139"
            }
        ]
    },
    "diresworb-org-0417": {
        "dns_name": "diresworb-org-0417-2045736447.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d52ec3e0",
                "private_ip_address": "10.148.27.33"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d12ec3e4",
                "private_ip_address": "10.148.25.222"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d72ec3e2",
                "private_ip_address": "10.148.25.221"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e12ec3d4",
                "private_ip_address": "10.148.29.225"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e32ec3d6",
                "private_ip_address": "10.148.29.224"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e72ec3d2",
                "private_ip_address": "10.148.29.226"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e92ec3dc",
                "private_ip_address": "10.148.27.34"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-eb2ec3de",
                "private_ip_address": "10.148.27.35"
            }
        ]
    },
    "keysign-0417": {
        "dns_name": "internal-keysign-0417-675547799.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0417",
                "id": "i-832ec3b6",
                "private_ip_address": "10.148.25.31"
            },
            {
                "Name": "identity-dev-stage-keysign-0417",
                "id": "i-9b2ec3ae",
                "private_ip_address": "10.148.29.91"
            }
        ]
    },
    "proxy-0417": {
        "dns_name": "internal-proxy-0417-1421851065.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0417",
                "id": "i-df2ec3ea",
                "private_ip_address": "10.148.25.165"
            },
            {
                "Name": "identity-dev-stage-proxy-0417",
                "id": "i-d32ec3e6",
                "private_ip_address": "10.148.27.87"
            }
        ]
    },
    "w-anosrep-org-0417": {
        "dns_name": "w-anosrep-org-0417-331634479.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d12ec3e4",
                "private_ip_address": "10.148.25.222"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d52ec3e0",
                "private_ip_address": "10.148.27.33"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d72ec3e2",
                "private_ip_address": "10.148.25.221"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e12ec3d4",
                "private_ip_address": "10.148.29.225"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e32ec3d6",
                "private_ip_address": "10.148.29.224"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e72ec3d2",
                "private_ip_address": "10.148.29.226"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e92ec3dc",
                "private_ip_address": "10.148.27.34"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-eb2ec3de",
                "private_ip_address": "10.148.27.35"
            }
        ]
    },
    "w-login-anosrep-org-0417": {
        "dns_name": "w-login-anosrep-org-0417-1601784870.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d12ec3e4",
                "private_ip_address": "10.148.25.222"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d52ec3e0",
                "private_ip_address": "10.148.27.33"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-d72ec3e2",
                "private_ip_address": "10.148.25.221"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e12ec3d4",
                "private_ip_address": "10.148.29.225"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e32ec3d6",
                "private_ip_address": "10.148.29.224"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e72ec3d2",
                "private_ip_address": "10.148.29.226"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e92ec3dc",
                "private_ip_address": "10.148.27.34"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-eb2ec3de",
                "private_ip_address": "10.148.27.35"
            }
        ]
    }
}
instance_ip_list
"10.148.29.225 10.148.25.95 10.148.29.40 10.148.27.33 10.148.29.226 10.148.25.165 10.148.29.48 10.148.27.167 10.148.25.31 10.148.27.92 10.148.29.224 10.148.24.185 10.148.27.34 10.148.27.35 10.148.25.222 10.148.25.139 10.148.25.68 10.148.27.87 10.148.27.145 10.148.25.221 10.148.29.199 10.148.29.91"
```