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

# Stack 0612 : Production : us-west-2 : train-2013.05.22-2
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
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-807524b5": {
        "Name": "identity-prod-prod-proxy-0612",
        "private_ip_address": "10.148.35.133"
    },
    "i-847524b1": {
        "Name": "identity-prod-prod-proxy-0612",
        "private_ip_address": "10.148.37.25"
    },
    "i-867524b3": {
        "Name": "identity-prod-prod-admin-0612",
        "private_ip_address": "10.148.36.197"
    },
    "i-907524a5": {
        "Name": "identity-prod-prod-bigtent-0612",
        "private_ip_address": "10.148.35.89"
    },
    "i-927524a7": {
        "Name": "identity-prod-prod-dbwrite-0612",
        "private_ip_address": "10.148.33.173"
    },
    "i-947524a1": {
        "Name": "identity-prod-prod-bigtent-0612",
        "private_ip_address": "10.148.37.8"
    },
    "i-967524a3": {
        "Name": "identity-prod-prod-keysign-0612",
        "private_ip_address": "10.148.35.178"
    },
    "i-9a7524af": {
        "Name": "identity-prod-prod-bigtent-0612",
        "private_ip_address": "10.148.33.27"
    },
    "i-9c7524a9": {
        "Name": "identity-prod-prod-graphite-0612",
        "private_ip_address": "10.148.35.82"
    },
    "i-a2752497": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.33.154"
    },
    "i-a4752491": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.35.225"
    },
    "i-a6752493": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.35.223"
    },
    "i-a875249d": {
        "Name": "identity-prod-prod-keysign-0612",
        "private_ip_address": "10.148.37.180"
    },
    "i-aa75249f": {
        "Name": "identity-prod-prod-dbwrite-0612",
        "private_ip_address": "10.148.35.50"
    },
    "i-ac752499": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.33.153"
    },
    "i-ae75249b": {
        "Name": "identity-prod-prod-dbwrite-0612",
        "private_ip_address": "10.148.37.167"
    },
    "i-b0752485": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.37.49"
    },
    "i-b2752487": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.37.50"
    },
    "i-ba75248f": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.35.224"
    },
    "i-bc752489": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.148.37.51"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
bastion_ip
"54.218.25.134"
load balancers
{
    "browserid-org-0612": {
        "dns_name": "browserid-org-0612-40333229.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-a6752493",
                "private_ip_address": "10.148.35.223"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ba75248f",
                "private_ip_address": "10.148.35.224"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-a4752491",
                "private_ip_address": "10.148.35.225"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ac752499",
                "private_ip_address": "10.148.33.153"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-a2752497",
                "private_ip_address": "10.148.33.154"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-b0752485",
                "private_ip_address": "10.148.37.49"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-b2752487",
                "private_ip_address": "10.148.37.50"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-bc752489",
                "private_ip_address": "10.148.37.51"
            }
        ]
    },
    "bt-login-persona-org-0612": {
        "dns_name": "bt-login-persona-org-0612-1012209156.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0612",
                "id": "i-907524a5",
                "private_ip_address": "10.148.35.89"
            },
            {
                "Name": "identity-prod-prod-bigtent-0612",
                "id": "i-947524a1",
                "private_ip_address": "10.148.37.8"
            },
            {
                "Name": "identity-prod-prod-bigtent-0612",
                "id": "i-9a7524af",
                "private_ip_address": "10.148.33.27"
            }
        ]
    },
    "dbwrite-0612": {
        "dns_name": "internal-dbwrite-0612-1363440112.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0612",
                "id": "i-aa75249f",
                "private_ip_address": "10.148.35.50"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0612",
                "id": "i-ae75249b",
                "private_ip_address": "10.148.37.167"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0612",
                "id": "i-927524a7",
                "private_ip_address": "10.148.33.173"
            }
        ]
    },
    "keysign-0612": {
        "dns_name": "internal-keysign-0612-788903916.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0612",
                "id": "i-a875249d",
                "private_ip_address": "10.148.37.180"
            },
            {
                "Name": "identity-prod-prod-keysign-0612",
                "id": "i-967524a3",
                "private_ip_address": "10.148.35.178"
            }
        ]
    },
    "persona-org-0612": {
        "dns_name": "persona-org-0612-187049022.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-a2752497",
                "private_ip_address": "10.148.33.154"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-a4752491",
                "private_ip_address": "10.148.35.225"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ac752499",
                "private_ip_address": "10.148.33.153"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-b0752485",
                "private_ip_address": "10.148.37.49"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-b2752487",
                "private_ip_address": "10.148.37.50"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-bc752489",
                "private_ip_address": "10.148.37.51"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-a6752493",
                "private_ip_address": "10.148.35.223"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ba75248f",
                "private_ip_address": "10.148.35.224"
            }
        ]
    },
    "proxy-0612": {
        "dns_name": "internal-proxy-0612-472396580.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0612",
                "id": "i-807524b5",
                "private_ip_address": "10.148.35.133"
            },
            {
                "Name": "identity-prod-prod-proxy-0612",
                "id": "i-847524b1",
                "private_ip_address": "10.148.37.25"
            }
        ]
    }
}
instance_ip_list
"10.148.35.133 10.148.37.93 10.148.37.49 10.148.33.176 10.148.36.197 10.148.33.154 10.148.33.153 10.148.33.27 10.148.35.223 10.148.35.224 10.148.37.51 10.148.35.87 10.148.33.101 10.148.35.178 10.148.37.50 10.148.37.180 10.148.35.89 10.148.37.25 10.148.37.8 10.148.32.223 10.148.33.173 10.148.35.82 10.148.33.163 10.148.35.50 10.148.37.167 10.148.35.225"
```

# Stack 0612 : Production : us-east-1 : train-2013.05.22-2
```
instances
{
    "i-116cf073": {
        "Name": "identity-prod-prod-dbwrite-0612",
        "private_ip_address": "10.146.33.158"
    },
    "i-176cf075": {
        "Name": "identity-prod-prod-admin-0612",
        "private_ip_address": "10.146.32.15"
    },
    "i-2b6cf049": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.33.155"
    },
    "i-2d6cf04f": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.33.156"
    },
    "i-2f6cf04d": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.33.157"
    },
    "i-394bae5b": {
        "Name": "identity-prod-prod-bigtent-0612",
        "private_ip_address": "10.146.33.170"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-745fa017": {
        "Name": "identity-prod-prod-graphite-0612",
        "private_ip_address": "10.146.35.116"
    },
    "i-7c5fa01f": {
        "Name": "identity-prod-prod-keysign-0612",
        "private_ip_address": "10.146.35.64"
    },
    "i-7e5fa01d": {
        "Name": "identity-prod-prod-bigtent-0612",
        "private_ip_address": "10.146.35.129"
    },
    "i-9e3500f4": {
        "Name": "identity-prod-prod-bigtent-0612",
        "private_ip_address": "10.146.37.178"
    },
    "i-c0b375ae": {
        "Name": "identity-prod-prod-proxy-0612",
        "private_ip_address": "10.146.33.112"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
    },
    "i-d1baa3b9": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.33.213"
    },
    "i-d2f39ebe": {
        "Name": "identity-prod-prod-proxy-0612",
        "private_ip_address": "10.146.35.209"
    },
    "i-d30fe2bc": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.146.32.223"
    },
    "i-d5bed9b8": {
        "Name": "identity-prod-prod-dbwrite-0612",
        "private_ip_address": "10.146.35.126"
    },
    "i-d756a6bf": {
        "Name": "identity-prod-prod-dbwrite-0612",
        "private_ip_address": "10.146.37.140"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-e356a68b": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.37.4"
    },
    "i-e5bed988": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.35.18"
    },
    "i-e7bed98a": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.35.19"
    },
    "i-ed56a685": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.37.254"
    },
    "i-ef56a687": {
        "Name": "identity-prod-prod-webhead-0612",
        "private_ip_address": "10.146.37.253"
    },
    "i-f08a4791": {
        "Name": "identity-prod-prod-keysign-0612",
        "private_ip_address": "10.146.37.174"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    }
}
bastion_ip
"54.208.9.32"
load balancers
{
    "browserid-org-0612": {
        "dns_name": "browserid-org-0612-1526122010.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-2f6cf04d",
                "private_ip_address": "10.146.33.157"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ef56a687",
                "private_ip_address": "10.146.37.253"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-2b6cf049",
                "private_ip_address": "10.146.33.155"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-2d6cf04f",
                "private_ip_address": "10.146.33.156"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-e356a68b",
                "private_ip_address": "10.146.37.4"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-e5bed988",
                "private_ip_address": "10.146.35.18"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-e7bed98a",
                "private_ip_address": "10.146.35.19"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ed56a685",
                "private_ip_address": "10.146.37.254"
            }
        ]
    },
    "bt-login-persona-org-0612": {
        "dns_name": "bt-login-persona-org-0612-286461999.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0612",
                "id": "i-394bae5b",
                "private_ip_address": "10.146.33.170"
            },
            {
                "Name": "identity-prod-prod-bigtent-0612",
                "id": "i-7e5fa01d",
                "private_ip_address": "10.146.35.129"
            },
            {
                "Name": "identity-prod-prod-bigtent-0612",
                "id": "i-9e3500f4",
                "private_ip_address": "10.146.37.178"
            }
        ]
    },
    "dbwrite-0612": {
        "dns_name": "internal-dbwrite-0612-1234690742.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0612",
                "id": "i-116cf073",
                "private_ip_address": "10.146.33.158"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0612",
                "id": "i-d5bed9b8",
                "private_ip_address": "10.146.35.126"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0612",
                "id": "i-d756a6bf",
                "private_ip_address": "10.146.37.140"
            }
        ]
    },
    "keysign-0612": {
        "dns_name": "internal-keysign-0612-1189438253.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0612",
                "id": "i-f08a4791",
                "private_ip_address": "10.146.37.174"
            },
            {
                "Name": "identity-prod-prod-keysign-0612",
                "id": "i-7c5fa01f",
                "private_ip_address": "10.146.35.64"
            }
        ]
    },
    "persona-org-0612": {
        "dns_name": "persona-org-0612-1007129981.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-e356a68b",
                "private_ip_address": "10.146.37.4"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-e5bed988",
                "private_ip_address": "10.146.35.18"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-e7bed98a",
                "private_ip_address": "10.146.35.19"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ed56a685",
                "private_ip_address": "10.146.37.254"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-2f6cf04d",
                "private_ip_address": "10.146.33.157"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-ef56a687",
                "private_ip_address": "10.146.37.253"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-2b6cf049",
                "private_ip_address": "10.146.33.155"
            },
            {
                "Name": "identity-prod-prod-webhead-0612",
                "id": "i-2d6cf04f",
                "private_ip_address": "10.146.33.156"
            }
        ]
    },
    "proxy-0612": {
        "dns_name": "internal-proxy-0612-1119362778.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0612",
                "id": "i-d2f39ebe",
                "private_ip_address": "10.146.35.209"
            },
            {
                "Name": "identity-prod-prod-proxy-0612",
                "id": "i-c0b375ae",
                "private_ip_address": "10.146.33.112"
            }
        ]
    }
}
instance_ip_list
"10.146.32.223 10.146.35.116 10.146.35.64 10.146.33.98 10.146.37.174 10.146.37.254 10.146.33.158 10.146.35.126 10.146.35.209 10.146.37.178 10.146.37.253 10.146.33.112 10.146.35.19 10.146.33.155 10.146.33.156 10.146.32.15 10.146.33.149 10.146.33.157 10.146.33.170 10.146.37.43 10.146.37.4 10.146.33.213 10.146.35.129 10.146.37.140 10.146.35.18 10.146.35.96"
```