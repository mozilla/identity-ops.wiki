This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

All details about accessing hosts and about monitoring can be found in the [[Access Guide]]

# Stack 0726 : us-west-2 : prod
```
instances
{
    "i-0048d137": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.35.34"
    },
    "i-0248d135": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.35.35"
    },
    "i-0448d133": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.35.36"
    },
    "i-0a48d13d": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.33.70"
    },
    "i-0c48d13b": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.33.72"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-0e48d139": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.33.73"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-1a48d12d": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.37.12"
    },
    "i-1c48d12b": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.148.37.13"
    },
    "i-1cda4f2b": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.33.232"
    },
    "i-3a21260f": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.148.34.50"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-3e0b1b0b": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.148.34.137"
    },
    "i-4048d177": {
        "Name": "identity-prod-prod-bridge-gmail-0726",
        "private_ip_address": "10.148.35.17"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-4a48d17d": {
        "Name": "identity-prod-prod-bigtent-0726",
        "private_ip_address": "10.148.35.62"
    },
    "i-4c48d17b": {
        "Name": "identity-prod-prod-bridge-gmail-0726",
        "private_ip_address": "10.148.33.125"
    },
    "i-4e48d179": {
        "Name": "identity-prod-prod-bigtent-0726",
        "private_ip_address": "10.148.37.139"
    },
    "i-5448d163": {
        "Name": "identity-prod-prod-bridge-gmail-0726",
        "private_ip_address": "10.148.37.160"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-9248d1a5": {
        "Name": "identity-prod-prod-dbwrite-0726",
        "private_ip_address": "10.148.33.22"
    },
    "i-9648d1a1": {
        "Name": "identity-prod-prod-dbwrite-0726",
        "private_ip_address": "10.148.35.148"
    },
    "i-a648d191": {
        "Name": "identity-prod-prod-keysign-0726",
        "private_ip_address": "10.148.33.195"
    },
    "i-aa48d19d": {
        "Name": "identity-prod-prod-dbwrite-0726",
        "private_ip_address": "10.148.37.198"
    },
    "i-b048d187": {
        "Name": "identity-prod-prod-bigtent-0726",
        "private_ip_address": "10.148.33.239"
    },
    "i-be48d189": {
        "Name": "identity-prod-prod-keysign-0726",
        "private_ip_address": "10.148.37.7"
    },
    "i-ca951dfd": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.37.53"
    },
    "i-e21699d5": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.35.199"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
load balancers
{
    "browserid-org-0726": {
        "dns_name": "browserid-org-0726-819731582.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0e48d139",
                "private_ip_address": "10.148.33.73"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0048d137",
                "private_ip_address": "10.148.35.34"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0248d135",
                "private_ip_address": "10.148.35.35"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0448d133",
                "private_ip_address": "10.148.35.36"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0a48d13d",
                "private_ip_address": "10.148.33.70"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0c48d13b",
                "private_ip_address": "10.148.33.72"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1a48d12d",
                "private_ip_address": "10.148.37.12"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1c48d12b",
                "private_ip_address": "10.148.37.13"
            }
        ]
    },
    "bt-login-persona-org-0726": {
        "dns_name": "bt-login-persona-org-0726-608235816.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0726",
                "id": "i-4a48d17d",
                "private_ip_address": "10.148.35.62"
            },
            {
                "Name": "identity-prod-prod-bigtent-0726",
                "id": "i-4e48d179",
                "private_ip_address": "10.148.37.139"
            },
            {
                "Name": "identity-prod-prod-bigtent-0726",
                "id": "i-b048d187",
                "private_ip_address": "10.148.33.239"
            }
        ]
    },
    "dbwrite-0726": {
        "dns_name": "internal-dbwrite-0726-1175052439.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0726",
                "id": "i-9248d1a5",
                "private_ip_address": "10.148.33.22"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0726",
                "id": "i-9648d1a1",
                "private_ip_address": "10.148.35.148"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0726",
                "id": "i-aa48d19d",
                "private_ip_address": "10.148.37.198"
            }
        ]
    },
    "gmail-login-persona-org-0726": {
        "dns_name": "gmail-login-persona-org-0726-2096579818.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0726",
                "id": "i-4048d177",
                "private_ip_address": "10.148.35.17"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0726",
                "id": "i-4c48d17b",
                "private_ip_address": "10.148.33.125"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0726",
                "id": "i-5448d163",
                "private_ip_address": "10.148.37.160"
            }
        ]
    },
    "keysign-0726": {
        "dns_name": "internal-keysign-0726-1933642733.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0726",
                "id": "i-a648d191",
                "private_ip_address": "10.148.33.195"
            },
            {
                "Name": "identity-prod-prod-keysign-0726",
                "id": "i-be48d189",
                "private_ip_address": "10.148.37.7"
            }
        ]
    },
    "persona-org-0726": {
        "dns_name": "persona-org-0726-411511049.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0048d137",
                "private_ip_address": "10.148.35.34"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0c48d13b",
                "private_ip_address": "10.148.33.72"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0248d135",
                "private_ip_address": "10.148.35.35"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0448d133",
                "private_ip_address": "10.148.35.36"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0a48d13d",
                "private_ip_address": "10.148.33.70"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1a48d12d",
                "private_ip_address": "10.148.37.12"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1c48d12b",
                "private_ip_address": "10.148.37.13"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-0e48d139",
                "private_ip_address": "10.148.33.73"
            }
        ]
    }
}
instance_ip_list
"10.148.37.160 10.148.33.125 10.148.33.176 10.148.37.93 10.148.34.137 10.148.33.101 10.148.33.72 10.148.33.22 10.148.35.35 10.148.33.239 10.148.33.232 10.148.33.195 10.148.37.12 10.148.33.163 10.148.33.70 10.148.35.148 10.148.35.36 10.148.37.198 10.148.35.87 10.148.37.139 10.148.35.34 10.148.34.50 10.148.35.17 10.148.33.73 10.148.37.7 10.148.37.53 10.148.32.223 10.148.35.199 10.148.35.62 10.148.37.13"
```

# Stack 0726 : us-east-1 : prod
```
instances
{
    "i-007f896e": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.35.194"
    },
    "i-027f896c": {
        "Name": "identity-prod-prod-bigtent-0726",
        "private_ip_address": "10.146.35.65"
    },
    "i-0b36d56b": {
        "Name": "identity-prod-prod-dbwrite-0726",
        "private_ip_address": "10.146.35.17"
    },
    "i-1c7f8972": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.35.192"
    },
    "i-1e7f8970": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.35.193"
    },
    "i-20d5f54e": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.33.42"
    },
    "i-26d5f548": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.33.43"
    },
    "i-3262c953": {
        "Name": "identity-prod-prod-bridge-gmail-0726",
        "private_ip_address": "10.146.37.107"
    },
    "i-3c62c95d": {
        "Name": "identity-prod-prod-keysign-0726",
        "private_ip_address": "10.146.37.211"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-3ed5f550": {
        "Name": "identity-prod-prod-keysign-0726",
        "private_ip_address": "10.146.33.252"
    },
    "i-5cacaa30": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.37.191"
    },
    "i-71760e1e": {
        "Name": "identity-prod-prod-dbwrite-0726",
        "private_ip_address": "10.146.37.8"
    },
    "i-73760e1c": {
        "Name": "identity-prod-prod-bigtent-0726",
        "private_ip_address": "10.146.37.9"
    },
    "i-74926d1e": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.146.32.93"
    },
    "i-791ab519": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.37.32"
    },
    "i-7b1ab51b": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.37.33"
    },
    "i-7f1ab51f": {
        "Name": "identity-prod-prod-webhead-0726",
        "private_ip_address": "10.146.37.31"
    },
    "i-861abbe3": {
        "Name": "identity-prod-prod-bridge-gmail-0726",
        "private_ip_address": "10.146.35.129"
    },
    "i-8d426ee2": {
        "Name": "identity-prod-prod-bridge-gmail-0726",
        "private_ip_address": "10.146.33.186"
    },
    "i-9eceedf2": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.146.32.116"
    },
    "i-a0bdd2ce": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.35.90"
    },
    "i-bfa195d0": {
        "Name": "identity-prod-prod-bigtent-0726",
        "private_ip_address": "10.146.33.141"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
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
    "i-e4f3b78d": {
        "Name": "identity-prod-prod-dbwrite-0726",
        "private_ip_address": "10.146.33.183"
    },
    "i-e5769587": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.33.8"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    }
}
load balancers
{
    "browserid-org-0726": {
        "dns_name": "browserid-org-0726-1697848613.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-26d5f548",
                "private_ip_address": "10.146.33.43"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-791ab519",
                "private_ip_address": "10.146.37.32"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-007f896e",
                "private_ip_address": "10.146.35.194"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1c7f8972",
                "private_ip_address": "10.146.35.192"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1e7f8970",
                "private_ip_address": "10.146.35.193"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-20d5f54e",
                "private_ip_address": "10.146.33.42"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-7b1ab51b",
                "private_ip_address": "10.146.37.33"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-7f1ab51f",
                "private_ip_address": "10.146.37.31"
            }
        ]
    },
    "bt-login-persona-org-0726": {
        "dns_name": "bt-login-persona-org-0726-73215037.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0726",
                "id": "i-027f896c",
                "private_ip_address": "10.146.35.65"
            },
            {
                "Name": "identity-prod-prod-bigtent-0726",
                "id": "i-bfa195d0",
                "private_ip_address": "10.146.33.141"
            },
            {
                "Name": "identity-prod-prod-bigtent-0726",
                "id": "i-73760e1c",
                "private_ip_address": "10.146.37.9"
            }
        ]
    },
    "dbwrite-0726": {
        "dns_name": "internal-dbwrite-0726-1886939693.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0726",
                "id": "i-71760e1e",
                "private_ip_address": "10.146.37.8"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0726",
                "id": "i-0b36d56b",
                "private_ip_address": "10.146.35.17"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0726",
                "id": "i-e4f3b78d",
                "private_ip_address": "10.146.33.183"
            }
        ]
    },
    "gmail-login-persona-org-0726": {
        "dns_name": "gmail-login-persona-org-0726-678629899.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0726",
                "id": "i-861abbe3",
                "private_ip_address": "10.146.35.129"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0726",
                "id": "i-3262c953",
                "private_ip_address": "10.146.37.107"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0726",
                "id": "i-8d426ee2",
                "private_ip_address": "10.146.33.186"
            }
        ]
    },
    "keysign-0726": {
        "dns_name": "internal-keysign-0726-605334313.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0726",
                "id": "i-3c62c95d",
                "private_ip_address": "10.146.37.211"
            },
            {
                "Name": "identity-prod-prod-keysign-0726",
                "id": "i-3ed5f550",
                "private_ip_address": "10.146.33.252"
            }
        ]
    },
    "persona-org-0726": {
        "dns_name": "persona-org-0726-1899307670.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-007f896e",
                "private_ip_address": "10.146.35.194"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1c7f8972",
                "private_ip_address": "10.146.35.192"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-1e7f8970",
                "private_ip_address": "10.146.35.193"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-20d5f54e",
                "private_ip_address": "10.146.33.42"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-7b1ab51b",
                "private_ip_address": "10.146.37.33"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-7f1ab51f",
                "private_ip_address": "10.146.37.31"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-26d5f548",
                "private_ip_address": "10.146.33.43"
            },
            {
                "Name": "identity-prod-prod-webhead-0726",
                "id": "i-791ab519",
                "private_ip_address": "10.146.37.32"
            }
        ]
    }
}
instance_ip_list
"10.146.37.107 10.146.33.8 10.146.35.192 10.146.32.223 10.146.37.43 10.146.32.93 10.146.33.98 10.146.35.90 10.146.35.194 10.146.37.211 10.146.33.213 10.146.33.141 10.146.33.42 10.146.33.186 10.146.35.65 10.146.33.43 10.146.37.32 10.146.35.193 10.146.33.252 10.146.33.183 10.146.32.116 10.146.33.149 10.146.35.129 10.146.35.17 10.146.37.33 10.146.37.8 10.146.37.31 10.146.37.191 10.146.37.9 10.146.35.96"
```

# Stack 0803 : us-west-2 : stage
```
load balancers
{
    "dbwrite-0803": {
        "dns_name": "internal-dbwrite-0803-1636261009.us-west-2.elb.amazonaws.com"
    },
    "gmail-login-anosrep-org-0803": {
        "dns_name": "gmail-login-anosrep-org-0803-1068730438.us-west-2.elb.amazonaws.com"
    },
    "keysign-0803": {
        "dns_name": "internal-keysign-0803-2118094942.us-west-2.elb.amazonaws.com"
    },
    "w-anosrep-org-0803": {
        "dns_name": "w-anosrep-org-0803-670269804.us-west-2.elb.amazonaws.com"
    },
    "w-login-anosrep-org-0803": {
        "dns_name": "w-login-anosrep-org-0803-747491010.us-west-2.elb.amazonaws.com"
    },
    "yahoo-login-anosrep-org-0803": {
        "dns_name": "yahoo-login-anosrep-org-0803-577397474.us-west-2.elb.amazonaws.com"
    }
}
```

# Stack 0805 : us-west-2 : prod
```
load balancers
{
    "dbwrite-0805": {
        "dns_name": "internal-dbwrite-0805-1987453605.us-west-2.elb.amazonaws.com"
    },
    "gmail-login-persona-org-0805": {
        "dns_name": "gmail-login-persona-org-0805-265690513.us-west-2.elb.amazonaws.com"
    },
    "keysign-0805": {
        "dns_name": "internal-keysign-0805-1032060661.us-west-2.elb.amazonaws.com"
    },
    "persona-org-0805": {
        "dns_name": "persona-org-0805-914764092.us-west-2.elb.amazonaws.com"
    },
    "yahoo-login-persona-org-0805": {
        "dns_name": "yahoo-login-persona-org-0805-278508660.us-west-2.elb.amazonaws.com"
    }
}
```

# Stack 0805 : us-east-1 : prod
```
load balancers
{
    "dbwrite-0805": {
        "dns_name": "internal-dbwrite-0805-1778816711.us-east-1.elb.amazonaws.com"
    },
    "gmail-login-persona-org-0805": {
        "dns_name": "gmail-login-persona-org-0805-1303354555.us-east-1.elb.amazonaws.com"
    },
    "keysign-0805": {
        "dns_name": "internal-keysign-0805-1072367458.us-east-1.elb.amazonaws.com"
    },
    "persona-org-0805": {
        "dns_name": "persona-org-0805-693732933.us-east-1.elb.amazonaws.com"
    },
    "yahoo-login-persona-org-0805": {
        "dns_name": "yahoo-login-persona-org-0805-2119911120.us-east-1.elb.amazonaws.com"
    }
}
```