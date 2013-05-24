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

# Stack 0525 : Production : us-west-2
```
instances
{
    "i-00118235": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.33.56"
    },
    "i-02118237": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.33.58"
    },
    "i-04118231": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.35.187"
    },
    "i-0811823d": {
        "Name": "identity-prod-prod-graphite-0525",
        "private_ip_address": "10.148.33.94"
    },
    "i-0a11823f": {
        "Name": "identity-prod-prod-bigtent-0525",
        "private_ip_address": "10.148.37.204"
    },
    "i-0c118239": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.33.55"
    },
    "i-0e11823b": {
        "Name": "identity-prod-prod-keysign-0525",
        "private_ip_address": "10.148.37.189"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-10118225": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.37.120"
    },
    "i-12118227": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.37.121"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-1811822d": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.35.189"
    },
    "i-1a11822f": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.148.35.188"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-60118255": {
        "Name": "identity-prod-prod-dbwrite-0525",
        "private_ip_address": "10.148.33.110"
    },
    "i-66118253": {
        "Name": "identity-prod-prod-bigtent-0525",
        "private_ip_address": "10.148.33.198"
    },
    "i-6811825d": {
        "Name": "identity-prod-prod-admin-0525",
        "private_ip_address": "10.148.34.189"
    },
    "i-70118245": {
        "Name": "identity-prod-prod-keysign-0525",
        "private_ip_address": "10.148.33.215"
    },
    "i-72118247": {
        "Name": "identity-prod-prod-bigtent-0525",
        "private_ip_address": "10.148.35.127"
    },
    "i-74118241": {
        "Name": "identity-prod-prod-dbwrite-0525",
        "private_ip_address": "10.148.37.86"
    },
    "i-76118243": {
        "Name": "identity-prod-prod-proxy-0525",
        "private_ip_address": "10.148.37.44"
    },
    "i-7c118249": {
        "Name": "identity-prod-prod-dbwrite-0525",
        "private_ip_address": "10.148.35.245"
    },
    "i-7e11824b": {
        "Name": "identity-prod-prod-proxy-0525",
        "private_ip_address": "10.148.35.135"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
bastion_ip
"54.244.37.34"
load balancers
{
    "browserid-org-0525": {
        "dns_name": "browserid-org-0525-1977806011.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-04118231",
                "private_ip_address": "10.148.35.187"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-02118237",
                "private_ip_address": "10.148.33.58"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-0c118239",
                "private_ip_address": "10.148.33.55"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-10118225",
                "private_ip_address": "10.148.37.120"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-12118227",
                "private_ip_address": "10.148.37.121"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-1811822d",
                "private_ip_address": "10.148.35.189"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-1a11822f",
                "private_ip_address": "10.148.35.188"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-00118235",
                "private_ip_address": "10.148.33.56"
            }
        ]
    },
    "bt-login-persona-org-0525": {
        "dns_name": "bt-login-persona-org-0525-478889204.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0525",
                "id": "i-0a11823f",
                "private_ip_address": "10.148.37.204"
            },
            {
                "Name": "identity-prod-prod-bigtent-0525",
                "id": "i-66118253",
                "private_ip_address": "10.148.33.198"
            },
            {
                "Name": "identity-prod-prod-bigtent-0525",
                "id": "i-72118247",
                "private_ip_address": "10.148.35.127"
            }
        ]
    },
    "dbwrite-0525": {
        "dns_name": "internal-dbwrite-0525-170336074.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0525",
                "id": "i-60118255",
                "private_ip_address": "10.148.33.110"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0525",
                "id": "i-74118241",
                "private_ip_address": "10.148.37.86"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0525",
                "id": "i-7c118249",
                "private_ip_address": "10.148.35.245"
            }
        ]
    },
    "keysign-0525": {
        "dns_name": "internal-keysign-0525-944786300.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0525",
                "id": "i-0e11823b",
                "private_ip_address": "10.148.37.189"
            },
            {
                "Name": "identity-prod-prod-keysign-0525",
                "id": "i-70118245",
                "private_ip_address": "10.148.33.215"
            }
        ]
    },
    "persona-org-0525": {
        "dns_name": "persona-org-0525-1045101880.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-02118237",
                "private_ip_address": "10.148.33.58"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-04118231",
                "private_ip_address": "10.148.35.187"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-0c118239",
                "private_ip_address": "10.148.33.55"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-10118225",
                "private_ip_address": "10.148.37.120"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-12118227",
                "private_ip_address": "10.148.37.121"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-1811822d",
                "private_ip_address": "10.148.35.189"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-1a11822f",
                "private_ip_address": "10.148.35.188"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-00118235",
                "private_ip_address": "10.148.33.56"
            }
        ]
    },
    "proxy-0525": {
        "dns_name": "internal-proxy-0525-520279229.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0525",
                "id": "i-76118243",
                "private_ip_address": "10.148.37.44"
            },
            {
                "Name": "identity-prod-prod-proxy-0525",
                "id": "i-7e11824b",
                "private_ip_address": "10.148.35.135"
            }
        ]
    }
}
instance_ip_list
"10.148.33.176 10.148.35.87 10.148.37.86 10.148.35.245 10.148.37.189 10.148.37.93 10.148.33.94 10.148.35.135 10.148.35.189 10.148.33.55 10.148.37.121 10.148.33.163 10.148.33.110 10.148.37.44 10.148.34.189 10.148.35.187 10.148.33.56 10.148.33.101 10.148.35.127 10.148.35.188 10.148.37.204 10.148.33.58 10.148.37.120 10.148.33.215 10.148.32.223 10.148.33.198"
```

# Stack 0525 : Production : us-east-1
```
instances
{
    "i-0e08ec62": {
        "Name": "identity-prod-prod-graphite-0525",
        "private_ip_address": "10.146.37.176"
    },
    "i-1008ec7c": {
        "Name": "identity-prod-prod-keysign-0525",
        "private_ip_address": "10.146.37.149"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-3ee3c755": {
        "Name": "identity-prod-prod-bigtent-0525",
        "private_ip_address": "10.146.37.153"
    },
    "i-87e859ea": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.33.253"
    },
    "i-89e859e4": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.33.250"
    },
    "i-8a5f6fe9": {
        "Name": "identity-prod-prod-dbwrite-0525",
        "private_ip_address": "10.146.37.66"
    },
    "i-8be859e6": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.33.251"
    },
    "i-8c5f6fef": {
        "Name": "identity-prod-prod-proxy-0525",
        "private_ip_address": "10.146.37.77"
    },
    "i-a24ca2c8": {
        "Name": "identity-prod-prod-keysign-0525",
        "private_ip_address": "10.146.33.97"
    },
    "i-b27265db": {
        "Name": "identity-prod-prod-dbwrite-0525",
        "private_ip_address": "10.146.33.99"
    },
    "i-baf374d6": {
        "Name": "identity-prod-prod-bigtent-0525",
        "private_ip_address": "10.146.35.36"
    },
    "i-c9d37fa6": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.35.21"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
    },
    "i-cfd37fa0": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.35.22"
    },
    "i-d1baa3b9": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.33.213"
    },
    "i-d30fe2bc": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.146.32.223"
    },
    "i-d8dd1bb4": {
        "Name": "identity-prod-prod-proxy-0525",
        "private_ip_address": "10.146.33.27"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-dedd1bb2": {
        "Name": "identity-prod-prod-bigtent-0525",
        "private_ip_address": "10.146.33.222"
    },
    "i-f169d99b": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.37.75"
    },
    "i-f369d999": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.37.73"
    },
    "i-f569d99f": {
        "Name": "identity-prod-prod-webhead-0525",
        "private_ip_address": "10.146.37.74"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    },
    "i-fbd37f94": {
        "Name": "identity-prod-prod-admin-0525",
        "private_ip_address": "10.146.34.142"
    },
    "i-fdd37f92": {
        "Name": "identity-prod-prod-dbwrite-0525",
        "private_ip_address": "10.146.35.83"
    }
}
bastion_ip
"54.208.5.131"
load balancers
{
    "browserid-org-0525": {
        "dns_name": "browserid-org-0525-812196497.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-f569d99f",
                "private_ip_address": "10.146.37.74"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-87e859ea",
                "private_ip_address": "10.146.33.253"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-89e859e4",
                "private_ip_address": "10.146.33.250"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-8be859e6",
                "private_ip_address": "10.146.33.251"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-c9d37fa6",
                "private_ip_address": "10.146.35.21"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-cfd37fa0",
                "private_ip_address": "10.146.35.22"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-f169d99b",
                "private_ip_address": "10.146.37.75"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-f369d999",
                "private_ip_address": "10.146.37.73"
            }
        ]
    },
    "bt-login-persona-org-0525": {
        "dns_name": "bt-login-persona-org-0525-986548579.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0525",
                "id": "i-baf374d6",
                "private_ip_address": "10.146.35.36"
            },
            {
                "Name": "identity-prod-prod-bigtent-0525",
                "id": "i-dedd1bb2",
                "private_ip_address": "10.146.33.222"
            },
            {
                "Name": "identity-prod-prod-bigtent-0525",
                "id": "i-3ee3c755",
                "private_ip_address": "10.146.37.153"
            }
        ]
    },
    "dbwrite-0525": {
        "dns_name": "internal-dbwrite-0525-1427615210.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0525",
                "id": "i-b27265db",
                "private_ip_address": "10.146.33.99"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0525",
                "id": "i-8a5f6fe9",
                "private_ip_address": "10.146.37.66"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0525",
                "id": "i-fdd37f92",
                "private_ip_address": "10.146.35.83"
            }
        ]
    },
    "keysign-0525": {
        "dns_name": "internal-keysign-0525-1478756741.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0525",
                "id": "i-1008ec7c",
                "private_ip_address": "10.146.37.149"
            },
            {
                "Name": "identity-prod-prod-keysign-0525",
                "id": "i-a24ca2c8",
                "private_ip_address": "10.146.33.97"
            }
        ]
    },
    "persona-org-0525": {
        "dns_name": "persona-org-0525-1412484952.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-87e859ea",
                "private_ip_address": "10.146.33.253"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-89e859e4",
                "private_ip_address": "10.146.33.250"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-8be859e6",
                "private_ip_address": "10.146.33.251"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-c9d37fa6",
                "private_ip_address": "10.146.35.21"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-cfd37fa0",
                "private_ip_address": "10.146.35.22"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-f169d99b",
                "private_ip_address": "10.146.37.75"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-f369d999",
                "private_ip_address": "10.146.37.73"
            },
            {
                "Name": "identity-prod-prod-webhead-0525",
                "id": "i-f569d99f",
                "private_ip_address": "10.146.37.74"
            }
        ]
    },
    "proxy-0525": {
        "dns_name": "internal-proxy-0525-1144796721.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0525",
                "id": "i-d8dd1bb4",
                "private_ip_address": "10.146.33.27"
            },
            {
                "Name": "identity-prod-prod-proxy-0525",
                "id": "i-8c5f6fef",
                "private_ip_address": "10.146.37.77"
            }
        ]
    }
}
instance_ip_list
"10.146.32.223 10.146.33.97 10.146.37.43 10.146.33.251 10.146.35.83 10.146.33.253 10.146.35.21 10.146.33.99 10.146.35.36 10.146.37.74 10.146.35.22 10.146.37.176 10.146.33.27 10.146.37.73 10.146.33.149 10.146.37.77 10.146.37.66 10.146.37.149 10.146.33.250 10.146.33.213 10.146.33.222 10.146.33.98 10.146.37.75 10.146.34.142 10.146.37.153 10.146.35.96"
```