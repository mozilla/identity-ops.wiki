This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

All details about accessing hosts and about monitoring can be found in the [[Access Guide]]

# Stack 0625 : Production : us-west-2 : browserid train-2013.06.05-2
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
    "i-809da1b5": {
        "Name": "identity-prod-prod-keysign-0625",
        "private_ip_address": "10.148.35.7"
    },
    "i-829da1b7": {
        "Name": "identity-prod-prod-bigtent-0625",
        "private_ip_address": "10.148.37.235"
    },
    "i-869da1b3": {
        "Name": "identity-prod-prod-keysign-0625",
        "private_ip_address": "10.148.37.46"
    },
    "i-889da1bd": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.37.228"
    },
    "i-8a9da1bf": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.37.226"
    },
    "i-8c9da1b9": {
        "Name": "identity-prod-prod-bigtent-0625",
        "private_ip_address": "10.148.35.86"
    },
    "i-8e9da1bb": {
        "Name": "identity-prod-prod-bigtent-0625",
        "private_ip_address": "10.148.33.222"
    },
    "i-d69da1e3": {
        "Name": "identity-prod-prod-graphite-0625",
        "private_ip_address": "10.148.37.54"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    },
    "i-e49da1d1": {
        "Name": "identity-prod-prod-admin-0625",
        "private_ip_address": "10.148.36.36"
    },
    "i-e69da1d3": {
        "Name": "identity-prod-prod-dbwrite-0625",
        "private_ip_address": "10.148.33.6"
    },
    "i-ec9da1d9": {
        "Name": "identity-prod-prod-proxy-0625",
        "private_ip_address": "10.148.35.234"
    },
    "i-ee9da1db": {
        "Name": "identity-prod-prod-proxy-0625",
        "private_ip_address": "10.148.33.75"
    },
    "i-f09da1c5": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.35.40"
    },
    "i-f29da1c7": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.35.42"
    },
    "i-f49da1c1": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.37.227"
    },
    "i-f69da1c3": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.35.41"
    },
    "i-f83408cd": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.148.34.130"
    },
    "i-f89da1cd": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.33.32"
    },
    "i-fa9da1cf": {
        "Name": "identity-prod-prod-dbwrite-0625",
        "private_ip_address": "10.148.35.64"
    },
    "i-fc9da1c9": {
        "Name": "identity-prod-prod-dbwrite-0625",
        "private_ip_address": "10.148.37.89"
    },
    "i-fe9da1cb": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.148.33.31"
    }
}
bastion_ip
"54.218.63.249"
load balancers
{
    "browserid-org-0625": {
        "dns_name": "browserid-org-0625-738512496.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f49da1c1",
                "private_ip_address": "10.148.37.227"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-889da1bd",
                "private_ip_address": "10.148.37.228"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-8a9da1bf",
                "private_ip_address": "10.148.37.226"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f09da1c5",
                "private_ip_address": "10.148.35.40"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f29da1c7",
                "private_ip_address": "10.148.35.42"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f69da1c3",
                "private_ip_address": "10.148.35.41"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f89da1cd",
                "private_ip_address": "10.148.33.32"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-fe9da1cb",
                "private_ip_address": "10.148.33.31"
            }
        ]
    },
    "bt-login-persona-org-0625": {
        "dns_name": "bt-login-persona-org-0625-310144234.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0625",
                "id": "i-829da1b7",
                "private_ip_address": "10.148.37.235"
            },
            {
                "Name": "identity-prod-prod-bigtent-0625",
                "id": "i-8e9da1bb",
                "private_ip_address": "10.148.33.222"
            },
            {
                "Name": "identity-prod-prod-bigtent-0625",
                "id": "i-8c9da1b9",
                "private_ip_address": "10.148.35.86"
            }
        ]
    },
    "dbwrite-0625": {
        "dns_name": "internal-dbwrite-0625-969830904.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0625",
                "id": "i-e69da1d3",
                "private_ip_address": "10.148.33.6"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0625",
                "id": "i-fc9da1c9",
                "private_ip_address": "10.148.37.89"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0625",
                "id": "i-fa9da1cf",
                "private_ip_address": "10.148.35.64"
            }
        ]
    },
    "keysign-0625": {
        "dns_name": "internal-keysign-0625-1324270753.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0625",
                "id": "i-809da1b5",
                "private_ip_address": "10.148.35.7"
            },
            {
                "Name": "identity-prod-prod-keysign-0625",
                "id": "i-869da1b3",
                "private_ip_address": "10.148.37.46"
            }
        ]
    },
    "persona-org-0625": {
        "dns_name": "persona-org-0625-599714699.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-889da1bd",
                "private_ip_address": "10.148.37.228"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-8a9da1bf",
                "private_ip_address": "10.148.37.226"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f09da1c5",
                "private_ip_address": "10.148.35.40"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f29da1c7",
                "private_ip_address": "10.148.35.42"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f69da1c3",
                "private_ip_address": "10.148.35.41"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f89da1cd",
                "private_ip_address": "10.148.33.32"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-fe9da1cb",
                "private_ip_address": "10.148.33.31"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-f49da1c1",
                "private_ip_address": "10.148.37.227"
            }
        ]
    },
    "proxy-0625": {
        "dns_name": "internal-proxy-0625-1470697316.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0625",
                "id": "i-ec9da1d9",
                "private_ip_address": "10.148.35.234"
            },
            {
                "Name": "identity-prod-prod-proxy-0625",
                "id": "i-ee9da1db",
                "private_ip_address": "10.148.33.75"
            }
        ]
    }
}
instance_ip_list
"10.148.33.222 10.148.37.46 10.148.33.75 10.148.35.41 10.148.37.93 10.148.33.101 10.148.33.6 10.148.35.234 10.148.33.32 10.148.33.31 10.148.37.227 10.148.33.163 10.148.35.7 10.148.35.40 10.148.36.36 10.148.35.87 10.148.37.89 10.148.33.176 10.148.37.228 10.148.37.54 10.148.37.226 10.148.35.42 10.148.35.64 10.148.32.223 10.148.34.130 10.148.35.86 10.148.37.235"
```

# Stack 0625 : Production : us-east-1 : browserid train-2013.06.05-2
```
instances
{
    "i-021df268": {
        "Name": "identity-prod-prod-proxy-0625",
        "private_ip_address": "10.146.35.95"
    },
    "i-1d9aae72": {
        "Name": "identity-prod-prod-graphite-0625",
        "private_ip_address": "10.146.33.238"
    },
    "i-37dedc5f": {
        "Name": "identity-prod-prod-bigtent-0625",
        "private_ip_address": "10.146.33.104"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-520c5d39": {
        "Name": "identity-prod-prod-admin-0625",
        "private_ip_address": "10.146.32.46"
    },
    "i-975889f5": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.37.238"
    },
    "i-a1861ec3": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.35.86"
    },
    "i-a5627fc8": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.33.137"
    },
    "i-a95889cb": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.37.237"
    },
    "i-ab5889c9": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.37.239"
    },
    "i-ad1d00c0": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.33.138"
    },
    "i-ad861ecf": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.35.84"
    },
    "i-af861ecd": {
        "Name": "identity-prod-prod-webhead-0625",
        "private_ip_address": "10.146.35.85"
    },
    "i-c55889a7": {
        "Name": "identity-prod-prod-bigtent-0625",
        "private_ip_address": "10.146.37.154"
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
    "i-d95889bb": {
        "Name": "identity-prod-prod-proxy-0625",
        "private_ip_address": "10.146.37.98"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-e2c96f8a": {
        "Name": "identity-prod-prod-bigtent-0625",
        "private_ip_address": "10.146.35.159"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    }
}
bastion_ip
"54.208.38.36"
load balancers
{
    "browserid-org-0625": {
        "dns_name": "browserid-org-0625-1082586196.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-a95889cb",
                "private_ip_address": "10.146.37.237"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-ab5889c9",
                "private_ip_address": "10.146.37.239"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-af861ecd",
                "private_ip_address": "10.146.35.85"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-a1861ec3",
                "private_ip_address": "10.146.35.86"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-975889f5",
                "private_ip_address": "10.146.37.238"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-a5627fc8",
                "private_ip_address": "10.146.33.137"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-ad1d00c0",
                "private_ip_address": "10.146.33.138"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-ad861ecf",
                "private_ip_address": "10.146.35.84"
            }
        ]
    },
    "bt-login-persona-org-0625": {
        "dns_name": "bt-login-persona-org-0625-756332548.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0625",
                "id": "i-c55889a7",
                "private_ip_address": "10.146.37.154"
            },
            {
                "Name": "identity-prod-prod-bigtent-0625",
                "id": "i-e2c96f8a",
                "private_ip_address": "10.146.35.159"
            },
            {
                "Name": "identity-prod-prod-bigtent-0625",
                "id": "i-37dedc5f",
                "private_ip_address": "10.146.33.104"
            }
        ]
    },
    "dbwrite-0625": {
        "dns_name": "internal-dbwrite-0625-1526037097.us-east-1.elb.amazonaws.com",
        "instances": []
    },
    "keysign-0625": {
        "dns_name": "internal-keysign-0625-1051289088.us-east-1.elb.amazonaws.com",
        "instances": []
    },
    "persona-org-0625": {
        "dns_name": "persona-org-0625-882482768.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-ab5889c9",
                "private_ip_address": "10.146.37.239"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-a95889cb",
                "private_ip_address": "10.146.37.237"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-af861ecd",
                "private_ip_address": "10.146.35.85"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-975889f5",
                "private_ip_address": "10.146.37.238"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-a1861ec3",
                "private_ip_address": "10.146.35.86"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-a5627fc8",
                "private_ip_address": "10.146.33.137"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-ad1d00c0",
                "private_ip_address": "10.146.33.138"
            },
            {
                "Name": "identity-prod-prod-webhead-0625",
                "id": "i-ad861ecf",
                "private_ip_address": "10.146.35.84"
            }
        ]
    },
    "proxy-0625": {
        "dns_name": "internal-proxy-0625-1849190929.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0625",
                "id": "i-021df268",
                "private_ip_address": "10.146.35.95"
            },
            {
                "Name": "identity-prod-prod-proxy-0625",
                "id": "i-d95889bb",
                "private_ip_address": "10.146.37.98"
            }
        ]
    }
}
instance_ip_list
"10.146.32.46 10.146.35.95 10.146.33.149 10.146.33.213 10.146.37.238 10.146.35.159 10.146.37.154 10.146.35.86 10.146.32.223 10.146.33.238 10.146.33.137 10.146.35.84 10.146.37.237 10.146.33.98 10.146.35.96 10.146.37.239 10.146.35.85 10.146.33.138 10.146.37.98 10.146.37.43 10.146.33.104"
```

# Stack 0730 : Staging
https://bugzilla.mozilla.org/show_bug.cgi?id=889862
https://bugzilla.mozilla.org/show_bug.cgi?id=885160#c7

```
instances
{
    "i-18eee22d": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.178"
    },
    "i-2e323e1b": {
        "Name": "identity-dev-stage-graphite-univ",
        "private_ip_address": "10.148.26.71"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-824f5ab7": {
        "Name": "identity-dev-stage-bigtent-0703",
        "private_ip_address": "10.148.25.194"
    },
    "i-844f5ab1": {
        "Name": "identity-dev-stage-bigtent-0703",
        "private_ip_address": "10.148.29.191"
    },
    "i-864f5ab3": {
        "Name": "identity-dev-stage-bigtent-0703",
        "private_ip_address": "10.148.27.171"
    },
    "i-904f5aa5": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.25.237"
    },
    "i-944f5aa1": {
        "Name": "identity-dev-stage-dbwrite-0703",
        "private_ip_address": "10.148.27.20"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-964f5aa3": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.25.238"
    },
    "i-984f5aad": {
        "Name": "identity-dev-stage-bridge-gmail-0703",
        "private_ip_address": "10.148.25.223"
    },
    "i-9a4f5aaf": {
        "Name": "identity-dev-stage-keysign-0703",
        "private_ip_address": "10.148.25.6"
    },
    "i-9c4f5aa9": {
        "Name": "identity-dev-stage-dbwrite-0703",
        "private_ip_address": "10.148.25.178"
    },
    "i-9e4f5aab": {
        "Name": "identity-dev-stage-keysign-0703",
        "private_ip_address": "10.148.29.6"
    },
    "i-a04f5a95": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.27.245"
    },
    "i-a44f5a91": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.27.246"
    },
    "i-a64f5a93": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.27.247"
    },
    "i-a84f5a9d": {
        "Name": "identity-dev-stage-proxy-0703",
        "private_ip_address": "10.148.29.243"
    },
    "i-aa4f5a9f": {
        "Name": "identity-dev-stage-proxy-0703",
        "private_ip_address": "10.148.27.84"
    },
    "i-ae4f5a9b": {
        "Name": "identity-dev-stage-dbwrite-0703",
        "private_ip_address": "10.148.29.112"
    },
    "i-b84f5a8d": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.29.228"
    },
    "i-ba4f5a8f": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.29.227"
    },
    "i-be4f5a8b": {
        "Name": "identity-dev-stage-webhead-0703",
        "private_ip_address": "10.148.29.229"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e47a7dd1": {
        "Name": "identity-dev-stage-admin-univ",
        "private_ip_address": "10.148.26.242"
    }
}
load balancers
{
    "bt-login-anosrep-org-0703": {
        "dns_name": "bt-login-anosrep-org-0703-2043698056.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0703",
                "id": "i-824f5ab7",
                "private_ip_address": "10.148.25.194"
            },
            {
                "Name": "identity-dev-stage-bigtent-0703",
                "id": "i-844f5ab1",
                "private_ip_address": "10.148.29.191"
            },
            {
                "Name": "identity-dev-stage-bigtent-0703",
                "id": "i-864f5ab3",
                "private_ip_address": "10.148.27.171"
            }
        ]
    },
    "dbwrite-0703": {
        "dns_name": "internal-dbwrite-0703-307892541.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0703",
                "id": "i-ae4f5a9b",
                "private_ip_address": "10.148.29.112"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0703",
                "id": "i-9c4f5aa9",
                "private_ip_address": "10.148.25.178"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0703",
                "id": "i-944f5aa1",
                "private_ip_address": "10.148.27.20"
            }
        ]
    },
    "diresworb-org-0703": {
        "dns_name": "diresworb-org-0703-1382398040.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-904f5aa5",
                "private_ip_address": "10.148.25.237"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-964f5aa3",
                "private_ip_address": "10.148.25.238"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a04f5a95",
                "private_ip_address": "10.148.27.245"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a44f5a91",
                "private_ip_address": "10.148.27.246"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a64f5a93",
                "private_ip_address": "10.148.27.247"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-b84f5a8d",
                "private_ip_address": "10.148.29.228"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-ba4f5a8f",
                "private_ip_address": "10.148.29.227"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-be4f5a8b",
                "private_ip_address": "10.148.29.229"
            }
        ]
    },
    "google-login-anosrep-org-0703": {
        "dns_name": "google-login-anosrep-org-0703-921254165.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0703",
                "id": "i-984f5aad",
                "private_ip_address": "10.148.25.223"
            }
        ]
    },
    "keysign-0703": {
        "dns_name": "internal-keysign-0703-175828893.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0703",
                "id": "i-9a4f5aaf",
                "private_ip_address": "10.148.25.6"
            },
            {
                "Name": "identity-dev-stage-keysign-0703",
                "id": "i-9e4f5aab",
                "private_ip_address": "10.148.29.6"
            }
        ]
    },
    "proxy-0703": {
        "dns_name": "internal-proxy-0703-1979149242.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0703",
                "id": "i-a84f5a9d",
                "private_ip_address": "10.148.29.243"
            },
            {
                "Name": "identity-dev-stage-proxy-0703",
                "id": "i-aa4f5a9f",
                "private_ip_address": "10.148.27.84"
            }
        ]
    },
    "w-anosrep-org-0703": {
        "dns_name": "w-anosrep-org-0703-1443410909.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-b84f5a8d",
                "private_ip_address": "10.148.29.228"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-ba4f5a8f",
                "private_ip_address": "10.148.29.227"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-be4f5a8b",
                "private_ip_address": "10.148.29.229"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-904f5aa5",
                "private_ip_address": "10.148.25.237"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-964f5aa3",
                "private_ip_address": "10.148.25.238"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a04f5a95",
                "private_ip_address": "10.148.27.245"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a44f5a91",
                "private_ip_address": "10.148.27.246"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a64f5a93",
                "private_ip_address": "10.148.27.247"
            }
        ]
    },
    "w-login-anosrep-org-0703": {
        "dns_name": "w-login-anosrep-org-0703-481860917.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-ba4f5a8f",
                "private_ip_address": "10.148.29.227"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-b84f5a8d",
                "private_ip_address": "10.148.29.228"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-be4f5a8b",
                "private_ip_address": "10.148.29.229"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-904f5aa5",
                "private_ip_address": "10.148.25.237"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-964f5aa3",
                "private_ip_address": "10.148.25.238"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a04f5a95",
                "private_ip_address": "10.148.27.245"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a44f5a91",
                "private_ip_address": "10.148.27.246"
            },
            {
                "Name": "identity-dev-stage-webhead-0703",
                "id": "i-a64f5a93",
                "private_ip_address": "10.148.27.247"
            }
        ]
    }
}
instance_ip_list
"10.148.29.40 10.148.29.243 10.148.29.191 10.148.27.178 10.148.25.6 10.148.25.194 10.148.29.229 10.148.25.223 10.148.29.228 10.148.25.68 10.148.29.112 10.148.25.178 10.148.25.238 10.148.25.237 10.148.26.242 10.148.25.150 10.148.27.245 10.148.29.6 10.148.27.20 10.148.27.247 10.148.26.71 10.148.27.171 10.148.29.227 10.148.27.246 10.148.27.84"
```

# Stack 0710 : Production : us-west-2
```
{
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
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
    "i-41cb2b75": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.37.173"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-43cb2b77": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.37.174"
    },
    "i-47cb2b73": {
        "Name": "identity-prod-prod-dbwrite-0710",
        "private_ip_address": "10.148.33.175"
    },
    "i-49cb2b7d": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.35.143"
    },
    "i-4bcb2b7f": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.35.141"
    },
    "i-4fcb2b7b": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.35.142"
    },
    "i-59cb2b6d": {
        "Name": "identity-prod-prod-dbwrite-0710",
        "private_ip_address": "10.148.35.63"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-5fcb2b6b": {
        "Name": "identity-prod-prod-dbwrite-0710",
        "private_ip_address": "10.148.37.237"
    },
    "i-a1cb2b95": {
        "Name": "identity-prod-prod-bigtent-0710",
        "private_ip_address": "10.148.33.51"
    },
    "i-a5cb2b91": {
        "Name": "identity-prod-prod-keysign-0710",
        "private_ip_address": "10.148.33.10"
    },
    "i-a7cb2b93": {
        "Name": "identity-prod-prod-bigtent-0710",
        "private_ip_address": "10.148.35.103"
    },
    "i-b1cb2b85": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.33.221"
    },
    "i-b3cb2b87": {
        "Name": "identity-prod-prod-bridge-gmail-0710",
        "private_ip_address": "10.148.33.71"
    },
    "i-b5cb2b81": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.33.224"
    },
    "i-b7cb2b83": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.148.33.223"
    },
    "i-b9cb2b8d": {
        "Name": "identity-prod-prod-bigtent-0710",
        "private_ip_address": "10.148.37.38"
    },
    "i-bbcb2b8f": {
        "Name": "identity-prod-prod-keysign-0710",
        "private_ip_address": "10.148.35.120"
    },
    "i-bdcb2b89": {
        "Name": "identity-prod-prod-proxy-0710",
        "private_ip_address": "10.148.37.214"
    },
    "i-bfcb2b8b": {
        "Name": "identity-prod-prod-proxy-0710",
        "private_ip_address": "10.148.33.227"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
load balancers
{
    "browserid-org-0710": {
        "dns_name": "browserid-org-0710-1668883658.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-41cb2b75",
                "private_ip_address": "10.148.37.173"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-43cb2b77",
                "private_ip_address": "10.148.37.174"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-49cb2b7d",
                "private_ip_address": "10.148.35.143"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-4bcb2b7f",
                "private_ip_address": "10.148.35.141"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-4fcb2b7b",
                "private_ip_address": "10.148.35.142"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-b1cb2b85",
                "private_ip_address": "10.148.33.221"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-b5cb2b81",
                "private_ip_address": "10.148.33.224"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-b7cb2b83",
                "private_ip_address": "10.148.33.223"
            }
        ]
    },
    "bt-login-persona-org-0710": {
        "dns_name": "bt-login-persona-org-0710-566583627.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0710",
                "id": "i-a1cb2b95",
                "private_ip_address": "10.148.33.51"
            },
            {
                "Name": "identity-prod-prod-bigtent-0710",
                "id": "i-a7cb2b93",
                "private_ip_address": "10.148.35.103"
            },
            {
                "Name": "identity-prod-prod-bigtent-0710",
                "id": "i-b9cb2b8d",
                "private_ip_address": "10.148.37.38"
            }
        ]
    },
    "dbwrite-0710": {
        "dns_name": "internal-dbwrite-0710-196512980.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0710",
                "id": "i-47cb2b73",
                "private_ip_address": "10.148.33.175"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0710",
                "id": "i-59cb2b6d",
                "private_ip_address": "10.148.35.63"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0710",
                "id": "i-5fcb2b6b",
                "private_ip_address": "10.148.37.237"
            }
        ]
    },
    "gmail-login-persona-org-0710": {
        "dns_name": "gmail-login-persona-org-0710-2122338505.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0710",
                "id": "i-b3cb2b87",
                "private_ip_address": "10.148.33.71"
            }
        ]
    },
    "keysign-0710": {
        "dns_name": "internal-keysign-0710-827439123.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0710",
                "id": "i-bbcb2b8f",
                "private_ip_address": "10.148.35.120"
            },
            {
                "Name": "identity-prod-prod-keysign-0710",
                "id": "i-a5cb2b91",
                "private_ip_address": "10.148.33.10"
            }
        ]
    },
    "persona-org-0710": {
        "dns_name": "persona-org-0710-2018241942.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-4bcb2b7f",
                "private_ip_address": "10.148.35.141"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-4fcb2b7b",
                "private_ip_address": "10.148.35.142"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-b1cb2b85",
                "private_ip_address": "10.148.33.221"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-b5cb2b81",
                "private_ip_address": "10.148.33.224"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-b7cb2b83",
                "private_ip_address": "10.148.33.223"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-41cb2b75",
                "private_ip_address": "10.148.37.173"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-43cb2b77",
                "private_ip_address": "10.148.37.174"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-49cb2b7d",
                "private_ip_address": "10.148.35.143"
            }
        ]
    },
    "proxy-0710": {
        "dns_name": "internal-proxy-0710-1241799821.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0710",
                "id": "i-bfcb2b8b",
                "private_ip_address": "10.148.33.227"
            },
            {
                "Name": "identity-prod-prod-proxy-0710",
                "id": "i-bdcb2b89",
                "private_ip_address": "10.148.37.214"
            }
        ]
    }
}
instance_ip_list
"10.148.35.143 10.148.33.176 10.148.37.93 10.148.34.137 10.148.37.173 10.148.35.141 10.148.33.51 10.148.35.120 10.148.33.221 10.148.34.50 10.148.33.163 10.148.37.237 10.148.37.38 10.148.35.87 10.148.33.101 10.148.33.223 10.148.37.174 10.148.33.10 10.148.33.224 10.148.33.71 10.148.35.142 10.148.33.227 10.148.37.214 10.148.33.175 10.148.32.223 10.148.35.103 10.148.35.63"
```

# Stack 0710 : Production : us-east-1
```
instances
{
    "i-007a4b6c": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.37.145"
    },
    "i-02006867": {
        "Name": "identity-prod-prod-keysign-0710",
        "private_ip_address": "10.146.37.58"
    },
    "i-047a4b68": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.37.146"
    },
    "i-067a4b6a": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.37.147"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-5208a239": {
        "Name": "identity-prod-prod-bridge-gmail-0710",
        "private_ip_address": "10.146.37.46"
    },
    "i-74926d1e": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.146.32.93"
    },
    "i-861624ed": {
        "Name": "identity-prod-prod-proxy-0710",
        "private_ip_address": "10.146.37.118"
    },
    "i-8e1624e5": {
        "Name": "identity-prod-prod-bigtent-0710",
        "private_ip_address": "10.146.37.226"
    },
    "i-9046e3fb": {
        "Name": "identity-prod-prod-dbwrite-0710",
        "private_ip_address": "10.146.33.122"
    },
    "i-9eceedf2": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.146.32.116"
    },
    "i-a13796c1": {
        "Name": "identity-prod-prod-dbwrite-0710",
        "private_ip_address": "10.146.35.185"
    },
    "i-a33495c3": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.35.231"
    },
    "i-ad3495cd": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.35.230"
    },
    "i-af3495cf": {
        "Name": "identity-prod-prod-bigtent-0710",
        "private_ip_address": "10.146.35.246"
    },
    "i-b2f35fd1": {
        "Name": "identity-prod-prod-keysign-0710",
        "private_ip_address": "10.146.35.238"
    },
    "i-b33495d3": {
        "Name": "identity-prod-prod-proxy-0710",
        "private_ip_address": "10.146.35.186"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
    },
    "i-d041e4bb": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.33.235"
    },
    "i-d1baa3b9": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.33.213"
    },
    "i-d241e4b9": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.33.233"
    },
    "i-d30fe2bc": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.146.32.223"
    },
    "i-d641e4bd": {
        "Name": "identity-prod-prod-webhead-0710",
        "private_ip_address": "10.146.33.234"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-ee41e485": {
        "Name": "identity-prod-prod-bigtent-0710",
        "private_ip_address": "10.146.33.139"
    },
    "i-f20ba199": {
        "Name": "identity-prod-prod-dbwrite-0710",
        "private_ip_address": "10.146.37.125"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    }
}
load balancers
{
    "browserid-org-0710": {
        "dns_name": "browserid-org-0710-2123022834.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-047a4b68",
                "private_ip_address": "10.146.37.146"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-ad3495cd",
                "private_ip_address": "10.146.35.230"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-d041e4bb",
                "private_ip_address": "10.146.33.235"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-a33495c3",
                "private_ip_address": "10.146.35.231"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-007a4b6c",
                "private_ip_address": "10.146.37.145"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-067a4b6a",
                "private_ip_address": "10.146.37.147"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-d241e4b9",
                "private_ip_address": "10.146.33.233"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-d641e4bd",
                "private_ip_address": "10.146.33.234"
            }
        ]
    },
    "bt-login-persona-org-0710": {
        "dns_name": "bt-login-persona-org-0710-955221023.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0710",
                "id": "i-8e1624e5",
                "private_ip_address": "10.146.37.226"
            },
            {
                "Name": "identity-prod-prod-bigtent-0710",
                "id": "i-af3495cf",
                "private_ip_address": "10.146.35.246"
            },
            {
                "Name": "identity-prod-prod-bigtent-0710",
                "id": "i-ee41e485",
                "private_ip_address": "10.146.33.139"
            }
        ]
    },
    "dbwrite-0710": {
        "dns_name": "internal-dbwrite-0710-617101507.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0710",
                "id": "i-9046e3fb",
                "private_ip_address": "10.146.33.122"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0710",
                "id": "i-a13796c1",
                "private_ip_address": "10.146.35.185"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0710",
                "id": "i-f20ba199",
                "private_ip_address": "10.146.37.125"
            }
        ]
    },
    "gmail-login-persona-org-0710": {
        "dns_name": "gmail-login-persona-org-0710-2040177194.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0710",
                "id": "i-5208a239",
                "private_ip_address": "10.146.37.46"
            }
        ]
    },
    "keysign-0710": {
        "dns_name": "internal-keysign-0710-351622767.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0710",
                "id": "i-02006867",
                "private_ip_address": "10.146.37.58"
            },
            {
                "Name": "identity-prod-prod-keysign-0710",
                "id": "i-b2f35fd1",
                "private_ip_address": "10.146.35.238"
            }
        ]
    },
    "persona-org-0710": {
        "dns_name": "persona-org-0710-2142323138.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-a33495c3",
                "private_ip_address": "10.146.35.231"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-047a4b68",
                "private_ip_address": "10.146.37.146"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-ad3495cd",
                "private_ip_address": "10.146.35.230"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-d041e4bb",
                "private_ip_address": "10.146.33.235"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-067a4b6a",
                "private_ip_address": "10.146.37.147"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-007a4b6c",
                "private_ip_address": "10.146.37.145"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-d241e4b9",
                "private_ip_address": "10.146.33.233"
            },
            {
                "Name": "identity-prod-prod-webhead-0710",
                "id": "i-d641e4bd",
                "private_ip_address": "10.146.33.234"
            }
        ]
    },
    "proxy-0710": {
        "dns_name": "internal-proxy-0710-1538277323.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0710",
                "id": "i-861624ed",
                "private_ip_address": "10.146.37.118"
            },
            {
                "Name": "identity-prod-prod-proxy-0710",
                "id": "i-b33495d3",
                "private_ip_address": "10.146.35.186"
            }
        ]
    }
}
instance_ip_list
"10.146.37.58 10.146.33.139 10.146.35.230 10.146.33.233 10.146.32.93 10.146.37.145 10.146.33.98 10.146.33.213 10.146.33.234 10.146.35.185 10.146.37.118 10.146.37.226 10.146.32.116 10.146.37.146 10.146.33.149 10.146.35.238 10.146.33.122 10.146.35.246 10.146.37.43 10.146.35.231 10.146.33.235 10.146.37.125 10.146.37.147 10.146.35.186 10.146.37.46 10.146.32.223 10.146.35.96"
```

# Stack 0712 : Staging
train-2013.07.03
```
instances
{
    "i-016e8535": {
        "Name": "identity-dev-stage-dbwrite-0712",
        "private_ip_address": "10.148.29.71"
    },
    "i-036e8537": {
        "Name": "identity-dev-stage-proxy-0712",
        "private_ip_address": "10.148.27.52"
    },
    "i-056e8531": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.27.61"
    },
    "i-076e8533": {
        "Name": "identity-dev-stage-keysign-0712",
        "private_ip_address": "10.148.29.223"
    },
    "i-096e853d": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.25.148"
    },
    "i-0b6e853f": {
        "Name": "identity-dev-stage-keysign-0712",
        "private_ip_address": "10.148.27.204"
    },
    "i-0d6e8539": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.25.145"
    },
    "i-0f6e853b": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.25.146"
    },
    "i-116e8525": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.29.91"
    },
    "i-156e8521": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.29.93"
    },
    "i-176e8523": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.29.92"
    },
    "i-18eee22d": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.178"
    },
    "i-1b6e852f": {
        "Name": "identity-dev-stage-webhead-0712",
        "private_ip_address": "10.148.27.62"
    },
    "i-1d6e8529": {
        "Name": "identity-dev-stage-bigtent-0712",
        "private_ip_address": "10.148.25.147"
    },
    "i-296e851d": {
        "Name": "identity-dev-stage-bigtent-0712",
        "private_ip_address": "10.148.29.85"
    },
    "i-2b6e851f": {
        "Name": "identity-dev-stage-bigtent-0712",
        "private_ip_address": "10.148.27.79"
    },
    "i-2e323e1b": {
        "Name": "identity-dev-stage-graphite-univ",
        "private_ip_address": "10.148.26.71"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-716e8545": {
        "Name": "identity-dev-stage-dbwrite-0712",
        "private_ip_address": "10.148.25.192"
    },
    "i-756e8541": {
        "Name": "identity-dev-stage-proxy-0712",
        "private_ip_address": "10.148.25.164"
    },
    "i-776e8543": {
        "Name": "identity-dev-stage-dbwrite-0712",
        "private_ip_address": "10.148.27.143"
    },
    "i-7d6e8549": {
        "Name": "identity-dev-stage-bridge-gmail-0712",
        "private_ip_address": "10.148.29.127"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-ac0a1a99": {
        "Name": "identity-dev-stage-admin-univ",
        "private_ip_address": "10.148.26.59"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
load balancers
{
    "bt-login-anosrep-org-0712": {
        "dns_name": "bt-login-anosrep-org-0712-1120923889.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0712",
                "id": "i-1d6e8529",
                "private_ip_address": "10.148.25.147"
            },
            {
                "Name": "identity-dev-stage-bigtent-0712",
                "id": "i-296e851d",
                "private_ip_address": "10.148.29.85"
            },
            {
                "Name": "identity-dev-stage-bigtent-0712",
                "id": "i-2b6e851f",
                "private_ip_address": "10.148.27.79"
            }
        ]
    },
    "dbwrite-0712": {
        "dns_name": "internal-dbwrite-0712-417919374.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0712",
                "id": "i-016e8535",
                "private_ip_address": "10.148.29.71"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0712",
                "id": "i-716e8545",
                "private_ip_address": "10.148.25.192"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0712",
                "id": "i-776e8543",
                "private_ip_address": "10.148.27.143"
            }
        ]
    },
    "diresworb-org-0712": {
        "dns_name": "diresworb-org-0712-1444119919.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-116e8525",
                "private_ip_address": "10.148.29.91"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-156e8521",
                "private_ip_address": "10.148.29.93"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-176e8523",
                "private_ip_address": "10.148.29.92"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-096e853d",
                "private_ip_address": "10.148.25.148"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-056e8531",
                "private_ip_address": "10.148.27.61"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-0d6e8539",
                "private_ip_address": "10.148.25.145"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-0f6e853b",
                "private_ip_address": "10.148.25.146"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-1b6e852f",
                "private_ip_address": "10.148.27.62"
            }
        ]
    },
    "google-login-anosrep-org-0712": {
        "dns_name": "google-login-anosrep-org-0712-499872348.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0712",
                "id": "i-7d6e8549",
                "private_ip_address": "10.148.29.127"
            }
        ]
    },
    "keysign-0712": {
        "dns_name": "internal-keysign-0712-1855368788.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0712",
                "id": "i-076e8533",
                "private_ip_address": "10.148.29.223"
            },
            {
                "Name": "identity-dev-stage-keysign-0712",
                "id": "i-0b6e853f",
                "private_ip_address": "10.148.27.204"
            }
        ]
    },
    "proxy-0712": {
        "dns_name": "internal-proxy-0712-1993940779.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0712",
                "id": "i-756e8541",
                "private_ip_address": "10.148.25.164"
            },
            {
                "Name": "identity-dev-stage-proxy-0712",
                "id": "i-036e8537",
                "private_ip_address": "10.148.27.52"
            }
        ]
    },
    "w-anosrep-org-0712": {
        "dns_name": "w-anosrep-org-0712-294947220.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-056e8531",
                "private_ip_address": "10.148.27.61"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-096e853d",
                "private_ip_address": "10.148.25.148"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-0d6e8539",
                "private_ip_address": "10.148.25.145"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-0f6e853b",
                "private_ip_address": "10.148.25.146"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-1b6e852f",
                "private_ip_address": "10.148.27.62"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-116e8525",
                "private_ip_address": "10.148.29.91"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-156e8521",
                "private_ip_address": "10.148.29.93"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-176e8523",
                "private_ip_address": "10.148.29.92"
            }
        ]
    },
    "w-login-anosrep-org-0712": {
        "dns_name": "w-login-anosrep-org-0712-1381615687.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-156e8521",
                "private_ip_address": "10.148.29.93"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-116e8525",
                "private_ip_address": "10.148.29.91"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-176e8523",
                "private_ip_address": "10.148.29.92"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-096e853d",
                "private_ip_address": "10.148.25.148"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-056e8531",
                "private_ip_address": "10.148.27.61"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-0d6e8539",
                "private_ip_address": "10.148.25.145"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-0f6e853b",
                "private_ip_address": "10.148.25.146"
            },
            {
                "Name": "identity-dev-stage-webhead-0712",
                "id": "i-1b6e852f",
                "private_ip_address": "10.148.27.62"
            }
        ]
    }
}
instance_ip_list
"10.148.27.143 10.148.29.40 10.148.29.127 10.148.27.61 10.148.29.92 10.148.29.71 10.148.25.164 10.148.25.148 10.148.27.204 10.148.25.147 10.148.29.93 10.148.27.52 10.148.25.146 10.148.25.145 10.148.27.178 10.148.26.59 10.148.27.62 10.148.29.223 10.148.25.68 10.148.25.150 10.148.25.192 10.148.27.79 10.148.26.71 10.148.29.85 10.148.29.91"
```

# Stack 0715 : Staging bridge-gmail
```
instances
{
    "i-18eee22d": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.178"
    },
    "i-2e323e1b": {
        "Name": "identity-dev-stage-graphite-univ",
        "private_ip_address": "10.148.26.71"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-897785bd": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.29.68"
    },
    "i-8b7785bf": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.29.69"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-ac0a1a99": {
        "Name": "identity-dev-stage-admin-univ",
        "private_ip_address": "10.148.26.59"
    },
    "i-d37785e7": {
        "Name": "identity-dev-stage-keysign-0715",
        "private_ip_address": "10.148.27.25"
    },
    "i-d57785e1": {
        "Name": "identity-dev-stage-dbwrite-0715",
        "private_ip_address": "10.148.25.8"
    },
    "i-d77785e3": {
        "Name": "identity-dev-stage-bridge-gmail-0715",
        "private_ip_address": "10.148.29.183"
    },
    "i-dd7785e9": {
        "Name": "identity-dev-stage-keysign-0715",
        "private_ip_address": "10.148.25.246"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e17785d5": {
        "Name": "identity-dev-stage-bigtent-0715",
        "private_ip_address": "10.148.27.11"
    },
    "i-e37785d7": {
        "Name": "identity-dev-stage-bigtent-0715",
        "private_ip_address": "10.148.25.161"
    },
    "i-e77785d3": {
        "Name": "identity-dev-stage-bigtent-0715",
        "private_ip_address": "10.148.29.220"
    },
    "i-e97785dd": {
        "Name": "identity-dev-stage-dbwrite-0715",
        "private_ip_address": "10.148.27.233"
    },
    "i-eb7785df": {
        "Name": "identity-dev-stage-proxy-0715",
        "private_ip_address": "10.148.27.87"
    },
    "i-ed7785d9": {
        "Name": "identity-dev-stage-dbwrite-0715",
        "private_ip_address": "10.148.29.146"
    },
    "i-ef7785db": {
        "Name": "identity-dev-stage-proxy-0715",
        "private_ip_address": "10.148.29.205"
    },
    "i-f17785c5": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.27.111"
    },
    "i-f37785c7": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.27.113"
    },
    "i-f57785c1": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.29.67"
    },
    "i-f97785cd": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.25.204"
    },
    "i-fd7785c9": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.27.112"
    },
    "i-ff7785cb": {
        "Name": "identity-dev-stage-webhead-0715",
        "private_ip_address": "10.148.25.205"
    }
}
load balancers
{
    "bt-login-anosrep-org-0715": {
        "dns_name": "bt-login-anosrep-org-0715-1957531587.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0715",
                "id": "i-e17785d5",
                "private_ip_address": "10.148.27.11"
            },
            {
                "Name": "identity-dev-stage-bigtent-0715",
                "id": "i-e37785d7",
                "private_ip_address": "10.148.25.161"
            },
            {
                "Name": "identity-dev-stage-bigtent-0715",
                "id": "i-e77785d3",
                "private_ip_address": "10.148.29.220"
            }
        ]
    },
    "dbwrite-0715": {
        "dns_name": "internal-dbwrite-0715-715399042.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0715",
                "id": "i-ed7785d9",
                "private_ip_address": "10.148.29.146"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0715",
                "id": "i-e97785dd",
                "private_ip_address": "10.148.27.233"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0715",
                "id": "i-d57785e1",
                "private_ip_address": "10.148.25.8"
            }
        ]
    },
    "diresworb-org-0715": {
        "dns_name": "diresworb-org-0715-1639550646.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-8b7785bf",
                "private_ip_address": "10.148.29.69"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-897785bd",
                "private_ip_address": "10.148.29.68"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f17785c5",
                "private_ip_address": "10.148.27.111"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f37785c7",
                "private_ip_address": "10.148.27.113"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-fd7785c9",
                "private_ip_address": "10.148.27.112"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f57785c1",
                "private_ip_address": "10.148.29.67"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-ff7785cb",
                "private_ip_address": "10.148.25.205"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f97785cd",
                "private_ip_address": "10.148.25.204"
            }
        ]
    },
    "google-login-anosrep-org-0715": {
        "dns_name": "google-login-anosrep-org-0715-2141025933.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0715",
                "id": "i-d77785e3",
                "private_ip_address": "10.148.29.183"
            }
        ]
    },
    "keysign-0715": {
        "dns_name": "internal-keysign-0715-1805898145.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0715",
                "id": "i-d37785e7",
                "private_ip_address": "10.148.27.25"
            },
            {
                "Name": "identity-dev-stage-keysign-0715",
                "id": "i-dd7785e9",
                "private_ip_address": "10.148.25.246"
            }
        ]
    },
    "proxy-0715": {
        "dns_name": "internal-proxy-0715-1683124187.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0715",
                "id": "i-eb7785df",
                "private_ip_address": "10.148.27.87"
            },
            {
                "Name": "identity-dev-stage-proxy-0715",
                "id": "i-ef7785db",
                "private_ip_address": "10.148.29.205"
            }
        ]
    },
    "w-anosrep-org-0715": {
        "dns_name": "w-anosrep-org-0715-1396048698.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-ff7785cb",
                "private_ip_address": "10.148.25.205"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f57785c1",
                "private_ip_address": "10.148.29.67"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-897785bd",
                "private_ip_address": "10.148.29.68"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-8b7785bf",
                "private_ip_address": "10.148.29.69"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f17785c5",
                "private_ip_address": "10.148.27.111"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f37785c7",
                "private_ip_address": "10.148.27.113"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f97785cd",
                "private_ip_address": "10.148.25.204"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-fd7785c9",
                "private_ip_address": "10.148.27.112"
            }
        ]
    },
    "w-login-anosrep-org-0715": {
        "dns_name": "w-login-anosrep-org-0715-447494473.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-8b7785bf",
                "private_ip_address": "10.148.29.69"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-897785bd",
                "private_ip_address": "10.148.29.68"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f17785c5",
                "private_ip_address": "10.148.27.111"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f37785c7",
                "private_ip_address": "10.148.27.113"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f97785cd",
                "private_ip_address": "10.148.25.204"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-fd7785c9",
                "private_ip_address": "10.148.27.112"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-ff7785cb",
                "private_ip_address": "10.148.25.205"
            },
            {
                "Name": "identity-dev-stage-webhead-0715",
                "id": "i-f57785c1",
                "private_ip_address": "10.148.29.67"
            }
        ]
    }
}
instance_ip_list
"10.148.27.25 10.148.29.220 10.148.29.40 10.148.29.205 10.148.25.161 10.148.25.246 10.148.25.205 10.148.27.233 10.148.29.69 10.148.27.11 10.148.29.183 10.148.29.146 10.148.27.178 10.148.29.68 10.148.29.67 10.148.26.59 10.148.27.111 10.148.25.204 10.148.27.113 10.148.25.68 10.148.27.112 10.148.25.150 10.148.25.8 10.148.26.71 10.148.27.87"
```