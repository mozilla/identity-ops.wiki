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

# Stack 0431 : Mini staging stack for graphite testing based on graphite-2 AMI
```
instances
{
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-84048fb1": {
        "Name": "identity-dev-stage-proxy-0431",
        "private_ip_address": "10.148.25.77"
    },
    "i-8a048fbf": {
        "Name": "identity-dev-stage-keysign-0431",
        "private_ip_address": "10.148.29.117"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-9c048fa9": {
        "Name": "identity-dev-stage-dbwrite-0431",
        "private_ip_address": "10.148.27.69"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e4048fd1": {
        "Name": "identity-dev-stage-graphite-0431",
        "private_ip_address": "10.148.29.78"
    },
    "i-f0048fc5": {
        "Name": "identity-dev-stage-webhead-0431",
        "private_ip_address": "10.148.25.85"
    },
    "i-f2048fc7": {
        "Name": "identity-dev-stage-bigtent-0431",
        "private_ip_address": "10.148.25.181"
    },
    "i-fe048fcb": {
        "Name": "identity-dev-stage-admin-0431",
        "private_ip_address": "10.148.24.4"
    }
}
bastion_ip
"54.244.34.138"
load balancers
{
    "bt-login-anosrep-org-0431": {
        "dns_name": "bt-login-anosrep-org-0431-482202914.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0431",
                "id": "i-f2048fc7",
                "private_ip_address": "10.148.25.181"
            }
        ]
    },
    "dbwrite-0431": {
        "dns_name": "internal-dbwrite-0431-199682578.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0431",
                "id": "i-9c048fa9",
                "private_ip_address": "10.148.27.69"
            }
        ]
    },
    "diresworb-org-0431": {
        "dns_name": "diresworb-org-0431-2043410996.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0431",
                "id": "i-f0048fc5",
                "private_ip_address": "10.148.25.85"
            }
        ]
    },
    "keysign-0431": {
        "dns_name": "internal-keysign-0431-198469949.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0431",
                "id": "i-8a048fbf",
                "private_ip_address": "10.148.29.117"
            }
        ]
    },
    "proxy-0431": {
        "dns_name": "internal-proxy-0431-32555922.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0431",
                "id": "i-84048fb1",
                "private_ip_address": "10.148.25.77"
            }
        ]
    },
    "w-anosrep-org-0431": {
        "dns_name": "w-anosrep-org-0431-965041328.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0431",
                "id": "i-f0048fc5",
                "private_ip_address": "10.148.25.85"
            }
        ]
    },
    "w-login-anosrep-org-0431": {
        "dns_name": "w-login-anosrep-org-0431-289542187.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0431",
                "id": "i-f0048fc5",
                "private_ip_address": "10.148.25.85"
            }
        ]
    }
}
instance_ip_list
"10.148.25.181 10.148.29.78 10.148.24.4 10.148.27.69 10.148.25.77 10.148.29.40 10.148.25.150 10.148.27.92 10.148.29.117 10.148.25.85 10.148.25.68"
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

# Stack 0514 : Staging
```
instances
{
    "i-0ae25f3f": {
        "Name": "identity-dev-stage-bigtent-0514",
        "private_ip_address": "10.148.29.123"
    },
    "i-20e25f15": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.25.96"
    },
    "i-22e25f17": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.25.97"
    },
    "i-26e25f13": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.25.98"
    },
    "i-32e25f07": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.27.64"
    },
    "i-3ce25f09": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.27.65"
    },
    "i-3ee25f0b": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.27.66"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-60e25f55": {
        "Name": "identity-dev-stage-dbwrite-0514",
        "private_ip_address": "10.148.27.253"
    },
    "i-62e25f57": {
        "Name": "identity-dev-stage-dbwrite-0514",
        "private_ip_address": "10.148.25.14"
    },
    "i-64e25f51": {
        "Name": "identity-dev-stage-keysign-0514",
        "private_ip_address": "10.148.27.225"
    },
    "i-66e25f53": {
        "Name": "identity-dev-stage-dbwrite-0514",
        "private_ip_address": "10.148.29.106"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-70e25f45": {
        "Name": "identity-dev-stage-graphite-0514",
        "private_ip_address": "10.148.29.84"
    },
    "i-72e25f47": {
        "Name": "identity-dev-stage-bigtent-0514",
        "private_ip_address": "10.148.25.19"
    },
    "i-76e25f43": {
        "Name": "identity-dev-stage-bigtent-0514",
        "private_ip_address": "10.148.27.187"
    },
    "i-78e25f4d": {
        "Name": "identity-dev-stage-proxy-0514",
        "private_ip_address": "10.148.25.234"
    },
    "i-7ae25f4f": {
        "Name": "identity-dev-stage-keysign-0514",
        "private_ip_address": "10.148.29.13"
    },
    "i-7ce25f49": {
        "Name": "identity-dev-stage-admin-0514",
        "private_ip_address": "10.148.28.206"
    },
    "i-7ee25f4b": {
        "Name": "identity-dev-stage-proxy-0514",
        "private_ip_address": "10.148.27.218"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-cce35ef9": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.29.131"
    },
    "i-cee35efb": {
        "Name": "identity-dev-stage-webhead-0514",
        "private_ip_address": "10.148.29.130"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"54.244.25.8"
load balancers
{
    "bt-login-anosrep-org-0514": {
        "dns_name": "bt-login-anosrep-org-0514-522833082.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0514",
                "id": "i-72e25f47",
                "private_ip_address": "10.148.25.19"
            },
            {
                "Name": "identity-dev-stage-bigtent-0514",
                "id": "i-0ae25f3f",
                "private_ip_address": "10.148.29.123"
            },
            {
                "Name": "identity-dev-stage-bigtent-0514",
                "id": "i-76e25f43",
                "private_ip_address": "10.148.27.187"
            }
        ]
    },
    "dbwrite-0514": {
        "dns_name": "internal-dbwrite-0514-453259954.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0514",
                "id": "i-62e25f57",
                "private_ip_address": "10.148.25.14"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0514",
                "id": "i-66e25f53",
                "private_ip_address": "10.148.29.106"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0514",
                "id": "i-60e25f55",
                "private_ip_address": "10.148.27.253"
            }
        ]
    },
    "diresworb-org-0514": {
        "dns_name": "diresworb-org-0514-2028251412.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-cce35ef9",
                "private_ip_address": "10.148.29.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-3ee25f0b",
                "private_ip_address": "10.148.27.66"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-20e25f15",
                "private_ip_address": "10.148.25.96"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-22e25f17",
                "private_ip_address": "10.148.25.97"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-26e25f13",
                "private_ip_address": "10.148.25.98"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-32e25f07",
                "private_ip_address": "10.148.27.64"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-3ce25f09",
                "private_ip_address": "10.148.27.65"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-cee35efb",
                "private_ip_address": "10.148.29.130"
            }
        ]
    },
    "keysign-0514": {
        "dns_name": "internal-keysign-0514-351354451.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0514",
                "id": "i-7ae25f4f",
                "private_ip_address": "10.148.29.13"
            },
            {
                "Name": "identity-dev-stage-keysign-0514",
                "id": "i-64e25f51",
                "private_ip_address": "10.148.27.225"
            }
        ]
    },
    "proxy-0514": {
        "dns_name": "internal-proxy-0514-518405845.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0514",
                "id": "i-7ee25f4b",
                "private_ip_address": "10.148.27.218"
            },
            {
                "Name": "identity-dev-stage-proxy-0514",
                "id": "i-78e25f4d",
                "private_ip_address": "10.148.25.234"
            }
        ]
    },
    "w-anosrep-org-0514": {
        "dns_name": "w-anosrep-org-0514-1335226843.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-3ee25f0b",
                "private_ip_address": "10.148.27.66"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-cce35ef9",
                "private_ip_address": "10.148.29.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-20e25f15",
                "private_ip_address": "10.148.25.96"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-22e25f17",
                "private_ip_address": "10.148.25.97"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-26e25f13",
                "private_ip_address": "10.148.25.98"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-32e25f07",
                "private_ip_address": "10.148.27.64"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-3ce25f09",
                "private_ip_address": "10.148.27.65"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-cee35efb",
                "private_ip_address": "10.148.29.130"
            }
        ]
    },
    "w-login-anosrep-org-0514": {
        "dns_name": "w-login-anosrep-org-0514-1838399364.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-20e25f15",
                "private_ip_address": "10.148.25.96"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-22e25f17",
                "private_ip_address": "10.148.25.97"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-26e25f13",
                "private_ip_address": "10.148.25.98"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-32e25f07",
                "private_ip_address": "10.148.27.64"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-cee35efb",
                "private_ip_address": "10.148.29.130"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-3ce25f09",
                "private_ip_address": "10.148.27.65"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-3ee25f0b",
                "private_ip_address": "10.148.27.66"
            },
            {
                "Name": "identity-dev-stage-webhead-0514",
                "id": "i-cce35ef9",
                "private_ip_address": "10.148.29.131"
            }
        ]
    }
}
instance_ip_list
"10.148.29.40 10.148.27.64 10.148.29.106 10.148.29.130 10.148.28.206 10.148.27.225 10.148.25.98 10.148.27.187 10.148.29.131 10.148.25.19 10.148.27.92 10.148.27.253 10.148.29.123 10.148.25.96 10.148.25.97 10.148.27.65 10.148.25.68 10.148.25.14 10.148.25.150 10.148.27.66 10.148.25.234 10.148.29.13 10.148.29.84 10.148.27.218"
```

# Stack 0520 : Production : us-west-2
```
instances
{
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-4273f877": {
        "Name": "identity-prod-prod-admin-0520",
        "private_ip_address": "10.148.34.13"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-4473f871": {
        "Name": "identity-prod-prod-bigtent-0520",
        "private_ip_address": "10.148.37.254"
    },
    "i-4673f873": {
        "Name": "identity-prod-prod-graphite-0520",
        "private_ip_address": "10.148.37.37"
    },
    "i-4873f87d": {
        "Name": "identity-prod-prod-bigtent-0520",
        "private_ip_address": "10.148.35.100"
    },
    "i-4a73f87f": {
        "Name": "identity-prod-prod-proxy-0520",
        "private_ip_address": "10.148.35.115"
    },
    "i-4c73f879": {
        "Name": "identity-prod-prod-proxy-0520",
        "private_ip_address": "10.148.37.224"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-a073f895": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.35.174"
    },
    "i-a273f897": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.35.175"
    },
    "i-a673f893": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.35.176"
    },
    "i-a873f89d": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.33.200"
    },
    "i-aa73f89f": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.33.201"
    },
    "i-ae73f89b": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.33.202"
    },
    "i-b073f885": {
        "Name": "identity-prod-prod-dbwrite-0520",
        "private_ip_address": "10.148.35.30"
    },
    "i-b473f881": {
        "Name": "identity-prod-prod-dbwrite-0520",
        "private_ip_address": "10.148.37.53"
    },
    "i-b673f883": {
        "Name": "identity-prod-prod-bigtent-0520",
        "private_ip_address": "10.148.33.179"
    },
    "i-b873f88d": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.37.101"
    },
    "i-ba73f88f": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.148.37.100"
    },
    "i-bc73f889": {
        "Name": "identity-prod-prod-dbwrite-0520",
        "private_ip_address": "10.148.33.87"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
bastion_ip
"50.112.156.62"
load balancers
{
    "browserid-org-0520": {
        "dns_name": "browserid-org-0520-1635356992.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-aa73f89f",
                "private_ip_address": "10.148.33.201"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a673f893",
                "private_ip_address": "10.148.35.176"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a073f895",
                "private_ip_address": "10.148.35.174"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a273f897",
                "private_ip_address": "10.148.35.175"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a873f89d",
                "private_ip_address": "10.148.33.200"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-ae73f89b",
                "private_ip_address": "10.148.33.202"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-b873f88d",
                "private_ip_address": "10.148.37.101"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-ba73f88f",
                "private_ip_address": "10.148.37.100"
            }
        ]
    },
    "bt-login-persona-org-0520": {
        "dns_name": "bt-login-persona-org-0520-972057261.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0520",
                "id": "i-b673f883",
                "private_ip_address": "10.148.33.179"
            },
            {
                "Name": "identity-prod-prod-bigtent-0520",
                "id": "i-4473f871",
                "private_ip_address": "10.148.37.254"
            },
            {
                "Name": "identity-prod-prod-bigtent-0520",
                "id": "i-4873f87d",
                "private_ip_address": "10.148.35.100"
            }
        ]
    },
    "dbwrite-0520": {
        "dns_name": "internal-dbwrite-0520-2110801086.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0520",
                "id": "i-b473f881",
                "private_ip_address": "10.148.37.53"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0520",
                "id": "i-b073f885",
                "private_ip_address": "10.148.35.30"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0520",
                "id": "i-bc73f889",
                "private_ip_address": "10.148.33.87"
            }
        ]
    },
    "keysign-0520": {
        "dns_name": "internal-keysign-0520-1751187440.us-west-2.elb.amazonaws.com",
        "instances": []
    },
    "persona-org-0520": {
        "dns_name": "persona-org-0520-913246421.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a073f895",
                "private_ip_address": "10.148.35.174"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a273f897",
                "private_ip_address": "10.148.35.175"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a873f89d",
                "private_ip_address": "10.148.33.200"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-ae73f89b",
                "private_ip_address": "10.148.33.202"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-b873f88d",
                "private_ip_address": "10.148.37.101"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-ba73f88f",
                "private_ip_address": "10.148.37.100"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a673f893",
                "private_ip_address": "10.148.35.176"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-aa73f89f",
                "private_ip_address": "10.148.33.201"
            }
        ]
    },
    "proxy-0520": {
        "dns_name": "internal-proxy-0520-2113805040.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0520",
                "id": "i-4a73f87f",
                "private_ip_address": "10.148.35.115"
            },
            {
                "Name": "identity-prod-prod-proxy-0520",
                "id": "i-4c73f879",
                "private_ip_address": "10.148.37.224"
            }
        ]
    }
}
instance_ip_list
"10.148.33.176 10.148.35.175 10.148.34.13 10.148.37.93 10.148.37.100 10.148.33.179 10.148.35.176 10.148.35.115 10.148.37.53 10.148.33.202 10.148.37.254 10.148.35.87 10.148.33.101 10.148.33.87 10.148.35.100 10.148.33.201 10.148.35.30 10.148.37.224 10.148.33.200 10.148.37.101 10.148.32.223 10.148.35.174 10.148.37.37 10.148.33.163"
```

# Stack 0520 : Production : us-east-1
```
instances
{
    "i-1769607f": {
        "Name": "identity-prod-prod-bigtent-0520",
        "private_ip_address": "10.146.37.193"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-4cf77322": {
        "Name": "identity-prod-prod-bigtent-0520",
        "private_ip_address": "10.146.33.228"
    },
    "i-64f33005": {
        "Name": "identity-prod-prod-graphite-0520",
        "private_ip_address": "10.146.33.242"
    },
    "i-66f33007": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.33.121"
    },
    "i-68050402": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.37.168"
    },
    "i-6c050406": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.37.167"
    },
    "i-6e050404": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.37.169"
    },
    "i-82ee2de3": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.33.122"
    },
    "i-8e2f81e0": {
        "Name": "identity-prod-prod-bigtent-0520",
        "private_ip_address": "10.146.35.201"
    },
    "i-91565ff9": {
        "Name": "identity-prod-prod-dbwrite-0520",
        "private_ip_address": "10.146.37.85"
    },
    "i-9817a2fb": {
        "Name": "identity-prod-prod-proxy-0520",
        "private_ip_address": "10.146.37.95"
    },
    "i-a52488ca": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.35.86"
    },
    "i-a72488c8": {
        "Name": "identity-prod-prod-keysign-0520",
        "private_ip_address": "10.146.35.77"
    },
    "i-a92488c6": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.35.84"
    },
    "i-ab2488c4": {
        "Name": "identity-prod-prod-webhead-0520",
        "private_ip_address": "10.146.35.85"
    },
    "i-aef8a5cd": {
        "Name": "identity-prod-prod-keysign-0520",
        "private_ip_address": "10.146.37.21"
    },
    "i-b5f100da": {
        "Name": "identity-prod-prod-admin-0520",
        "private_ip_address": "10.146.32.188"
    },
    "i-c63300a8": {
        "Name": "identity-prod-prod-proxy-0520",
        "private_ip_address": "10.146.33.19"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
    },
    "i-ce4c7fa0": {
        "Name": "identity-prod-prod-dbwrite-0520",
        "private_ip_address": "10.146.33.20"
    },
    "i-d1baa3b9": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.33.213"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-f37e2893": {
        "Name": "identity-prod-prod-dbwrite-0520",
        "private_ip_address": "10.146.35.116"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    }
}
bastion_ip
"54.208.9.242"
load balancers
{
    "browserid-org-0520": {
        "dns_name": "browserid-org-0520-1279444257.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-68050402",
                "private_ip_address": "10.146.37.168"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-6c050406",
                "private_ip_address": "10.146.37.167"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-6e050404",
                "private_ip_address": "10.146.37.169"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-82ee2de3",
                "private_ip_address": "10.146.33.122"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a52488ca",
                "private_ip_address": "10.146.35.86"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a92488c6",
                "private_ip_address": "10.146.35.84"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-ab2488c4",
                "private_ip_address": "10.146.35.85"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-66f33007",
                "private_ip_address": "10.146.33.121"
            }
        ]
    },
    "bt-login-persona-org-0520": {
        "dns_name": "bt-login-persona-org-0520-609400769.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0520",
                "id": "i-1769607f",
                "private_ip_address": "10.146.37.193"
            },
            {
                "Name": "identity-prod-prod-bigtent-0520",
                "id": "i-4cf77322",
                "private_ip_address": "10.146.33.228"
            },
            {
                "Name": "identity-prod-prod-bigtent-0520",
                "id": "i-8e2f81e0",
                "private_ip_address": "10.146.35.201"
            }
        ]
    },
    "dbwrite-0520": {
        "dns_name": "internal-dbwrite-0520-1264193719.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0520",
                "id": "i-91565ff9",
                "private_ip_address": "10.146.37.85"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0520",
                "id": "i-f37e2893",
                "private_ip_address": "10.146.35.116"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0520",
                "id": "i-ce4c7fa0",
                "private_ip_address": "10.146.33.20"
            }
        ]
    },
    "keysign-0520": {
        "dns_name": "internal-keysign-0520-375710470.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0520",
                "id": "i-a72488c8",
                "private_ip_address": "10.146.35.77"
            },
            {
                "Name": "identity-prod-prod-keysign-0520",
                "id": "i-aef8a5cd",
                "private_ip_address": "10.146.37.21"
            }
        ]
    },
    "persona-org-0520": {
        "dns_name": "persona-org-0520-1576947794.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-68050402",
                "private_ip_address": "10.146.37.168"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-6c050406",
                "private_ip_address": "10.146.37.167"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-6e050404",
                "private_ip_address": "10.146.37.169"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-82ee2de3",
                "private_ip_address": "10.146.33.122"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a52488ca",
                "private_ip_address": "10.146.35.86"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-a92488c6",
                "private_ip_address": "10.146.35.84"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-ab2488c4",
                "private_ip_address": "10.146.35.85"
            },
            {
                "Name": "identity-prod-prod-webhead-0520",
                "id": "i-66f33007",
                "private_ip_address": "10.146.33.121"
            }
        ]
    },
    "proxy-0520": {
        "dns_name": "internal-proxy-0520-556510406.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0520",
                "id": "i-9817a2fb",
                "private_ip_address": "10.146.37.95"
            },
            {
                "Name": "identity-prod-prod-proxy-0520",
                "id": "i-c63300a8",
                "private_ip_address": "10.146.33.19"
            }
        ]
    }
}
instance_ip_list
"10.146.37.21 10.146.33.121 10.146.37.43 10.146.33.98 10.146.35.85 10.146.33.213 10.146.33.242 10.146.35.77 10.146.33.228 10.146.33.122 10.146.37.85 10.146.37.167 10.146.37.168 10.146.37.95 10.146.33.149 10.146.35.201 10.146.37.169 10.146.37.193 10.146.35.84 10.146.32.188 10.146.35.116 10.146.33.20 10.146.33.19 10.146.35.86 10.146.35.96"
```