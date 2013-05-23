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

# Stack 0522 : Production : us-west-2
```
instances
{
    "i-00b12535": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.35.245"
    },
    "i-02b12537": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.35.247"
    },
    "i-04b12531": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.37.96"
    },
    "i-06b12533": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.37.98"
    },
    "i-08b1253d": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.33.225"
    },
    "i-0cb12539": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.35.246"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-0eb1253b": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.33.224"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-1ab1252f": {
        "Name": "identity-prod-prod-webhead-0522",
        "private_ip_address": "10.148.37.97"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-54b12561": {
        "Name": "identity-prod-prod-proxy-0522",
        "private_ip_address": "10.148.33.76"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-62b12557": {
        "Name": "identity-prod-prod-keysign-0522",
        "private_ip_address": "10.148.33.202"
    },
    "i-64b12551": {
        "Name": "identity-prod-prod-keysign-0522",
        "private_ip_address": "10.148.37.161"
    },
    "i-66b12553": {
        "Name": "identity-prod-prod-bigtent-0522",
        "private_ip_address": "10.148.33.212"
    },
    "i-68b1255d": {
        "Name": "identity-prod-prod-dbwrite-0522",
        "private_ip_address": "10.148.33.128"
    },
    "i-6ab1255f": {
        "Name": "identity-prod-prod-proxy-0522",
        "private_ip_address": "10.148.35.105"
    },
    "i-6cb12559": {
        "Name": "identity-prod-prod-dbwrite-0522",
        "private_ip_address": "10.148.37.101"
    },
    "i-6eb1255b": {
        "Name": "identity-prod-prod-dbwrite-0522",
        "private_ip_address": "10.148.35.156"
    },
    "i-78b1254d": {
        "Name": "identity-prod-prod-admin-0522",
        "private_ip_address": "10.148.32.14"
    },
    "i-7ab1254f": {
        "Name": "identity-prod-prod-graphite-0522",
        "private_ip_address": "10.148.33.200"
    },
    "i-7cb12549": {
        "Name": "identity-prod-prod-bigtent-0522",
        "private_ip_address": "10.148.37.73"
    },
    "i-7eb1254b": {
        "Name": "identity-prod-prod-bigtent-0522",
        "private_ip_address": "10.148.35.108"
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
    "browserid-org-0522": {
        "dns_name": "browserid-org-0522-2075080912.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-04b12531",
                "private_ip_address": "10.148.37.96"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-00b12535",
                "private_ip_address": "10.148.35.245"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-02b12537",
                "private_ip_address": "10.148.35.247"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-06b12533",
                "private_ip_address": "10.148.37.98"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-08b1253d",
                "private_ip_address": "10.148.33.225"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-0cb12539",
                "private_ip_address": "10.148.35.246"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-0eb1253b",
                "private_ip_address": "10.148.33.224"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-1ab1252f",
                "private_ip_address": "10.148.37.97"
            }
        ]
    },
    "bt-login-persona-org-0522": {
        "dns_name": "bt-login-persona-org-0522-1149801751.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0522",
                "id": "i-66b12553",
                "private_ip_address": "10.148.33.212"
            },
            {
                "Name": "identity-prod-prod-bigtent-0522",
                "id": "i-7cb12549",
                "private_ip_address": "10.148.37.73"
            },
            {
                "Name": "identity-prod-prod-bigtent-0522",
                "id": "i-7eb1254b",
                "private_ip_address": "10.148.35.108"
            }
        ]
    },
    "dbwrite-0522": {
        "dns_name": "internal-dbwrite-0522-1986167663.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0522",
                "id": "i-6cb12559",
                "private_ip_address": "10.148.37.101"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0522",
                "id": "i-68b1255d",
                "private_ip_address": "10.148.33.128"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0522",
                "id": "i-6eb1255b",
                "private_ip_address": "10.148.35.156"
            }
        ]
    },
    "keysign-0522": {
        "dns_name": "internal-keysign-0522-1075251428.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0522",
                "id": "i-62b12557",
                "private_ip_address": "10.148.33.202"
            },
            {
                "Name": "identity-prod-prod-keysign-0522",
                "id": "i-64b12551",
                "private_ip_address": "10.148.37.161"
            }
        ]
    },
    "persona-org-0522": {
        "dns_name": "persona-org-0522-984034319.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-04b12531",
                "private_ip_address": "10.148.37.96"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-00b12535",
                "private_ip_address": "10.148.35.245"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-02b12537",
                "private_ip_address": "10.148.35.247"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-06b12533",
                "private_ip_address": "10.148.37.98"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-08b1253d",
                "private_ip_address": "10.148.33.225"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-0cb12539",
                "private_ip_address": "10.148.35.246"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-0eb1253b",
                "private_ip_address": "10.148.33.224"
            },
            {
                "Name": "identity-prod-prod-webhead-0522",
                "id": "i-1ab1252f",
                "private_ip_address": "10.148.37.97"
            }
        ]
    },
    "proxy-0522": {
        "dns_name": "internal-proxy-0522-112710980.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0522",
                "id": "i-54b12561",
                "private_ip_address": "10.148.33.76"
            },
            {
                "Name": "identity-prod-prod-proxy-0522",
                "id": "i-6ab1255f",
                "private_ip_address": "10.148.35.105"
            }
        ]
    }
}
instance_ip_list
"10.148.33.176 10.148.33.128 10.148.37.93 10.148.33.200 10.148.35.246 10.148.33.225 10.148.33.224 10.148.37.96 10.148.35.108 10.148.33.163 10.148.35.245 10.148.33.212 10.148.35.87 10.148.33.101 10.148.35.247 10.148.37.73 10.148.37.161 10.148.37.98 10.148.37.97 10.148.33.76 10.148.33.202 10.148.37.101 10.148.35.105 10.148.32.223 10.148.32.14 10.148.35.156"
```

# Stack 0523 : Production : us-west-2
```
instances
{
    "i-0048d935": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.35.4"
    },
    "i-0248d937": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.35.253"
    },
    "i-0448d931": {
        "Name": "identity-prod-prod-keysign-0523",
        "private_ip_address": "10.148.35.191"
    },
    "i-0648d933": {
        "Name": "identity-prod-prod-bigtent-0523",
        "private_ip_address": "10.148.33.62"
    },
    "i-0848d93d": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.33.130"
    },
    "i-0a48d93f": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.33.131"
    },
    "i-0c48d939": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.35.254"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-0e48d93b": {
        "Name": "identity-prod-prod-admin-0523",
        "private_ip_address": "10.148.32.174"
    },
    "i-1048d925": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.37.82"
    },
    "i-1248d927": {
        "Name": "identity-prod-prod-proxy-0523",
        "private_ip_address": "10.148.37.153"
    },
    "i-1448d921": {
        "Name": "identity-prod-prod-bigtent-0523",
        "private_ip_address": "10.148.37.27"
    },
    "i-1648d923": {
        "Name": "identity-prod-prod-keysign-0523",
        "private_ip_address": "10.148.37.229"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-1848d92d": {
        "Name": "identity-prod-prod-bigtent-0523",
        "private_ip_address": "10.148.35.212"
    },
    "i-1a48d92f": {
        "Name": "identity-prod-prod-proxy-0523",
        "private_ip_address": "10.148.35.91"
    },
    "i-1c48d929": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.37.81"
    },
    "i-1e48d92b": {
        "Name": "identity-prod-prod-graphite-0523",
        "private_ip_address": "10.148.37.137"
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
    "i-7048d945": {
        "Name": "identity-prod-prod-dbwrite-0523",
        "private_ip_address": "10.148.37.19"
    },
    "i-7448d941": {
        "Name": "identity-prod-prod-webhead-0523",
        "private_ip_address": "10.148.33.129"
    },
    "i-7848d94d": {
        "Name": "identity-prod-prod-dbwrite-0523",
        "private_ip_address": "10.148.33.231"
    },
    "i-7c48d949": {
        "Name": "identity-prod-prod-dbwrite-0523",
        "private_ip_address": "10.148.35.148"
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
    "browserid-org-0523": {
        "dns_name": "browserid-org-0523-1140775321.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-7448d941",
                "private_ip_address": "10.148.33.129"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0048d935",
                "private_ip_address": "10.148.35.4"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0248d937",
                "private_ip_address": "10.148.35.253"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0848d93d",
                "private_ip_address": "10.148.33.130"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0a48d93f",
                "private_ip_address": "10.148.33.131"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0c48d939",
                "private_ip_address": "10.148.35.254"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-1048d925",
                "private_ip_address": "10.148.37.82"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-1c48d929",
                "private_ip_address": "10.148.37.81"
            }
        ]
    },
    "bt-login-persona-org-0523": {
        "dns_name": "bt-login-persona-org-0523-1723850281.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0523",
                "id": "i-1448d921",
                "private_ip_address": "10.148.37.27"
            },
            {
                "Name": "identity-prod-prod-bigtent-0523",
                "id": "i-1848d92d",
                "private_ip_address": "10.148.35.212"
            },
            {
                "Name": "identity-prod-prod-bigtent-0523",
                "id": "i-0648d933",
                "private_ip_address": "10.148.33.62"
            }
        ]
    },
    "dbwrite-0523": {
        "dns_name": "internal-dbwrite-0523-251086167.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0523",
                "id": "i-7048d945",
                "private_ip_address": "10.148.37.19"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0523",
                "id": "i-7848d94d",
                "private_ip_address": "10.148.33.231"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0523",
                "id": "i-7c48d949",
                "private_ip_address": "10.148.35.148"
            }
        ]
    },
    "keysign-0523": {
        "dns_name": "internal-keysign-0523-2099430835.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0523",
                "id": "i-0448d931",
                "private_ip_address": "10.148.35.191"
            },
            {
                "Name": "identity-prod-prod-keysign-0523",
                "id": "i-1648d923",
                "private_ip_address": "10.148.37.229"
            }
        ]
    },
    "persona-org-0523": {
        "dns_name": "persona-org-0523-2099430286.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0048d935",
                "private_ip_address": "10.148.35.4"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0248d937",
                "private_ip_address": "10.148.35.253"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0848d93d",
                "private_ip_address": "10.148.33.130"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0a48d93f",
                "private_ip_address": "10.148.33.131"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-0c48d939",
                "private_ip_address": "10.148.35.254"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-1048d925",
                "private_ip_address": "10.148.37.82"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-1c48d929",
                "private_ip_address": "10.148.37.81"
            },
            {
                "Name": "identity-prod-prod-webhead-0523",
                "id": "i-7448d941",
                "private_ip_address": "10.148.33.129"
            }
        ]
    },
    "proxy-0523": {
        "dns_name": "internal-proxy-0523-1172346418.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0523",
                "id": "i-1248d927",
                "private_ip_address": "10.148.37.153"
            },
            {
                "Name": "identity-prod-prod-proxy-0523",
                "id": "i-1a48d92f",
                "private_ip_address": "10.148.35.91"
            }
        ]
    }
}
instance_ip_list
"10.148.33.129 10.148.33.176 10.148.37.137 10.148.37.93 10.148.33.131 10.148.35.253 10.148.37.81 10.148.32.174 10.148.33.163 10.148.35.4 10.148.35.87 10.148.33.101 10.148.37.19 10.148.35.91 10.148.37.229 10.148.37.27 10.148.35.148 10.148.33.231 10.148.35.254 10.148.37.82 10.148.33.130 10.148.35.191 10.148.32.223 10.148.33.62 10.148.35.212 10.148.37.153"
```