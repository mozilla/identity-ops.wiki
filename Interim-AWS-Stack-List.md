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

# Stack 0424 : Staging
```
instances
{
    "i-0039c035": {
        "Name": "identity-dev-stage-admin-0424",
        "private_ip_address": "10.148.28.151"
    },
    "i-1039c025": {
        "Name": "identity-dev-stage-dbwrite-0424",
        "private_ip_address": "10.148.27.55"
    },
    "i-1239c027": {
        "Name": "identity-dev-stage-bigtent-0424",
        "private_ip_address": "10.148.27.188"
    },
    "i-1439c021": {
        "Name": "identity-dev-stage-proxy-0424",
        "private_ip_address": "10.148.25.162"
    },
    "i-1839c02d": {
        "Name": "identity-dev-stage-dbwrite-0424",
        "private_ip_address": "10.148.25.252"
    },
    "i-1a39c02f": {
        "Name": "identity-dev-stage-bigtent-0424",
        "private_ip_address": "10.148.25.129"
    },
    "i-2039c015": {
        "Name": "identity-dev-stage-proxy-0424",
        "private_ip_address": "10.148.27.249"
    },
    "i-2239c017": {
        "Name": "identity-dev-stage-dbwrite-0424",
        "private_ip_address": "10.148.29.194"
    },
    "i-2839c01d": {
        "Name": "identity-dev-stage-bigtent-0424",
        "private_ip_address": "10.148.29.226"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-7239c047": {
        "Name": "identity-dev-stage-keysign-0424",
        "private_ip_address": "10.148.25.208"
    },
    "i-7439c041": {
        "Name": "identity-dev-stage-keysign-0424",
        "private_ip_address": "10.148.27.131"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-c4c63ff1": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.25.223"
    },
    "i-d0c63fe5": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.27.94"
    },
    "i-d2c63fe7": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.27.96"
    },
    "i-d6c63fe3": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.27.95"
    },
    "i-d8c63fed": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.25.225"
    },
    "i-dac63fef": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.25.224"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e8c63fdd": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.29.8"
    },
    "i-eec63fdb": {
        "Name": "identity-dev-stage-webhead-0424",
        "private_ip_address": "10.148.29.7"
    }
}
bastion_ip
"54.244.16.110"
load balancers
{
    "bt-login-anosrep-org-0424": {
        "dns_name": "bt-login-anosrep-org-0424-1614614853.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0424",
                "id": "i-1a39c02f",
                "private_ip_address": "10.148.25.129"
            },
            {
                "Name": "identity-dev-stage-bigtent-0424",
                "id": "i-1239c027",
                "private_ip_address": "10.148.27.188"
            },
            {
                "Name": "identity-dev-stage-bigtent-0424",
                "id": "i-2839c01d",
                "private_ip_address": "10.148.29.226"
            }
        ]
    },
    "dbwrite-0424": {
        "dns_name": "internal-dbwrite-0424-234450037.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0424",
                "id": "i-1039c025",
                "private_ip_address": "10.148.27.55"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0424",
                "id": "i-2239c017",
                "private_ip_address": "10.148.29.194"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0424",
                "id": "i-1839c02d",
                "private_ip_address": "10.148.25.252"
            }
        ]
    },
    "diresworb-org-0424": {
        "dns_name": "diresworb-org-0424-1534657261.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-c4c63ff1",
                "private_ip_address": "10.148.25.223"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d0c63fe5",
                "private_ip_address": "10.148.27.94"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d2c63fe7",
                "private_ip_address": "10.148.27.96"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d6c63fe3",
                "private_ip_address": "10.148.27.95"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d8c63fed",
                "private_ip_address": "10.148.25.225"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-dac63fef",
                "private_ip_address": "10.148.25.224"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-e8c63fdd",
                "private_ip_address": "10.148.29.8"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-eec63fdb",
                "private_ip_address": "10.148.29.7"
            }
        ]
    },
    "keysign-0424": {
        "dns_name": "internal-keysign-0424-700826366.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0424",
                "id": "i-7239c047",
                "private_ip_address": "10.148.25.208"
            },
            {
                "Name": "identity-dev-stage-keysign-0424",
                "id": "i-7439c041",
                "private_ip_address": "10.148.27.131"
            }
        ]
    },
    "proxy-0424": {
        "dns_name": "internal-proxy-0424-468601512.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0424",
                "id": "i-1439c021",
                "private_ip_address": "10.148.25.162"
            },
            {
                "Name": "identity-dev-stage-proxy-0424",
                "id": "i-2039c015",
                "private_ip_address": "10.148.27.249"
            }
        ]
    },
    "w-anosrep-org-0424": {
        "dns_name": "w-anosrep-org-0424-2083495750.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-c4c63ff1",
                "private_ip_address": "10.148.25.223"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d0c63fe5",
                "private_ip_address": "10.148.27.94"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d2c63fe7",
                "private_ip_address": "10.148.27.96"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d6c63fe3",
                "private_ip_address": "10.148.27.95"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d8c63fed",
                "private_ip_address": "10.148.25.225"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-dac63fef",
                "private_ip_address": "10.148.25.224"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-e8c63fdd",
                "private_ip_address": "10.148.29.8"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-eec63fdb",
                "private_ip_address": "10.148.29.7"
            }
        ]
    },
    "w-login-anosrep-org-0424": {
        "dns_name": "w-login-anosrep-org-0424-1052196777.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d0c63fe5",
                "private_ip_address": "10.148.27.94"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-c4c63ff1",
                "private_ip_address": "10.148.25.223"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d2c63fe7",
                "private_ip_address": "10.148.27.96"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d6c63fe3",
                "private_ip_address": "10.148.27.95"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-d8c63fed",
                "private_ip_address": "10.148.25.225"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-dac63fef",
                "private_ip_address": "10.148.25.224"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-e8c63fdd",
                "private_ip_address": "10.148.29.8"
            },
            {
                "Name": "identity-dev-stage-webhead-0424",
                "id": "i-eec63fdb",
                "private_ip_address": "10.148.29.7"
            }
        ]
    }
}
instance_ip_list
"10.148.29.226 10.148.29.8 10.148.27.94 10.148.28.151 10.148.25.129 10.148.25.224 10.148.29.40 10.148.27.96 10.148.27.92 10.148.29.194 10.148.25.252 10.148.25.162 10.148.29.7 10.148.27.55 10.148.25.68 10.148.25.223 10.148.25.150 10.148.25.208 10.148.27.249 10.148.27.188 10.148.27.131 10.148.27.95 10.148.25.225"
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
    "i-4899497d": {
        "Name": "identity-dev-stage-bigtent-0501",
        "private_ip_address": "10.148.29.145"
    },
    "i-4e99497b": {
        "Name": "identity-dev-stage-keysign-0501",
        "private_ip_address": "10.148.27.132"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-849949b1": {
        "Name": "identity-dev-stage-proxy-0501",
        "private_ip_address": "10.148.29.9"
    },
    "i-869949b3": {
        "Name": "identity-dev-stage-proxy-0501",
        "private_ip_address": "10.148.27.14"
    },
    "i-949949a1": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.25.124"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-969949a3": {
        "Name": "identity-dev-stage-graphite-0501",
        "private_ip_address": "10.148.27.125"
    },
    "i-9e9949ab": {
        "Name": "identity-dev-stage-admin-0501",
        "private_ip_address": "10.148.24.23"
    },
    "i-a0994995": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.27.36"
    },
    "i-a2994997": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.27.34"
    },
    "i-a4994991": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.29.86"
    },
    "i-a899499d": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.25.127"
    },
    "i-aa99499f": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.25.126"
    },
    "i-ac994999": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.27.35"
    },
    "i-b0994985": {
        "Name": "identity-dev-stage-keysign-0501",
        "private_ip_address": "10.148.25.88"
    },
    "i-b6994983": {
        "Name": "identity-dev-stage-bigtent-0501",
        "private_ip_address": "10.148.27.44"
    },
    "i-ba99498f": {
        "Name": "identity-dev-stage-webhead-0501",
        "private_ip_address": "10.148.29.87"
    },
    "i-be99498b": {
        "Name": "identity-dev-stage-bigtent-0501",
        "private_ip_address": "10.148.25.28"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"54.244.19.241"
load balancers
{
    "bt-login-anosrep-org-0501": {
        "dns_name": "bt-login-anosrep-org-0501-1458207993.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0501",
                "id": "i-4899497d",
                "private_ip_address": "10.148.29.145"
            },
            {
                "Name": "identity-dev-stage-bigtent-0501",
                "id": "i-b6994983",
                "private_ip_address": "10.148.27.44"
            },
            {
                "Name": "identity-dev-stage-bigtent-0501",
                "id": "i-be99498b",
                "private_ip_address": "10.148.25.28"
            }
        ]
    },
    "dbwrite-0501": {
        "dns_name": "internal-dbwrite-0501-957480599.us-west-2.elb.amazonaws.com",
        "instances": []
    },
    "diresworb-org-0501": {
        "dns_name": "diresworb-org-0501-2086285154.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-949949a1",
                "private_ip_address": "10.148.25.124"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a2994997",
                "private_ip_address": "10.148.27.34"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a4994991",
                "private_ip_address": "10.148.29.86"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-aa99499f",
                "private_ip_address": "10.148.25.126"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-ac994999",
                "private_ip_address": "10.148.27.35"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-ba99498f",
                "private_ip_address": "10.148.29.87"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a0994995",
                "private_ip_address": "10.148.27.36"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a899499d",
                "private_ip_address": "10.148.25.127"
            }
        ]
    },
    "keysign-0501": {
        "dns_name": "internal-keysign-0501-2018292681.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0501",
                "id": "i-4e99497b",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-keysign-0501",
                "id": "i-b0994985",
                "private_ip_address": "10.148.25.88"
            }
        ]
    },
    "proxy-0501": {
        "dns_name": "internal-proxy-0501-777660545.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0501",
                "id": "i-849949b1",
                "private_ip_address": "10.148.29.9"
            },
            {
                "Name": "identity-dev-stage-proxy-0501",
                "id": "i-869949b3",
                "private_ip_address": "10.148.27.14"
            }
        ]
    },
    "w-anosrep-org-0501": {
        "dns_name": "w-anosrep-org-0501-557738823.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-949949a1",
                "private_ip_address": "10.148.25.124"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a2994997",
                "private_ip_address": "10.148.27.34"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a4994991",
                "private_ip_address": "10.148.29.86"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-aa99499f",
                "private_ip_address": "10.148.25.126"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-ac994999",
                "private_ip_address": "10.148.27.35"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-ba99498f",
                "private_ip_address": "10.148.29.87"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a0994995",
                "private_ip_address": "10.148.27.36"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a899499d",
                "private_ip_address": "10.148.25.127"
            }
        ]
    },
    "w-login-anosrep-org-0501": {
        "dns_name": "w-login-anosrep-org-0501-1639206611.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-949949a1",
                "private_ip_address": "10.148.25.124"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a2994997",
                "private_ip_address": "10.148.27.34"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a4994991",
                "private_ip_address": "10.148.29.86"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-aa99499f",
                "private_ip_address": "10.148.25.126"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-ac994999",
                "private_ip_address": "10.148.27.35"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-ba99498f",
                "private_ip_address": "10.148.29.87"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a0994995",
                "private_ip_address": "10.148.27.36"
            },
            {
                "Name": "identity-dev-stage-webhead-0501",
                "id": "i-a899499d",
                "private_ip_address": "10.148.25.127"
            }
        ]
    }
}
instance_ip_list
"10.148.25.88 10.148.29.9 10.148.25.124 10.148.25.150 10.148.25.28 10.148.27.34 10.148.29.40 10.148.27.125 10.148.25.127 10.148.27.36 10.148.25.68 10.148.27.92 10.148.24.23 10.148.29.86 10.148.27.44 10.148.27.35 10.148.25.126 10.148.29.145 10.148.27.14 10.148.27.132 10.148.29.87"
```