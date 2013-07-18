This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

All details about accessing hosts and about monitoring can be found in the [[Access Guide]]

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

# Stack 0718 : Production : us-west-2
train-2013.07.03
https://bugzilla.mozilla.org/show_bug.cgi?id=895112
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
    "i-40860977": {
        "Name": "identity-prod-prod-keysign-0718",
        "private_ip_address": "10.148.35.5"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-5c86096b": {
        "Name": "identity-prod-prod-keysign-0718",
        "private_ip_address": "10.148.37.37"
    },
    "i-60860957": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.33.63"
    },
    "i-62860955": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.33.62"
    },
    "i-64860953": {
        "Name": "identity-prod-prod-bigtent-0718",
        "private_ip_address": "10.148.35.235"
    },
    "i-6886095f": {
        "Name": "identity-prod-prod-bigtent-0718",
        "private_ip_address": "10.148.33.219"
    },
    "i-6e860959": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.33.64"
    },
    "i-72860945": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.37.91"
    },
    "i-74860943": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.37.92"
    },
    "i-76860941": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.37.94"
    },
    "i-7a86094d": {
        "Name": "identity-prod-prod-bigtent-0718",
        "private_ip_address": "10.148.37.68"
    },
    "i-7c86094b": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.35.111"
    },
    "i-7e860949": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.148.35.112"
    },
    "i-908609a7": {
        "Name": "identity-prod-prod-bridge-gmail-0718",
        "private_ip_address": "10.148.33.29"
    },
    "i-928609a5": {
        "Name": "identity-prod-prod-proxy-0718",
        "private_ip_address": "10.148.33.249"
    },
    "i-a886099f": {
        "Name": "identity-prod-prod-bridge-gmail-0718",
        "private_ip_address": "10.148.35.83"
    },
    "i-ac86099b": {
        "Name": "identity-prod-prod-proxy-0718",
        "private_ip_address": "10.148.35.227"
    },
    "i-ae860999": {
        "Name": "identity-prod-prod-bridge-gmail-0718",
        "private_ip_address": "10.148.37.46"
    },
    "i-b0860987": {
        "Name": "identity-prod-prod-dbwrite-0718",
        "private_ip_address": "10.148.35.145"
    },
    "i-b4860983": {
        "Name": "identity-prod-prod-dbwrite-0718",
        "private_ip_address": "10.148.37.100"
    },
    "i-be860989": {
        "Name": "identity-prod-prod-dbwrite-0718",
        "private_ip_address": "10.148.33.96"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    }
}
load balancers
{
    "browserid-org-0718": {
        "dns_name": "browserid-org-0718-775306532.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-60860957",
                "private_ip_address": "10.148.33.63"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-62860955",
                "private_ip_address": "10.148.33.62"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-6e860959",
                "private_ip_address": "10.148.33.64"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-72860945",
                "private_ip_address": "10.148.37.91"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-74860943",
                "private_ip_address": "10.148.37.92"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-76860941",
                "private_ip_address": "10.148.37.94"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-7c86094b",
                "private_ip_address": "10.148.35.111"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-7e860949",
                "private_ip_address": "10.148.35.112"
            }
        ]
    },
    "bt-login-persona-org-0718": {
        "dns_name": "bt-login-persona-org-0718-1923752644.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0718",
                "id": "i-7a86094d",
                "private_ip_address": "10.148.37.68"
            },
            {
                "Name": "identity-prod-prod-bigtent-0718",
                "id": "i-64860953",
                "private_ip_address": "10.148.35.235"
            },
            {
                "Name": "identity-prod-prod-bigtent-0718",
                "id": "i-6886095f",
                "private_ip_address": "10.148.33.219"
            }
        ]
    },
    "dbwrite-0718": {
        "dns_name": "internal-dbwrite-0718-2030116376.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0718",
                "id": "i-b0860987",
                "private_ip_address": "10.148.35.145"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0718",
                "id": "i-b4860983",
                "private_ip_address": "10.148.37.100"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0718",
                "id": "i-be860989",
                "private_ip_address": "10.148.33.96"
            }
        ]
    },
    "gmail-login-persona-org-0718": {
        "dns_name": "gmail-login-persona-org-0718-1251182571.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0718",
                "id": "i-a886099f",
                "private_ip_address": "10.148.35.83"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0718",
                "id": "i-ae860999",
                "private_ip_address": "10.148.37.46"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0718",
                "id": "i-908609a7",
                "private_ip_address": "10.148.33.29"
            }
        ]
    },
    "keysign-0718": {
        "dns_name": "internal-keysign-0718-58279500.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0718",
                "id": "i-40860977",
                "private_ip_address": "10.148.35.5"
            },
            {
                "Name": "identity-prod-prod-keysign-0718",
                "id": "i-5c86096b",
                "private_ip_address": "10.148.37.37"
            }
        ]
    },
    "persona-org-0718": {
        "dns_name": "persona-org-0718-928660508.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-60860957",
                "private_ip_address": "10.148.33.63"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-62860955",
                "private_ip_address": "10.148.33.62"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-6e860959",
                "private_ip_address": "10.148.33.64"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-72860945",
                "private_ip_address": "10.148.37.91"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-74860943",
                "private_ip_address": "10.148.37.92"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-76860941",
                "private_ip_address": "10.148.37.94"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-7c86094b",
                "private_ip_address": "10.148.35.111"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-7e860949",
                "private_ip_address": "10.148.35.112"
            }
        ]
    },
    "proxy-0718": {
        "dns_name": "internal-proxy-0718-1208485420.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-proxy-0718",
                "id": "i-ac86099b",
                "private_ip_address": "10.148.35.227"
            },
            {
                "Name": "identity-prod-prod-proxy-0718",
                "id": "i-928609a5",
                "private_ip_address": "10.148.33.249"
            }
        ]
    }
}
instance_ip_list
"10.148.37.91 10.148.33.176 10.148.37.100 10.148.37.93 10.148.33.29 10.148.34.137 10.148.33.249 10.148.35.235 10.148.37.46 10.148.35.227 10.148.33.163 10.148.33.62 10.148.35.87 10.148.33.101 10.148.37.92 10.148.35.145 10.148.35.111 10.148.35.83 10.148.33.64 10.148.33.63 10.148.37.68 10.148.34.50 10.148.35.5 10.148.33.219 10.148.33.96 10.148.32.223 10.148.37.94 10.148.37.37 10.148.35.112"
```

# Stack 0718 : Production : us-east-1
train-2013.07.03
https://bugzilla.mozilla.org/show_bug.cgi?id=895112
```
instances
{
    "i-1d7c7770": {
        "Name": "identity-prod-prod-bigtent-0718",
        "private_ip_address": "10.146.35.101"
    },
    "i-272b204a": {
        "Name": "identity-prod-prod-bridge-gmail-0718",
        "private_ip_address": "10.146.35.116"
    },
    "i-312b205c": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.35.199"
    },
    "i-332b205e": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.35.197"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-55f36d3a": {
        "Name": "identity-prod-prod-bridge-gmail-0718",
        "private_ip_address": "10.146.37.6"
    },
    "i-74926d1e": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.146.32.93"
    },
    "i-949ce0fa": {
        "Name": "identity-prod-prod-keysign-0718",
        "private_ip_address": "10.146.33.42"
    },
    "i-9eceedf2": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.146.32.116"
    },
    "i-a1b7a6ce": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.37.171"
    },
    "i-a3b7a6cc": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.37.170"
    },
    "i-b0b5f0da": {
        "Name": "identity-prod-prod-bridge-gmail-0718",
        "private_ip_address": "10.146.33.183"
    },
    "i-b60827d8": {
        "Name": "identity-prod-prod-bigtent-0718",
        "private_ip_address": "10.146.37.60"
    },
    "i-b7141fda": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.35.198"
    },
    "i-bd141fd0": {
        "Name": "identity-prod-prod-keysign-0718",
        "private_ip_address": "10.146.35.173"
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
    "i-e0b1d885": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.33.65"
    },
    "i-e2b1d887": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.33.64"
    },
    "i-f2b1d897": {
        "Name": "identity-prod-prod-bigtent-0718",
        "private_ip_address": "10.146.33.100"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    },
    "i-fcb1d899": {
        "Name": "identity-prod-prod-webhead-0718",
        "private_ip_address": "10.146.33.66"
    }
}
load balancers
{
    "browserid-org-0718": {
        "dns_name": "browserid-org-0718-1324102690.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-312b205c",
                "private_ip_address": "10.146.35.199"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-332b205e",
                "private_ip_address": "10.146.35.197"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-a1b7a6ce",
                "private_ip_address": "10.146.37.171"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-a3b7a6cc",
                "private_ip_address": "10.146.37.170"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-b7141fda",
                "private_ip_address": "10.146.35.198"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-e0b1d885",
                "private_ip_address": "10.146.33.65"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-e2b1d887",
                "private_ip_address": "10.146.33.64"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-fcb1d899",
                "private_ip_address": "10.146.33.66"
            }
        ]
    },
    "bt-login-persona-org-0718": {
        "dns_name": "bt-login-persona-org-0718-2144665358.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0718",
                "id": "i-1d7c7770",
                "private_ip_address": "10.146.35.101"
            },
            {
                "Name": "identity-prod-prod-bigtent-0718",
                "id": "i-b60827d8",
                "private_ip_address": "10.146.37.60"
            },
            {
                "Name": "identity-prod-prod-bigtent-0718",
                "id": "i-f2b1d897",
                "private_ip_address": "10.146.33.100"
            }
        ]
    },
    "dbwrite-0718": {
        "dns_name": "internal-dbwrite-0718-973842073.us-east-1.elb.amazonaws.com",
        "instances": []
    },
    "gmail-login-persona-org-0718": {
        "dns_name": "gmail-login-persona-org-0718-313986882.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0718",
                "id": "i-272b204a",
                "private_ip_address": "10.146.35.116"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0718",
                "id": "i-55f36d3a",
                "private_ip_address": "10.146.37.6"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0718",
                "id": "i-b0b5f0da",
                "private_ip_address": "10.146.33.183"
            }
        ]
    },
    "keysign-0718": {
        "dns_name": "internal-keysign-0718-993994924.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0718",
                "id": "i-949ce0fa",
                "private_ip_address": "10.146.33.42"
            },
            {
                "Name": "identity-prod-prod-keysign-0718",
                "id": "i-bd141fd0",
                "private_ip_address": "10.146.35.173"
            }
        ]
    },
    "persona-org-0718": {
        "dns_name": "persona-org-0718-1838617964.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-312b205c",
                "private_ip_address": "10.146.35.199"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-332b205e",
                "private_ip_address": "10.146.35.197"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-a1b7a6ce",
                "private_ip_address": "10.146.37.171"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-a3b7a6cc",
                "private_ip_address": "10.146.37.170"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-b7141fda",
                "private_ip_address": "10.146.35.198"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-e0b1d885",
                "private_ip_address": "10.146.33.65"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-e2b1d887",
                "private_ip_address": "10.146.33.64"
            },
            {
                "Name": "identity-prod-prod-webhead-0718",
                "id": "i-fcb1d899",
                "private_ip_address": "10.146.33.66"
            }
        ]
    },
    "proxy-0718": {
        "dns_name": "internal-proxy-0718-1960944179.us-east-1.elb.amazonaws.com",
        "instances": []
    }
}
instance_ip_list
"10.146.32.223 10.146.33.100 10.146.32.93 10.146.33.183 10.146.33.98 10.146.35.197 10.146.33.213 10.146.35.101 10.146.33.65 10.146.37.171 10.146.33.66 10.146.32.116 10.146.37.170 10.146.33.149 10.146.33.64 10.146.33.42 10.146.35.173 10.146.35.198 10.146.37.60 10.146.37.43 10.146.37.6 10.146.35.199 10.146.35.116 10.146.35.96"
```