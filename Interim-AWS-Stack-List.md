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

# Stack 0417 : Staging
* Scaled for load testing
* detailed cloudwatch monitoring
* new AMIs
* KPI enabled
* live in Dynect
```
name
old physical IP
ELB

anosrep.org login.anosrep.org www.anosrep.org
63.245.209.240
w-anosrep-org-0417-1536707550.us-west-2.elb.amazonaws.com

static.login.anosrep.org verifier.login.anosrep.org
63.245.209.239
w-login-anosrep-org-0417-367981232.us-west-2.elb.amazonaws.com

yahoo.login.anosrep.org google.login.anosrep.org microsoft.login.anosrep.org
63.245.209.242
bt-login-anosrep-org-0417-1915421664.us-west-2.elb.amazonaws.com
```
```
instances
{
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-814fa2b4": {
        "Name": "identity-dev-stage-bigtent-0417",
        "private_ip_address": "10.148.27.176"
    },
    "i-854fa2b0": {
        "Name": "identity-dev-stage-bigtent-0417",
        "private_ip_address": "10.148.29.86"
    },
    "i-894fa2bc": {
        "Name": "identity-dev-stage-dbwrite-0417",
        "private_ip_address": "10.148.29.108"
    },
    "i-8d4fa2b8": {
        "Name": "identity-dev-stage-admin-0417",
        "private_ip_address": "10.148.28.177"
    },
    "i-8f4fa2ba": {
        "Name": "identity-dev-stage-bigtent-0417",
        "private_ip_address": "10.148.25.207"
    },
    "i-934fa2a6": {
        "Name": "identity-dev-stage-keysign-0417",
        "private_ip_address": "10.148.29.241"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-974fa2a2": {
        "Name": "identity-dev-stage-proxy-0417",
        "private_ip_address": "10.148.27.77"
    },
    "i-994fa2ac": {
        "Name": "identity-dev-stage-keysign-0417",
        "private_ip_address": "10.148.27.152"
    },
    "i-9f4fa2aa": {
        "Name": "identity-dev-stage-proxy-0417",
        "private_ip_address": "10.148.25.222"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e54fa2d0": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.25.190"
    },
    "i-e74fa2d2": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.25.189"
    },
    "i-f14fa2c4": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.29.26"
    },
    "i-f34fa2c6": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.29.28"
    },
    "i-f54fa2c0": {
        "Name": "identity-dev-stage-dbwrite-0417",
        "private_ip_address": "10.148.27.194"
    },
    "i-f74fa2c2": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.29.27"
    },
    "i-f94fa2cc": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.27.177"
    },
    "i-fb4fa2ce": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.27.179"
    },
    "i-fd4fa2c8": {
        "Name": "identity-dev-stage-dbwrite-0417",
        "private_ip_address": "10.148.25.72"
    },
    "i-ff4fa2ca": {
        "Name": "identity-dev-stage-webhead-0417",
        "private_ip_address": "10.148.27.178"
    }
}
bastion_ip
"50.112.190.140"
load balancers
{
    "bt-login-anosrep-org-0417": {
        "dns_name": "bt-login-anosrep-org-0417-1915421664.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0417",
                "id": "i-814fa2b4",
                "private_ip_address": "10.148.27.176"
            },
            {
                "Name": "identity-dev-stage-bigtent-0417",
                "id": "i-854fa2b0",
                "private_ip_address": "10.148.29.86"
            },
            {
                "Name": "identity-dev-stage-bigtent-0417",
                "id": "i-8f4fa2ba",
                "private_ip_address": "10.148.25.207"
            }
        ]
    },
    "dbwrite-0417": {
        "dns_name": "internal-dbwrite-0417-1706134312.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0417",
                "id": "i-f54fa2c0",
                "private_ip_address": "10.148.27.194"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0417",
                "id": "i-fd4fa2c8",
                "private_ip_address": "10.148.25.72"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0417",
                "id": "i-894fa2bc",
                "private_ip_address": "10.148.29.108"
            }
        ]
    },
    "diresworb-org-0417": {
        "dns_name": "diresworb-org-0417-273137982.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e54fa2d0",
                "private_ip_address": "10.148.25.190"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e74fa2d2",
                "private_ip_address": "10.148.25.189"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f14fa2c4",
                "private_ip_address": "10.148.29.26"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f34fa2c6",
                "private_ip_address": "10.148.29.28"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f74fa2c2",
                "private_ip_address": "10.148.29.27"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f94fa2cc",
                "private_ip_address": "10.148.27.177"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-fb4fa2ce",
                "private_ip_address": "10.148.27.179"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-ff4fa2ca",
                "private_ip_address": "10.148.27.178"
            }
        ]
    },
    "keysign-0417": {
        "dns_name": "internal-keysign-0417-351077228.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0417",
                "id": "i-994fa2ac",
                "private_ip_address": "10.148.27.152"
            },
            {
                "Name": "identity-dev-stage-keysign-0417",
                "id": "i-934fa2a6",
                "private_ip_address": "10.148.29.241"
            }
        ]
    },
    "proxy-0417": {
        "dns_name": "internal-proxy-0417-1680822405.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0417",
                "id": "i-974fa2a2",
                "private_ip_address": "10.148.27.77"
            },
            {
                "Name": "identity-dev-stage-proxy-0417",
                "id": "i-9f4fa2aa",
                "private_ip_address": "10.148.25.222"
            }
        ]
    },
    "w-anosrep-org-0417": {
        "dns_name": "w-anosrep-org-0417-1536707550.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e54fa2d0",
                "private_ip_address": "10.148.25.190"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e74fa2d2",
                "private_ip_address": "10.148.25.189"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f14fa2c4",
                "private_ip_address": "10.148.29.26"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f34fa2c6",
                "private_ip_address": "10.148.29.28"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f74fa2c2",
                "private_ip_address": "10.148.29.27"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f94fa2cc",
                "private_ip_address": "10.148.27.177"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-fb4fa2ce",
                "private_ip_address": "10.148.27.179"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-ff4fa2ca",
                "private_ip_address": "10.148.27.178"
            }
        ]
    },
    "w-login-anosrep-org-0417": {
        "dns_name": "w-login-anosrep-org-0417-367981232.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e54fa2d0",
                "private_ip_address": "10.148.25.190"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-e74fa2d2",
                "private_ip_address": "10.148.25.189"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f14fa2c4",
                "private_ip_address": "10.148.29.26"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f34fa2c6",
                "private_ip_address": "10.148.29.28"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f74fa2c2",
                "private_ip_address": "10.148.29.27"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-f94fa2cc",
                "private_ip_address": "10.148.27.177"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-fb4fa2ce",
                "private_ip_address": "10.148.27.179"
            },
            {
                "Name": "identity-dev-stage-webhead-0417",
                "id": "i-ff4fa2ca",
                "private_ip_address": "10.148.27.178"
            }
        ]
    }
}
instance_ip_list
"10.148.27.178 10.148.29.28 10.148.29.108 10.148.29.40 10.148.25.190 10.148.28.177 10.148.29.27 10.148.27.179 10.148.25.189 10.148.25.68 10.148.27.194 10.148.27.92 10.148.25.222 10.148.27.176 10.148.27.177 10.148.27.152 10.148.29.86 10.148.29.26 10.148.27.77 10.148.25.207 10.148.25.72 10.148.29.241"
```

# Stack 0423 : Staging
```
instances
{
    "i-020bf537": {
        "Name": "identity-dev-stage-admin-0423",
        "private_ip_address": "10.148.26.108"
    },
    "i-540bf561": {
        "Name": "identity-dev-stage-bigtent-0423",
        "private_ip_address": "10.148.27.172"
    },
    "i-560bf563": {
        "Name": "identity-dev-stage-bigtent-0423",
        "private_ip_address": "10.148.25.119"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-600bf555": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.25.144"
    },
    "i-620bf557": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.25.142"
    },
    "i-640bf551": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.27.17"
    },
    "i-660bf553": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.27.18"
    },
    "i-680bf55d": {
        "Name": "identity-dev-stage-bigtent-0423",
        "private_ip_address": "10.148.29.131"
    },
    "i-6c0bf559": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.25.143"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-720bf547": {
        "Name": "identity-dev-stage-keysign-0423",
        "private_ip_address": "10.148.29.170"
    },
    "i-740bf541": {
        "Name": "identity-dev-stage-proxy-0423",
        "private_ip_address": "10.148.29.9"
    },
    "i-760bf543": {
        "Name": "identity-dev-stage-proxy-0423",
        "private_ip_address": "10.148.27.108"
    },
    "i-780bf54d": {
        "Name": "identity-dev-stage-keysign-0423",
        "private_ip_address": "10.148.25.127"
    },
    "i-7a0bf54f": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.27.19"
    },
    "i-7c0bf549": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.29.119"
    },
    "i-7e0bf54b": {
        "Name": "identity-dev-stage-webhead-0423",
        "private_ip_address": "10.148.29.117"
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
"54.244.14.182"
load balancers
{
    "bt-login-anosrep-org-0423": {
        "dns_name": "bt-login-anosrep-org-0423-2057269565.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0423",
                "id": "i-540bf561",
                "private_ip_address": "10.148.27.172"
            },
            {
                "Name": "identity-dev-stage-bigtent-0423",
                "id": "i-560bf563",
                "private_ip_address": "10.148.25.119"
            },
            {
                "Name": "identity-dev-stage-bigtent-0423",
                "id": "i-680bf55d",
                "private_ip_address": "10.148.29.131"
            }
        ]
    },
    "dbwrite-0423": {
        "dns_name": "internal-dbwrite-0423-2022628798.us-west-2.elb.amazonaws.com",
        "instances": []
    },
    "diresworb-org-0423": {
        "dns_name": "diresworb-org-0423-558071977.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-620bf557",
                "private_ip_address": "10.148.25.142"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-600bf555",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-640bf551",
                "private_ip_address": "10.148.27.17"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-660bf553",
                "private_ip_address": "10.148.27.18"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-6c0bf559",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7a0bf54f",
                "private_ip_address": "10.148.27.19"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7c0bf549",
                "private_ip_address": "10.148.29.119"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7e0bf54b",
                "private_ip_address": "10.148.29.117"
            }
        ]
    },
    "keysign-0423": {
        "dns_name": "internal-keysign-0423-1042306010.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0423",
                "id": "i-780bf54d",
                "private_ip_address": "10.148.25.127"
            },
            {
                "Name": "identity-dev-stage-keysign-0423",
                "id": "i-720bf547",
                "private_ip_address": "10.148.29.170"
            }
        ]
    },
    "proxy-0423": {
        "dns_name": "internal-proxy-0423-1348615891.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0423",
                "id": "i-760bf543",
                "private_ip_address": "10.148.27.108"
            },
            {
                "Name": "identity-dev-stage-proxy-0423",
                "id": "i-740bf541",
                "private_ip_address": "10.148.29.9"
            }
        ]
    },
    "w-anosrep-org-0423": {
        "dns_name": "w-anosrep-org-0423-56249563.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-620bf557",
                "private_ip_address": "10.148.25.142"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-640bf551",
                "private_ip_address": "10.148.27.17"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-600bf555",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-660bf553",
                "private_ip_address": "10.148.27.18"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-6c0bf559",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7a0bf54f",
                "private_ip_address": "10.148.27.19"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7c0bf549",
                "private_ip_address": "10.148.29.119"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7e0bf54b",
                "private_ip_address": "10.148.29.117"
            }
        ]
    },
    "w-login-anosrep-org-0423": {
        "dns_name": "w-login-anosrep-org-0423-326462847.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-600bf555",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-620bf557",
                "private_ip_address": "10.148.25.142"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-640bf551",
                "private_ip_address": "10.148.27.17"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-660bf553",
                "private_ip_address": "10.148.27.18"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-6c0bf559",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7a0bf54f",
                "private_ip_address": "10.148.27.19"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7c0bf549",
                "private_ip_address": "10.148.29.119"
            },
            {
                "Name": "identity-dev-stage-webhead-0423",
                "id": "i-7e0bf54b",
                "private_ip_address": "10.148.29.117"
            }
        ]
    }
}
instance_ip_list
"10.148.27.17 10.148.25.119 10.148.25.150 10.148.29.9 10.148.29.119 10.148.29.40 10.148.25.127 10.148.27.108 10.148.25.143 10.148.29.170 10.148.27.18 10.148.29.117 10.148.29.131 10.148.26.108 10.148.27.172 10.148.25.142 10.148.27.92 10.148.27.19 10.148.25.144 10.148.25.68"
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