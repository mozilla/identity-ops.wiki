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

# Stack 0523 : Production : us-west-2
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
    "i-3071e005": {
        "Name": "identity-prod-prod-admin-0523",
        "private_ip_address": "10.148.34.66"
    },
    "i-3671e003": {
        "Name": "identity-prod-prod-graphite-0523",
        "private_ip_address": "10.148.35.169"
    },
    "i-3871e00d": {
        "Name": "identity-prod-prod-dbwrite-0523",
        "private_ip_address": "10.148.33.208"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-3c71e009": {
        "Name": "identity-prod-prod-dbwrite-0523",
        "private_ip_address": "10.148.37.141"
    },
    "i-3e71e00b": {
        "Name": "identity-prod-prod-dbwrite-0523",
        "private_ip_address": "10.148.35.218"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-c04edff5": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.33.211"
    },
    "i-c24edff7": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.33.213"
    },
    "i-c44edff1": {
        "Name": "identity-prod-prod-proxy-0523",
        "private_ip_address": "10.148.37.182"
    },
    "i-cc4edff9": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.33.210"
    },
    "i-ce4edffb": {
        "Name": "identity-prod-prod-proxy-0523",
        "private_ip_address": "10.148.35.84"
    },
    "i-d24edfe7": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.37.136"
    },
    "i-d84edfed": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.35.40"
    },
    "i-da4edfef": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.35.39"
    },
    "i-dc4edfe9": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.37.135"
    },
    "i-de4edfeb": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.35.41"
    },
    "i-e04edfd5": {
        "Name": "identity-prod-prod-bigtent-0523",
        "private_ip_address": "10.148.35.201"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    },
    "i-e24edfd7": {
        "Name": "identity-prod-prod-bigtent-0523",
        "private_ip_address": "10.148.33.243"
    },
    "i-e84edfdd": {
        "Name": "identity-prod-prod-keysign-0523",
        "private_ip_address": "10.148.33.115"
    },
    "i-ee4edfdb": {
        "Name": "identity-prod-prod-keysign-0523",
        "private_ip_address": "10.148.37.15"
    },
    "i-fa4edfcf": {
        "Name": "identity-prod-prod-bigtent-0523",
        "private_ip_address": "10.148.37.11"
    }
}
bastion_ip
"54.244.38.30"
load balancers
{
    "browserid-org-0523": {
        "dns_name": "browserid-org-0523-882137569.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-cc4edff9",
                "private_ip_address": "10.148.33.210"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-c04edff5",
                "private_ip_address": "10.148.33.211"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-d24edfe7",
                "private_ip_address": "10.148.37.136"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-d84edfed",
                "private_ip_address": "10.148.35.40"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-da4edfef",
                "private_ip_address": "10.148.35.39"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-dc4edfe9",
                "private_ip_address": "10.148.37.135"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-de4edfeb",
                "private_ip_address": "10.148.35.41"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-c24edff7",
                "private_ip_address": "10.148.33.213"
            }
        ]
    },
    "bt-login-persona-org-0523": {
        "dns_name": "bt-login-persona-org-0523-1366603691.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0523",
                "id": "i-e04edfd5",
                "private_ip_address": "10.148.35.201"
            },
            {
                "Name": "identity-prod-prod-bigtent-0523",
                "id": "i-e24edfd7",
                "private_ip_address": "10.148.33.243"
            },
            {
                "Name": "identity-prod-prod-bigtent-0523",
                "id": "i-fa4edfcf",
                "private_ip_address": "10.148.37.11"
            }
        ]
    },
    "dbwrite-0523": {
        "dns_name": "internal-dbwrite-0523-1229294585.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0523",
                "id": "i-3871e00d",
                "private_ip_address": "10.148.33.208"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0523",
                "id": "i-3c71e009",
                "private_ip_address": "10.148.37.141"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0523",
                "id": "i-3e71e00b",
                "private_ip_address": "10.148.35.218"
            }
        ]
    },
    "keysign-0523": {
        "dns_name": "internal-keysign-0523-468671815.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0523",
                "id": "i-e84edfdd",
                "private_ip_address": "10.148.33.115"
            },
            {
                "Name": "identity-prod-prod-keysign-0523",
                "id": "i-ee4edfdb",
                "private_ip_address": "10.148.37.15"
            }
        ]
    },
    "persona-org-0523": {
        "dns_name": "persona-org-0523-2078469415.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-c24edff7",
                "private_ip_address": "10.148.33.213"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-c04edff5",
                "private_ip_address": "10.148.33.211"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-cc4edff9",
                "private_ip_address": "10.148.33.210"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-d24edfe7",
                "private_ip_address": "10.148.37.136"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-d84edfed",
                "private_ip_address": "10.148.35.40"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-da4edfef",
                "private_ip_address": "10.148.35.39"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-dc4edfe9",
                "private_ip_address": "10.148.37.135"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-de4edfeb",
                "private_ip_address": "10.148.35.41"
            }
        ]
    },
    "proxy-0523": {
        "dns_name": "internal-proxy-0523-356475420.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0523",
                "id": "i-c44edff1",
                "private_ip_address": "10.148.37.182"
            },
            {
                "Name": "identity-prod-prod-proxy-0523",
                "id": "i-ce4edffb",
                "private_ip_address": "10.148.35.84"
            }
        ]
    }
}
instance_ip_list
"10.148.35.41 10.148.35.40 10.148.33.176 10.148.37.135 10.148.35.169 10.148.37.182 10.148.35.218 10.148.33.210 10.148.37.11 10.148.33.163 10.148.35.201 10.148.37.93 10.148.33.208 10.148.37.141 10.148.35.87 10.148.35.39 10.148.33.101 10.148.33.243 10.148.33.211 10.148.34.66 10.148.37.15 10.148.33.213 10.148.32.223 10.148.37.136 10.148.35.84 10.148.33.115"
```

# Stack 0524 : Production : us-west-2
```
instances
{
    "i-044dde31": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.35.100"
    },
    "i-0c4dde39": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.33.189"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-0e4dde3b": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.33.190"
    },
    "i-124dde27": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.37.233"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-184dde2d": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.35.99"
    },
    "i-1a4dde2f": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.35.98"
    },
    "i-1c4dde29": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.37.234"
    },
    "i-1e4dde2b": {
        "Name": "identity-prod-prod-webhead-0524",
        "private_ip_address": "10.148.37.231"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-464dde73": {
        "Name": "identity-prod-prod-graphite-0524",
        "private_ip_address": "10.148.37.245"
    },
    "i-544dde61": {
        "Name": "identity-prod-prod-proxy-0524",
        "private_ip_address": "10.148.33.192"
    },
    "i-564dde63": {
        "Name": "identity-prod-prod-keysign-0524",
        "private_ip_address": "10.148.35.231"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-644dde51": {
        "Name": "identity-prod-prod-dbwrite-0524",
        "private_ip_address": "10.148.33.37"
    },
    "i-6a4dde5f": {
        "Name": "identity-prod-prod-admin-0524",
        "private_ip_address": "10.148.36.73"
    },
    "i-6c4dde59": {
        "Name": "identity-prod-prod-proxy-0524",
        "private_ip_address": "10.148.35.38"
    },
    "i-6e4dde5b": {
        "Name": "identity-prod-prod-keysign-0524",
        "private_ip_address": "10.148.37.225"
    },
    "i-704dde45": {
        "Name": "identity-prod-prod-bigtent-0524",
        "private_ip_address": "10.148.35.250"
    },
    "i-744dde41": {
        "Name": "identity-prod-prod-bigtent-0524",
        "private_ip_address": "10.148.37.212"
    },
    "i-784dde4d": {
        "Name": "identity-prod-prod-dbwrite-0524",
        "private_ip_address": "10.148.35.36"
    },
    "i-7c4dde49": {
        "Name": "identity-prod-prod-bigtent-0524",
        "private_ip_address": "10.148.33.246"
    },
    "i-7e4dde4b": {
        "Name": "identity-prod-prod-dbwrite-0524",
        "private_ip_address": "10.148.37.158"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
bastion_ip
"50.112.174.204"
load balancers
{
    "browserid-org-0524": {
        "dns_name": "browserid-org-0524-1542172412.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-044dde31",
                "private_ip_address": "10.148.35.100"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-0c4dde39",
                "private_ip_address": "10.148.33.189"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-0e4dde3b",
                "private_ip_address": "10.148.33.190"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-124dde27",
                "private_ip_address": "10.148.37.233"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-184dde2d",
                "private_ip_address": "10.148.35.99"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-1a4dde2f",
                "private_ip_address": "10.148.35.98"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-1c4dde29",
                "private_ip_address": "10.148.37.234"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-1e4dde2b",
                "private_ip_address": "10.148.37.231"
            }
        ]
    },
    "bt-login-persona-org-0524": {
        "dns_name": "bt-login-persona-org-0524-956069474.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0524",
                "id": "i-744dde41",
                "private_ip_address": "10.148.37.212"
            },
            {
                "Name": "identity-prod-prod-bigtent-0524",
                "id": "i-7c4dde49",
                "private_ip_address": "10.148.33.246"
            },
            {
                "Name": "identity-prod-prod-bigtent-0524",
                "id": "i-704dde45",
                "private_ip_address": "10.148.35.250"
            }
        ]
    },
    "dbwrite-0524": {
        "dns_name": "internal-dbwrite-0524-73017542.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0524",
                "id": "i-644dde51",
                "private_ip_address": "10.148.33.37"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0524",
                "id": "i-784dde4d",
                "private_ip_address": "10.148.35.36"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0524",
                "id": "i-7e4dde4b",
                "private_ip_address": "10.148.37.158"
            }
        ]
    },
    "keysign-0524": {
        "dns_name": "internal-keysign-0524-1163210569.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0524",
                "id": "i-564dde63",
                "private_ip_address": "10.148.35.231"
            },
            {
                "Name": "identity-prod-prod-keysign-0524",
                "id": "i-6e4dde5b",
                "private_ip_address": "10.148.37.225"
            }
        ]
    },
    "persona-org-0524": {
        "dns_name": "persona-org-0524-2043586040.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-044dde31",
                "private_ip_address": "10.148.35.100"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-0c4dde39",
                "private_ip_address": "10.148.33.189"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-0e4dde3b",
                "private_ip_address": "10.148.33.190"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-124dde27",
                "private_ip_address": "10.148.37.233"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-184dde2d",
                "private_ip_address": "10.148.35.99"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-1a4dde2f",
                "private_ip_address": "10.148.35.98"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-1c4dde29",
                "private_ip_address": "10.148.37.234"
            },
            {
                "Name": "identity-prod-prod-webhead-0524",
                "id": "i-1e4dde2b",
                "private_ip_address": "10.148.37.231"
            }
        ]
    },
    "proxy-0524": {
        "dns_name": "internal-proxy-0524-241537748.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0524",
                "id": "i-6c4dde59",
                "private_ip_address": "10.148.35.38"
            },
            {
                "Name": "identity-prod-prod-proxy-0524",
                "id": "i-544dde61",
                "private_ip_address": "10.148.33.192"
            }
        ]
    }
}
instance_ip_list
"10.148.33.176 10.148.35.36 10.148.33.189 10.148.37.93 10.148.35.250 10.148.33.192 10.148.37.245 10.148.35.98 10.148.37.234 10.148.33.37 10.148.33.163 10.148.35.231 10.148.33.246 10.148.35.87 10.148.33.101 10.148.35.99 10.148.37.233 10.148.33.190 10.148.37.212 10.148.36.73 10.148.35.100 10.148.37.231 10.148.32.223 10.148.37.225 10.148.37.158 10.148.35.38"
```