This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0604 : Staging : train-2013.05.22-2
```
instances
{
    "i-08e6953d": {
        "Name": "identity-dev-stage-dbwrite-0604",
        "private_ip_address": "10.148.29.85"
    },
    "i-0ae6953f": {
        "Name": "identity-dev-stage-keysign-0604",
        "private_ip_address": "10.148.29.51"
    },
    "i-44e69571": {
        "Name": "identity-dev-stage-graphite-0604",
        "private_ip_address": "10.148.25.15"
    },
    "i-46e69573": {
        "Name": "identity-dev-stage-proxy-0604",
        "private_ip_address": "10.148.25.246"
    },
    "i-56e69563": {
        "Name": "identity-dev-stage-admin-0604",
        "private_ip_address": "10.148.26.248"
    },
    "i-5ae6956f": {
        "Name": "identity-dev-stage-proxy-0604",
        "private_ip_address": "10.148.29.156"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-60e69555": {
        "Name": "identity-dev-stage-bigtent-0604",
        "private_ip_address": "10.148.29.184"
    },
    "i-62e69557": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.25.55"
    },
    "i-64e69551": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.27.41"
    },
    "i-66e69553": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.27.39"
    },
    "i-6ae6955f": {
        "Name": "identity-dev-stage-bigtent-0604",
        "private_ip_address": "10.148.25.164"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-6ce69559": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.25.54"
    },
    "i-6ee6955b": {
        "Name": "identity-dev-stage-bigtent-0604",
        "private_ip_address": "10.148.27.219"
    },
    "i-70e69545": {
        "Name": "identity-dev-stage-dbwrite-0604",
        "private_ip_address": "10.148.25.86"
    },
    "i-74e69541": {
        "Name": "identity-dev-stage-dbwrite-0604",
        "private_ip_address": "10.148.27.230"
    },
    "i-76e69543": {
        "Name": "identity-dev-stage-keysign-0604",
        "private_ip_address": "10.148.27.122"
    },
    "i-78e6954d": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.29.161"
    },
    "i-7ae6954f": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.27.40"
    },
    "i-7ce69549": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.29.158"
    },
    "i-7ee6954b": {
        "Name": "identity-dev-stage-webhead-0604",
        "private_ip_address": "10.148.29.159"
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
"54.218.4.46"
load balancers
{
    "bt-login-anosrep-org-0604": {
        "dns_name": "bt-login-anosrep-org-0604-1187595659.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0604",
                "id": "i-60e69555",
                "private_ip_address": "10.148.29.184"
            },
            {
                "Name": "identity-dev-stage-bigtent-0604",
                "id": "i-6ee6955b",
                "private_ip_address": "10.148.27.219"
            },
            {
                "Name": "identity-dev-stage-bigtent-0604",
                "id": "i-6ae6955f",
                "private_ip_address": "10.148.25.164"
            }
        ]
    },
    "dbwrite-0604": {
        "dns_name": "internal-dbwrite-0604-320297465.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0604",
                "id": "i-08e6953d",
                "private_ip_address": "10.148.29.85"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0604",
                "id": "i-74e69541",
                "private_ip_address": "10.148.27.230"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0604",
                "id": "i-70e69545",
                "private_ip_address": "10.148.25.86"
            }
        ]
    },
    "diresworb-org-0604": {
        "dns_name": "diresworb-org-0604-1495773701.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-62e69557",
                "private_ip_address": "10.148.25.55"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-64e69551",
                "private_ip_address": "10.148.27.41"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-66e69553",
                "private_ip_address": "10.148.27.39"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-6ce69559",
                "private_ip_address": "10.148.25.54"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-78e6954d",
                "private_ip_address": "10.148.29.161"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ee6954b",
                "private_ip_address": "10.148.29.159"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ae6954f",
                "private_ip_address": "10.148.27.40"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ce69549",
                "private_ip_address": "10.148.29.158"
            }
        ]
    },
    "keysign-0604": {
        "dns_name": "internal-keysign-0604-1198663556.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0604",
                "id": "i-0ae6953f",
                "private_ip_address": "10.148.29.51"
            },
            {
                "Name": "identity-dev-stage-keysign-0604",
                "id": "i-76e69543",
                "private_ip_address": "10.148.27.122"
            }
        ]
    },
    "proxy-0604": {
        "dns_name": "internal-proxy-0604-2092528991.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0604",
                "id": "i-5ae6956f",
                "private_ip_address": "10.148.29.156"
            },
            {
                "Name": "identity-dev-stage-proxy-0604",
                "id": "i-46e69573",
                "private_ip_address": "10.148.25.246"
            }
        ]
    },
    "w-anosrep-org-0604": {
        "dns_name": "w-anosrep-org-0604-56459894.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-62e69557",
                "private_ip_address": "10.148.25.55"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-64e69551",
                "private_ip_address": "10.148.27.41"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-66e69553",
                "private_ip_address": "10.148.27.39"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-6ce69559",
                "private_ip_address": "10.148.25.54"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-78e6954d",
                "private_ip_address": "10.148.29.161"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ee6954b",
                "private_ip_address": "10.148.29.159"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ae6954f",
                "private_ip_address": "10.148.27.40"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ce69549",
                "private_ip_address": "10.148.29.158"
            }
        ]
    },
    "w-login-anosrep-org-0604": {
        "dns_name": "w-login-anosrep-org-0604-1251783800.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-62e69557",
                "private_ip_address": "10.148.25.55"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-64e69551",
                "private_ip_address": "10.148.27.41"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-66e69553",
                "private_ip_address": "10.148.27.39"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-6ce69559",
                "private_ip_address": "10.148.25.54"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-78e6954d",
                "private_ip_address": "10.148.29.161"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ee6954b",
                "private_ip_address": "10.148.29.159"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ae6954f",
                "private_ip_address": "10.148.27.40"
            },
            {
                "Name": "identity-dev-stage-webhead-0604",
                "id": "i-7ce69549",
                "private_ip_address": "10.148.29.158"
            }
        ]
    }
}
instance_ip_list
"10.148.27.219 10.148.29.40 10.148.26.248 10.148.29.156 10.148.29.158 10.148.25.55 10.148.27.122 10.148.25.54 10.148.25.15 10.148.27.41 10.148.27.92 10.148.29.184 10.148.27.40 10.148.25.246 10.148.27.230 10.148.29.159 10.148.25.86 10.148.29.161 10.148.25.68 10.148.25.164 10.148.25.150 10.148.27.39 10.148.29.51 10.148.29.85"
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

# Stack 0613 : Production : train-2013.05.22-2 : us-east-1
```
instances
{
    "i-1882f073": {
        "Name": "identity-prod-prod-graphite-0613",
        "private_ip_address": "10.146.35.142"
    },
    "i-1a82f071": {
        "Name": "identity-prod-prod-admin-0613",
        "private_ip_address": "10.146.34.218"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-48af7629": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.33.76"
    },
    "i-4aaf762b": {
        "Name": "identity-prod-prod-dbwrite-0613",
        "private_ip_address": "10.146.33.43"
    },
    "i-4eaf762f": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.33.75"
    },
    "i-59244b36": {
        "Name": "identity-prod-prod-dbwrite-0613",
        "private_ip_address": "10.146.35.158"
    },
    "i-5d244b32": {
        "Name": "identity-prod-prod-proxy-0613",
        "private_ip_address": "10.146.35.58"
    },
    "i-75948f1e": {
        "Name": "identity-prod-prod-keysign-0613",
        "private_ip_address": "10.146.33.5"
    },
    "i-91e1b0f3": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.37.9"
    },
    "i-93e1b0f1": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.37.11"
    },
    "i-95e1b0f7": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.37.10"
    },
    "i-af6be7cd": {
        "Name": "identity-prod-prod-bigtent-0613",
        "private_ip_address": "10.146.33.103"
    },
    "i-c5927dad": {
        "Name": "identity-prod-prod-bigtent-0613",
        "private_ip_address": "10.146.35.62"
    },
    "i-c7927daf": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.35.250"
    },
    "i-c9927da1": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.35.249"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
    },
    "i-cb927da3": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.146.35.248"
    },
    "i-d1baa3b9": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.33.213"
    },
    "i-d30fe2bc": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.146.32.223"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-eaf29e80": {
        "Name": "identity-prod-prod-keysign-0613",
        "private_ip_address": "10.146.37.203"
    },
    "i-f509fd9d": {
        "Name": "identity-prod-prod-bigtent-0613",
        "private_ip_address": "10.146.37.84"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    },
    "i-f709fd9f": {
        "Name": "identity-prod-prod-proxy-0613",
        "private_ip_address": "10.146.37.146"
    },
    "i-f909fd91": {
        "Name": "identity-prod-prod-dbwrite-0613",
        "private_ip_address": "10.146.37.170"
    }
}
bastion_ip
"54.208.41.193"
load balancers
{
    "browserid-org-0613": {
        "dns_name": "browserid-org-0613-1179269645.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-48af7629",
                "private_ip_address": "10.146.33.76"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-4eaf762f",
                "private_ip_address": "10.146.33.75"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-91e1b0f3",
                "private_ip_address": "10.146.37.9"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-c9927da1",
                "private_ip_address": "10.146.35.249"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-93e1b0f1",
                "private_ip_address": "10.146.37.11"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-c7927daf",
                "private_ip_address": "10.146.35.250"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-95e1b0f7",
                "private_ip_address": "10.146.37.10"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-cb927da3",
                "private_ip_address": "10.146.35.248"
            }
        ]
    },
    "bt-login-persona-org-0613": {
        "dns_name": "bt-login-persona-org-0613-916825560.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0613",
                "id": "i-af6be7cd",
                "private_ip_address": "10.146.33.103"
            },
            {
                "Name": "identity-prod-prod-bigtent-0613",
                "id": "i-f509fd9d",
                "private_ip_address": "10.146.37.84"
            },
            {
                "Name": "identity-prod-prod-bigtent-0613",
                "id": "i-c5927dad",
                "private_ip_address": "10.146.35.62"
            }
        ]
    },
    "dbwrite-0613": {
        "dns_name": "internal-dbwrite-0613-589199493.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0613",
                "id": "i-59244b36",
                "private_ip_address": "10.146.35.158"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0613",
                "id": "i-f909fd91",
                "private_ip_address": "10.146.37.170"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0613",
                "id": "i-4aaf762b",
                "private_ip_address": "10.146.33.43"
            }
        ]
    },
    "keysign-0613": {
        "dns_name": "internal-keysign-0613-645326800.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0613",
                "id": "i-75948f1e",
                "private_ip_address": "10.146.33.5"
            },
            {
                "Name": "identity-prod-prod-keysign-0613",
                "id": "i-eaf29e80",
                "private_ip_address": "10.146.37.203"
            }
        ]
    },
    "persona-org-0613": {
        "dns_name": "persona-org-0613-606811413.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-4eaf762f",
                "private_ip_address": "10.146.33.75"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-48af7629",
                "private_ip_address": "10.146.33.76"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-91e1b0f3",
                "private_ip_address": "10.146.37.9"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-c9927da1",
                "private_ip_address": "10.146.35.249"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-93e1b0f1",
                "private_ip_address": "10.146.37.11"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-95e1b0f7",
                "private_ip_address": "10.146.37.10"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-c7927daf",
                "private_ip_address": "10.146.35.250"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-cb927da3",
                "private_ip_address": "10.146.35.248"
            }
        ]
    },
    "proxy-0613": {
        "dns_name": "internal-proxy-0613-2026928978.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0613",
                "id": "i-5d244b32",
                "private_ip_address": "10.146.35.58"
            },
            {
                "Name": "identity-prod-prod-proxy-0613",
                "id": "i-f709fd9f",
                "private_ip_address": "10.146.37.146"
            }
        ]
    }
}
instance_ip_list
"10.146.37.203 10.146.35.248 10.146.35.58 10.146.35.250 10.146.32.223 10.146.37.43 10.146.33.103 10.146.33.5 10.146.33.98 10.146.34.218 10.146.35.142 10.146.35.249 10.146.37.11 10.146.33.213 10.146.37.9 10.146.35.158 10.146.37.10 10.146.33.149 10.146.37.84 10.146.33.43 10.146.33.76 10.146.35.62 10.146.33.75 10.146.37.146 10.146.37.170 10.146.35.96"
```

# Stack 0613 : Production : train-2013.05.22-2 : us-west-2
```
instances
{
    "i-00a2f135": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.35.23"
    },
    "i-04a2f131": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.35.24"
    },
    "i-06a2f133": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.35.22"
    },
    "i-08a2f13d": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.33.179"
    },
    "i-0aa2f13f": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.33.181"
    },
    "i-0ca2f139": {
        "Name": "identity-prod-prod-bigtent-0613",
        "private_ip_address": "10.148.37.223"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-0ea1f23b": {
        "Name": "identity-prod-prod-admin-0613",
        "private_ip_address": "10.148.34.176"
    },
    "i-0ea2f13b": {
        "Name": "identity-prod-prod-dbwrite-0613",
        "private_ip_address": "10.148.35.202"
    },
    "i-10a2f125": {
        "Name": "identity-prod-prod-proxy-0613",
        "private_ip_address": "10.148.35.97"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-16a2f123": {
        "Name": "identity-prod-prod-graphite-0613",
        "private_ip_address": "10.148.33.69"
    },
    "i-1aa2f12f": {
        "Name": "identity-prod-prod-dbwrite-0613",
        "private_ip_address": "10.148.37.219"
    },
    "i-1ca2f129": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.37.126"
    },
    "i-1ea2f12b": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.37.127"
    },
    "i-2aa2f11f": {
        "Name": "identity-prod-prod-proxy-0613",
        "private_ip_address": "10.148.37.190"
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
    "i-70a0f345": {
        "Name": "identity-prod-prod-keysign-0613",
        "private_ip_address": "10.148.35.136"
    },
    "i-70a2f145": {
        "Name": "identity-prod-prod-dbwrite-0613",
        "private_ip_address": "10.148.33.8"
    },
    "i-72a2f147": {
        "Name": "identity-prod-prod-bigtent-0613",
        "private_ip_address": "10.148.33.7"
    },
    "i-74a2f141": {
        "Name": "identity-prod-prod-webhead-0613",
        "private_ip_address": "10.148.33.180"
    },
    "i-76a0f343": {
        "Name": "identity-prod-prod-keysign-0613",
        "private_ip_address": "10.148.37.217"
    },
    "i-76a2f143": {
        "Name": "identity-prod-prod-bigtent-0613",
        "private_ip_address": "10.148.35.231"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
bastion_ip
"54.218.30.203"
load balancers
{
    "browserid-org-0613": {
        "dns_name": "browserid-org-0613-565739463.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-00a2f135",
                "private_ip_address": "10.148.35.23"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-04a2f131",
                "private_ip_address": "10.148.35.24"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-06a2f133",
                "private_ip_address": "10.148.35.22"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-08a2f13d",
                "private_ip_address": "10.148.33.179"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-0aa2f13f",
                "private_ip_address": "10.148.33.181"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-1ca2f129",
                "private_ip_address": "10.148.37.126"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-1ea2f12b",
                "private_ip_address": "10.148.37.127"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-74a2f141",
                "private_ip_address": "10.148.33.180"
            }
        ]
    },
    "bt-login-persona-org-0613": {
        "dns_name": "bt-login-persona-org-0613-951988238.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0613",
                "id": "i-0ca2f139",
                "private_ip_address": "10.148.37.223"
            },
            {
                "Name": "identity-prod-prod-bigtent-0613",
                "id": "i-72a2f147",
                "private_ip_address": "10.148.33.7"
            },
            {
                "Name": "identity-prod-prod-bigtent-0613",
                "id": "i-76a2f143",
                "private_ip_address": "10.148.35.231"
            }
        ]
    },
    "dbwrite-0613": {
        "dns_name": "internal-dbwrite-0613-343010628.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0613",
                "id": "i-0ea2f13b",
                "private_ip_address": "10.148.35.202"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0613",
                "id": "i-1aa2f12f",
                "private_ip_address": "10.148.37.219"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0613",
                "id": "i-70a2f145",
                "private_ip_address": "10.148.33.8"
            }
        ]
    },
    "keysign-0613": {
        "dns_name": "internal-keysign-0613-2137933537.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0613",
                "id": "i-76a0f343",
                "private_ip_address": "10.148.37.217"
            },
            {
                "Name": "identity-prod-prod-keysign-0613",
                "id": "i-70a0f345",
                "private_ip_address": "10.148.35.136"
            }
        ]
    },
    "persona-org-0613": {
        "dns_name": "persona-org-0613-1373627114.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-1ea2f12b",
                "private_ip_address": "10.148.37.127"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-74a2f141",
                "private_ip_address": "10.148.33.180"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-1ca2f129",
                "private_ip_address": "10.148.37.126"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-00a2f135",
                "private_ip_address": "10.148.35.23"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-04a2f131",
                "private_ip_address": "10.148.35.24"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-06a2f133",
                "private_ip_address": "10.148.35.22"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-08a2f13d",
                "private_ip_address": "10.148.33.179"
            },
            {
                "Name": "identity-prod-prod-webhead-0613",
                "id": "i-0aa2f13f",
                "private_ip_address": "10.148.33.181"
            }
        ]
    },
    "proxy-0613": {
        "dns_name": "internal-proxy-0613-1084122655.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0613",
                "id": "i-10a2f125",
                "private_ip_address": "10.148.35.97"
            },
            {
                "Name": "identity-prod-prod-proxy-0613",
                "id": "i-2aa2f11f",
                "private_ip_address": "10.148.37.190"
            }
        ]
    }
}
instance_ip_list
"10.148.33.176 10.148.37.219 10.148.33.7 10.148.37.93 10.148.35.136 10.148.33.101 10.148.37.223 10.148.37.126 10.148.33.179 10.148.33.163 10.148.33.8 10.148.37.217 10.148.35.87 10.148.37.127 10.148.33.69 10.148.35.97 10.148.35.202 10.148.35.22 10.148.37.190 10.148.35.231 10.148.35.24 10.148.33.180 10.148.35.23 10.148.34.176 10.148.32.223 10.148.33.181"
```