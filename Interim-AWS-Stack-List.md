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

# Stack 0430 : Mini staging stack for graphite testing
```
instances
{
    "i-04d30431": {
        "Name": "identity-dev-stage-bigtent-0430",
        "private_ip_address": "10.148.27.31"
    },
    "i-10d30425": {
        "Name": "identity-dev-stage-webhead-0430",
        "private_ip_address": "10.148.25.63"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-60d30455": {
        "Name": "identity-dev-stage-keysign-0430",
        "private_ip_address": "10.148.27.19"
    },
    "i-66d30453": {
        "Name": "identity-dev-stage-proxy-0430",
        "private_ip_address": "10.148.29.108"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-74d30441": {
        "Name": "identity-dev-stage-graphite-0430",
        "private_ip_address": "10.148.25.134"
    },
    "i-7cd30449": {
        "Name": "identity-dev-stage-admin-0430",
        "private_ip_address": "10.148.24.144"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"54.244.19.230"
load balancers
{
    "bt-login-anosrep-org-0430": {
        "dns_name": "bt-login-anosrep-org-0430-2109570147.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0430",
                "id": "i-04d30431",
                "private_ip_address": "10.148.27.31"
            }
        ]
    },
    "dbwrite-0430": {
        "dns_name": "internal-dbwrite-0430-1033519085.us-west-2.elb.amazonaws.com",
        "instances": []
    },
    "diresworb-org-0430": {
        "dns_name": "diresworb-org-0430-2145154904.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0430",
                "id": "i-10d30425",
                "private_ip_address": "10.148.25.63"
            }
        ]
    },
    "keysign-0430": {
        "dns_name": "internal-keysign-0430-1092484187.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0430",
                "id": "i-60d30455",
                "private_ip_address": "10.148.27.19"
            }
        ]
    },
    "proxy-0430": {
        "dns_name": "internal-proxy-0430-710253121.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0430",
                "id": "i-66d30453",
                "private_ip_address": "10.148.29.108"
            }
        ]
    },
    "w-anosrep-org-0430": {
        "dns_name": "w-anosrep-org-0430-520643386.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0430",
                "id": "i-10d30425",
                "private_ip_address": "10.148.25.63"
            }
        ]
    },
    "w-login-anosrep-org-0430": {
        "dns_name": "w-login-anosrep-org-0430-1837518429.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0430",
                "id": "i-10d30425",
                "private_ip_address": "10.148.25.63"
            }
        ]
    }
}
instance_ip_list
"10.148.25.150 10.148.24.144 10.148.25.63 10.148.25.134 10.148.29.40 10.148.27.31 10.148.27.19 10.148.27.92 10.148.29.108 10.148.25.68"
```

# Stack 0501 : Staging
```
instances
{
    "i-0425f531": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.25.138"
    },
    "i-0625f533": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.25.141"
    },
    "i-0a25f53f": {
        "Name": "identity-dev-stage-dbwrite-0501",
        "private_ip_address": "10.148.27.237"
    },
    "i-0e25f53b": {
        "Name": "identity-dev-stage-dbwrite-0501",
        "private_ip_address": "10.148.29.97"
    },
    "i-1025f525": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.27.209"
    },
    "i-1625f523": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.27.208"
    },
    "i-1825f52d": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.25.139"
    },
    "i-2825f51d": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.29.79"
    },
    "i-2c25f519": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.29.81"
    },
    "i-2e25f51b": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.29.80"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6425f551": {
        "Name": "identity-dev-stage-proxy-0501",
        "private_ip_address": "10.148.29.67"
    },
    "i-6625f553": {
        "Name": "identity-dev-stage-proxy-0501",
        "private_ip_address": "10.148.27.166"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-6c25f559": {
        "Name": "identity-dev-stage-graphite-0501",
        "private_ip_address": "10.148.29.25"
    },
    "i-7025f545": {
        "Name": "identity-dev-stage-keysign-0501",
        "private_ip_address": "10.148.27.155"
    },
    "i-7225f547": {
        "Name": "identity-dev-stage-admin-0501",
        "private_ip_address": "10.148.24.141"
    },
    "i-7425f541": {
        "Name": "identity-dev-stage-dbwrite-0501",
        "private_ip_address": "10.148.25.5"
    },
    "i-7825f54d": {
        "Name": "identity-dev-stage-keysign-0501",
        "private_ip_address": "10.148.25.248"
    },
    "i-7a25f54f": {
        "Name": "identity-dev-stage-bigtent-0501",
        "private_ip_address": "10.148.25.12"
    },
    "i-7c25f549": {
        "Name": "identity-dev-stage-bigtent-0501",
        "private_ip_address": "10.148.29.245"
    },
    "i-7e25f54b": {
        "Name": "identity-dev-stage-bigtent-0501",
        "private_ip_address": "10.148.27.185"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"54.244.19.217"
load balancers
{
    "bt-login-anosrep-org-0501": {
        "dns_name": "bt-login-anosrep-org-0501-1074448120.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0501",
                "id": "i-7a25f54f",
                "private_ip_address": "10.148.25.12"
            },
            {
                "Name": "identity-dev-stage-bigtent-0501",
                "id": "i-7c25f549",
                "private_ip_address": "10.148.29.245"
            },
            {
                "Name": "identity-dev-stage-bigtent-0501",
                "id": "i-7e25f54b",
                "private_ip_address": "10.148.27.185"
            }
        ]
    },
    "dbwrite-0501": {
        "dns_name": "internal-dbwrite-0501-1412456661.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0501",
                "id": "i-0a25f53f",
                "private_ip_address": "10.148.27.237"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0501",
                "id": "i-0e25f53b",
                "private_ip_address": "10.148.29.97"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0501",
                "id": "i-7425f541",
                "private_ip_address": "10.148.25.5"
            }
        ]
    },
    "diresworb-org-0501": {
        "dns_name": "diresworb-org-0501-12042068.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-0625f533",
                "private_ip_address": "10.148.25.141"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2825f51d",
                "private_ip_address": "10.148.29.79"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2c25f519",
                "private_ip_address": "10.148.29.81"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1025f525",
                "private_ip_address": "10.148.27.209"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-0425f531",
                "private_ip_address": "10.148.25.138"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1625f523",
                "private_ip_address": "10.148.27.208"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1825f52d",
                "private_ip_address": "10.148.25.139"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2e25f51b",
                "private_ip_address": "10.148.29.80"
            }
        ]
    },
    "keysign-0501": {
        "dns_name": "internal-keysign-0501-1346239646.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0501",
                "id": "i-7025f545",
                "private_ip_address": "10.148.27.155"
            },
            {
                "Name": "identity-dev-stage-keysign-0501",
                "id": "i-7825f54d",
                "private_ip_address": "10.148.25.248"
            }
        ]
    },
    "proxy-0501": {
        "dns_name": "internal-proxy-0501-1244325296.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0501",
                "id": "i-6425f551",
                "private_ip_address": "10.148.29.67"
            },
            {
                "Name": "identity-dev-stage-proxy-0501",
                "id": "i-6625f553",
                "private_ip_address": "10.148.27.166"
            }
        ]
    },
    "w-anosrep-org-0501": {
        "dns_name": "w-anosrep-org-0501-2093776542.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-0425f531",
                "private_ip_address": "10.148.25.138"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1025f525",
                "private_ip_address": "10.148.27.209"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1625f523",
                "private_ip_address": "10.148.27.208"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1825f52d",
                "private_ip_address": "10.148.25.139"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2e25f51b",
                "private_ip_address": "10.148.29.80"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-0625f533",
                "private_ip_address": "10.148.25.141"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2825f51d",
                "private_ip_address": "10.148.29.79"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2c25f519",
                "private_ip_address": "10.148.29.81"
            }
        ]
    },
    "w-login-anosrep-org-0501": {
        "dns_name": "w-login-anosrep-org-0501-1489216571.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2825f51d",
                "private_ip_address": "10.148.29.79"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-0625f533",
                "private_ip_address": "10.148.25.141"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2c25f519",
                "private_ip_address": "10.148.29.81"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-0425f531",
                "private_ip_address": "10.148.25.138"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1025f525",
                "private_ip_address": "10.148.27.209"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1625f523",
                "private_ip_address": "10.148.27.208"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-1825f52d",
                "private_ip_address": "10.148.25.139"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-2e25f51b",
                "private_ip_address": "10.148.29.80"
            }
        ]
    }
}
instance_ip_list
"10.148.29.245 10.148.29.40 10.148.27.237 10.148.27.209 10.148.29.67 10.148.25.141 10.148.29.25 10.148.25.248 10.148.29.80 10.148.24.141 10.148.27.92 10.148.25.12 10.148.29.81 10.148.29.97 10.148.25.138 10.148.25.150 10.148.25.5 10.148.25.68 10.148.27.208 10.148.27.185 10.148.27.155 10.148.25.139 10.148.27.166 10.148.29.79"
```

# Stack 0513 : Staging
```
instances
{
    "i-0478ca31": {
        "Name": "identity-dev-stage-admin-0513",
        "private_ip_address": "10.148.24.206"
    },
    "i-0678ca33": {
        "Name": "identity-dev-stage-proxy-0513",
        "private_ip_address": "10.148.25.170"
    },
    "i-1a78ca2f": {
        "Name": "identity-dev-stage-proxy-0513",
        "private_ip_address": "10.148.29.234"
    },
    "i-2078ca15": {
        "Name": "identity-dev-stage-keysign-0513",
        "private_ip_address": "10.148.25.105"
    },
    "i-2478ca11": {
        "Name": "identity-dev-stage-keysign-0513",
        "private_ip_address": "10.148.27.226"
    },
    "i-2678ca13": {
        "Name": "identity-dev-stage-dbwrite-0513",
        "private_ip_address": "10.148.29.89"
    },
    "i-2878ca1d": {
        "Name": "identity-dev-stage-dbwrite-0513",
        "private_ip_address": "10.148.25.174"
    },
    "i-2e78ca1b": {
        "Name": "identity-dev-stage-dbwrite-0513",
        "private_ip_address": "10.148.27.90"
    },
    "i-3078ca05": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.25.145"
    },
    "i-3278ca07": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.25.143"
    },
    "i-3678ca03": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.25.144"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-7678ca43": {
        "Name": "identity-dev-stage-graphite-0513",
        "private_ip_address": "10.148.27.228"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-c27bc9f7": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.29.10"
    },
    "i-c47bc9f1": {
        "Name": "identity-dev-stage-bigtent-0513",
        "private_ip_address": "10.148.27.12"
    },
    "i-c67bc9f3": {
        "Name": "identity-dev-stage-bigtent-0513",
        "private_ip_address": "10.148.25.104"
    },
    "i-c87bc9fd": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.27.132"
    },
    "i-ca7bc9ff": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.27.131"
    },
    "i-cc7bc9f9": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.29.11"
    },
    "i-ce7bc9fb": {
        "Name": "identity-dev-stage-webhead-0513",
        "private_ip_address": "10.148.29.12"
    },
    "i-d87bc9ed": {
        "Name": "identity-dev-stage-bigtent-0513",
        "private_ip_address": "10.148.29.155"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"50.112.162.232"
load balancers
{
    "bt-login-anosrep-org-0513": {
        "dns_name": "bt-login-anosrep-org-0513-1851348859.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0513",
                "id": "i-c47bc9f1",
                "private_ip_address": "10.148.27.12"
            },
            {
                "Name": "identity-dev-stage-bigtent-0513",
                "id": "i-c67bc9f3",
                "private_ip_address": "10.148.25.104"
            },
            {
                "Name": "identity-dev-stage-bigtent-0513",
                "id": "i-d87bc9ed",
                "private_ip_address": "10.148.29.155"
            }
        ]
    },
    "dbwrite-0513": {
        "dns_name": "internal-dbwrite-0513-181947018.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0513",
                "id": "i-2878ca1d",
                "private_ip_address": "10.148.25.174"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0513",
                "id": "i-2678ca13",
                "private_ip_address": "10.148.29.89"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0513",
                "id": "i-2e78ca1b",
                "private_ip_address": "10.148.27.90"
            }
        ]
    },
    "diresworb-org-0513": {
        "dns_name": "diresworb-org-0513-803385060.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3078ca05",
                "private_ip_address": "10.148.25.145"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-ca7bc9ff",
                "private_ip_address": "10.148.27.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3678ca03",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3278ca07",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-c27bc9f7",
                "private_ip_address": "10.148.29.10"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-c87bc9fd",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-cc7bc9f9",
                "private_ip_address": "10.148.29.11"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-ce7bc9fb",
                "private_ip_address": "10.148.29.12"
            }
        ]
    },
    "keysign-0513": {
        "dns_name": "internal-keysign-0513-1077364080.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0513",
                "id": "i-2078ca15",
                "private_ip_address": "10.148.25.105"
            },
            {
                "Name": "identity-dev-stage-keysign-0513",
                "id": "i-2478ca11",
                "private_ip_address": "10.148.27.226"
            }
        ]
    },
    "proxy-0513": {
        "dns_name": "internal-proxy-0513-906854179.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0513",
                "id": "i-1a78ca2f",
                "private_ip_address": "10.148.29.234"
            },
            {
                "Name": "identity-dev-stage-proxy-0513",
                "id": "i-0678ca33",
                "private_ip_address": "10.148.25.170"
            }
        ]
    },
    "w-anosrep-org-0513": {
        "dns_name": "w-anosrep-org-0513-1944562096.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3278ca07",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3678ca03",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-c27bc9f7",
                "private_ip_address": "10.148.29.10"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-c87bc9fd",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-cc7bc9f9",
                "private_ip_address": "10.148.29.11"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-ce7bc9fb",
                "private_ip_address": "10.148.29.12"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-ca7bc9ff",
                "private_ip_address": "10.148.27.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3078ca05",
                "private_ip_address": "10.148.25.145"
            }
        ]
    },
    "w-login-anosrep-org-0513": {
        "dns_name": "w-login-anosrep-org-0513-1057466540.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3078ca05",
                "private_ip_address": "10.148.25.145"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-ca7bc9ff",
                "private_ip_address": "10.148.27.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3278ca07",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-3678ca03",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-c27bc9f7",
                "private_ip_address": "10.148.29.10"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-c87bc9fd",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-cc7bc9f9",
                "private_ip_address": "10.148.29.11"
            },
            {
                "Name": "identity-dev-stage-webhead-0513",
                "id": "i-ce7bc9fb",
                "private_ip_address": "10.148.29.12"
            }
        ]
    }
}
instance_ip_list
"10.148.27.12 10.148.29.40 10.148.25.145 10.148.27.90 10.148.29.11 10.148.27.132 10.148.29.10 10.148.25.143 10.148.25.174 10.148.27.226 10.148.25.144 10.148.27.92 10.148.27.131 10.148.29.89 10.148.29.12 10.148.25.104 10.148.25.105 10.148.27.228 10.148.25.170 10.148.29.234 10.148.29.155 10.148.25.68 10.148.25.150 10.148.24.206"
```