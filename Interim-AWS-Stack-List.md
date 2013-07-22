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

# Stack 0719 : Production : us-west-2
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
    "i-22d05e15": {
        "Name": "identity-prod-prod-dbwrite-0719",
        "private_ip_address": "10.148.33.178"
    },
    "i-26d05e11": {
        "Name": "identity-prod-prod-dbwrite-0719",
        "private_ip_address": "10.148.35.104"
    },
    "i-3a21260f": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.148.34.50"
    },
    "i-3ad05e0d": {
        "Name": "identity-prod-prod-dbwrite-0719",
        "private_ip_address": "10.148.37.60"
    },
    "i-3ae46d0f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.37.93"
    },
    "i-3e0b1b0b": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.148.34.137"
    },
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-b2169985": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.37.29"
    },
    "i-c6d35df1": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.35.144"
    },
    "i-cad35dfd": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.33.63"
    },
    "i-ccd35dfb": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.33.62"
    },
    "i-ced35df9": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.33.61"
    },
    "i-d0d35de7": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.37.63"
    },
    "i-d2d35de5": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.37.62"
    },
    "i-d6d35de1": {
        "Name": "identity-prod-prod-bigtent-0719",
        "private_ip_address": "10.148.33.27"
    },
    "i-d8d35def": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.35.145"
    },
    "i-dad35ded": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.148.35.146"
    },
    "i-e01699d7": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.33.215"
    },
    "i-e0d35dd7": {
        "Name": "identity-prod-prod-bridge-gmail-0719",
        "private_ip_address": "10.148.33.250"
    },
    "i-e21699d5": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.35.199"
    },
    "i-e24d50d0": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.148.33.176"
    },
    "i-e6d35dd1": {
        "Name": "identity-prod-prod-keysign-0719",
        "private_ip_address": "10.148.37.110"
    },
    "i-ead35ddd": {
        "Name": "identity-prod-prod-bigtent-0719",
        "private_ip_address": "10.148.35.224"
    },
    "i-ecd35ddb": {
        "Name": "identity-prod-prod-bigtent-0719",
        "private_ip_address": "10.148.37.108"
    },
    "i-eed35dd9": {
        "Name": "identity-prod-prod-keysign-0719",
        "private_ip_address": "10.148.33.127"
    },
    "i-f8d35dcf": {
        "Name": "identity-prod-prod-bridge-gmail-0719",
        "private_ip_address": "10.148.37.80"
    }
}
load balancers
{
    "browserid-org-0719": {
        "dns_name": "browserid-org-0719-800294683.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-c6d35df1",
                "private_ip_address": "10.148.35.144"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-cad35dfd",
                "private_ip_address": "10.148.33.63"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-ccd35dfb",
                "private_ip_address": "10.148.33.62"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-ced35df9",
                "private_ip_address": "10.148.33.61"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d0d35de7",
                "private_ip_address": "10.148.37.63"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d2d35de5",
                "private_ip_address": "10.148.37.62"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d8d35def",
                "private_ip_address": "10.148.35.145"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-dad35ded",
                "private_ip_address": "10.148.35.146"
            }
        ]
    },
    "bt-login-persona-org-0719": {
        "dns_name": "bt-login-persona-org-0719-2092134991.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0719",
                "id": "i-d6d35de1",
                "private_ip_address": "10.148.33.27"
            },
            {
                "Name": "identity-prod-prod-bigtent-0719",
                "id": "i-ead35ddd",
                "private_ip_address": "10.148.35.224"
            },
            {
                "Name": "identity-prod-prod-bigtent-0719",
                "id": "i-ecd35ddb",
                "private_ip_address": "10.148.37.108"
            }
        ]
    },
    "dbwrite-0719": {
        "dns_name": "internal-dbwrite-0719-1648917922.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0719",
                "id": "i-26d05e11",
                "private_ip_address": "10.148.35.104"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0719",
                "id": "i-22d05e15",
                "private_ip_address": "10.148.33.178"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0719",
                "id": "i-3ad05e0d",
                "private_ip_address": "10.148.37.60"
            }
        ]
    },
    "gmail-login-persona-org-0719": {
        "dns_name": "gmail-login-persona-org-0719-1612617614.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0719",
                "id": "i-f8d35dcf",
                "private_ip_address": "10.148.37.80"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0719",
                "id": "i-e0d35dd7",
                "private_ip_address": "10.148.33.250"
            }
        ]
    },
    "keysign-0719": {
        "dns_name": "internal-keysign-0719-1222725705.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0719",
                "id": "i-eed35dd9",
                "private_ip_address": "10.148.33.127"
            },
            {
                "Name": "identity-prod-prod-keysign-0719",
                "id": "i-e6d35dd1",
                "private_ip_address": "10.148.37.110"
            }
        ]
    },
    "persona-org-0719": {
        "dns_name": "persona-org-0719-1705003799.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-cad35dfd",
                "private_ip_address": "10.148.33.63"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-ccd35dfb",
                "private_ip_address": "10.148.33.62"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-ced35df9",
                "private_ip_address": "10.148.33.61"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d0d35de7",
                "private_ip_address": "10.148.37.63"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d2d35de5",
                "private_ip_address": "10.148.37.62"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d8d35def",
                "private_ip_address": "10.148.35.145"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-dad35ded",
                "private_ip_address": "10.148.35.146"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-c6d35df1",
                "private_ip_address": "10.148.35.144"
            }
        ]
    }
}
instance_ip_list
"10.148.33.176 10.148.37.60 10.148.33.127 10.148.34.137 10.148.37.29 10.148.33.101 10.148.37.63 10.148.35.144 10.148.33.163 10.148.33.250 10.148.33.63 10.148.35.224 10.148.33.61 10.148.35.87 10.148.35.104 10.148.35.145 10.148.37.108 10.148.33.178 10.148.37.110 10.148.35.146 10.148.34.50 10.148.37.62 10.148.32.223 10.148.35.199 10.148.37.93 10.148.33.215 10.148.33.27 10.148.37.80 10.148.33.62"
```

# Stack 0719 : Production : us-east-1
train-2013.07.03
https://bugzilla.mozilla.org/show_bug.cgi?id=895112
```
instances
{
    "i-01dd976c": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.33.250"
    },
    "i-03dd976e": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.33.249"
    },
    "i-38b7e150": {
        "Name": "identity-prod-prod-bridge-gmail-0719",
        "private_ip_address": "10.146.33.138"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-5a5e3a34": {
        "Name": "identity-prod-prod-bridge-gmail-0719",
        "private_ip_address": "10.146.37.209"
    },
    "i-5cacaa30": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.37.191"
    },
    "i-6c0d7904": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.37.52"
    },
    "i-700d7918": {
        "Name": "identity-prod-prod-bigtent-0719",
        "private_ip_address": "10.146.37.109"
    },
    "i-720d791a": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.37.51"
    },
    "i-74926d1e": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.146.32.93"
    },
    "i-7bdd9716": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.33.248"
    },
    "i-8b8b98eb": {
        "Name": "identity-prod-prod-bridge-gmail-0719",
        "private_ip_address": "10.146.35.101"
    },
    "i-9eceedf2": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.146.32.116"
    },
    "i-9eedadf6": {
        "Name": "identity-prod-prod-dbwrite-0719",
        "private_ip_address": "10.146.33.148"
    },
    "i-a0bdd2ce": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.35.90"
    },
    "i-a25e9dca": {
        "Name": "identity-prod-prod-keysign-0719",
        "private_ip_address": "10.146.37.103"
    },
    "i-b9002bd4": {
        "Name": "identity-prod-prod-dbwrite-0719",
        "private_ip_address": "10.146.35.149"
    },
    "i-be5e9dd6": {
        "Name": "identity-prod-prod-dbwrite-0719",
        "private_ip_address": "10.146.37.100"
    },
    "i-be88ded6": {
        "Name": "identity-prod-prod-bigtent-0719",
        "private_ip_address": "10.146.33.68"
    },
    "i-c35251ab": {
        "Name": "identity-prod-prod-keysign-0719",
        "private_ip_address": "10.146.35.143"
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
    "i-d89b33b6": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.35.165"
    },
    "i-d9701db6": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.146.37.43"
    },
    "i-da9b33b4": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.35.166"
    },
    "i-dc9b33b2": {
        "Name": "identity-prod-prod-bigtent-0719",
        "private_ip_address": "10.146.35.228"
    },
    "i-de9b33b0": {
        "Name": "identity-prod-prod-webhead-0719",
        "private_ip_address": "10.146.35.167"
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
    "browserid-org-0719": {
        "dns_name": "browserid-org-0719-1969690533.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-01dd976c",
                "private_ip_address": "10.146.33.250"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-03dd976e",
                "private_ip_address": "10.146.33.249"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-720d791a",
                "private_ip_address": "10.146.37.51"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-7bdd9716",
                "private_ip_address": "10.146.33.248"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-da9b33b4",
                "private_ip_address": "10.146.35.166"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-de9b33b0",
                "private_ip_address": "10.146.35.167"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-6c0d7904",
                "private_ip_address": "10.146.37.52"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d89b33b6",
                "private_ip_address": "10.146.35.165"
            }
        ]
    },
    "bt-login-persona-org-0719": {
        "dns_name": "bt-login-persona-org-0719-1424360429.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0719",
                "id": "i-be88ded6",
                "private_ip_address": "10.146.33.68"
            },
            {
                "Name": "identity-prod-prod-bigtent-0719",
                "id": "i-700d7918",
                "private_ip_address": "10.146.37.109"
            },
            {
                "Name": "identity-prod-prod-bigtent-0719",
                "id": "i-dc9b33b2",
                "private_ip_address": "10.146.35.228"
            }
        ]
    },
    "dbwrite-0719": {
        "dns_name": "internal-dbwrite-0719-1274405920.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0719",
                "id": "i-9eedadf6",
                "private_ip_address": "10.146.33.148"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0719",
                "id": "i-b9002bd4",
                "private_ip_address": "10.146.35.149"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0719",
                "id": "i-be5e9dd6",
                "private_ip_address": "10.146.37.100"
            }
        ]
    },
    "gmail-login-persona-org-0719": {
        "dns_name": "gmail-login-persona-org-0719-1350135903.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0719",
                "id": "i-38b7e150",
                "private_ip_address": "10.146.33.138"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0719",
                "id": "i-5a5e3a34",
                "private_ip_address": "10.146.37.209"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0719",
                "id": "i-8b8b98eb",
                "private_ip_address": "10.146.35.101"
            }
        ]
    },
    "keysign-0719": {
        "dns_name": "internal-keysign-0719-760352147.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0719",
                "id": "i-a25e9dca",
                "private_ip_address": "10.146.37.103"
            },
            {
                "Name": "identity-prod-prod-keysign-0719",
                "id": "i-c35251ab",
                "private_ip_address": "10.146.35.143"
            }
        ]
    },
    "persona-org-0719": {
        "dns_name": "persona-org-0719-559466220.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-01dd976c",
                "private_ip_address": "10.146.33.250"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-03dd976e",
                "private_ip_address": "10.146.33.249"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-720d791a",
                "private_ip_address": "10.146.37.51"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-7bdd9716",
                "private_ip_address": "10.146.33.248"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-da9b33b4",
                "private_ip_address": "10.146.35.166"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-de9b33b0",
                "private_ip_address": "10.146.35.167"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-6c0d7904",
                "private_ip_address": "10.146.37.52"
            },
            {
                "Name": "identity-prod-prod-webhead-0719",
                "id": "i-d89b33b6",
                "private_ip_address": "10.146.35.165"
            }
        ]
    }
}
instance_ip_list
"10.146.37.103 10.146.35.228 10.146.32.223 10.146.35.165 10.146.32.93 10.146.33.250 10.146.33.148 10.146.35.90 10.146.37.100 10.146.35.143 10.146.33.213 10.146.37.109 10.146.35.166 10.146.33.8 10.146.35.101 10.146.32.116 10.146.37.43 10.146.37.191 10.146.33.149 10.146.33.138 10.146.33.68 10.146.37.52 10.146.37.209 10.146.35.149 10.146.35.167 10.146.33.248 10.146.37.51 10.146.33.249 10.146.33.98 10.146.35.96"
```

# Stack 0724 : Production : us-west-2
identity-bridge-gmail live
```
instances
{
    "i-0a3aa73d": {
        "Name": "identity-prod-prod-dbwrite-0724",
        "private_ip_address": "10.148.35.162"
    },
    "i-0c3aa73b": {
        "Name": "identity-prod-prod-dbwrite-0724",
        "private_ip_address": "10.148.37.105"
    },
    "i-0e3ff43b": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.148.33.163"
    },
    "i-103aa727": {
        "Name": "identity-prod-prod-bigtent-0724",
        "private_ip_address": "10.148.33.141"
    },
    "i-123aa725": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.33.112"
    },
    "i-143aa723": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.33.110"
    },
    "i-163aa721": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.33.109"
    },
    "i-1677d723": {
        "Name": "identity-prod-prod-rootzone-univ",
        "private_ip_address": "10.148.32.223"
    },
    "i-183aa72f": {
        "Name": "identity-prod-prod-keysign-0724",
        "private_ip_address": "10.148.33.80"
    },
    "i-1a3aa72d": {
        "Name": "identity-prod-prod-bridge-gmail-0724",
        "private_ip_address": "10.148.33.180"
    },
    "i-1c3aa72b": {
        "Name": "identity-prod-prod-keysign-0724",
        "private_ip_address": "10.148.37.226"
    },
    "i-1cda4f2b": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.148.33.232"
    },
    "i-1e3aa729": {
        "Name": "identity-prod-prod-bridge-gmail-0724",
        "private_ip_address": "10.148.35.167"
    },
    "i-203aa717": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.35.236"
    },
    "i-223aa715": {
        "Name": "identity-prod-prod-bigtent-0724",
        "private_ip_address": "10.148.37.176"
    },
    "i-243aa713": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.37.119"
    },
    "i-263aa711": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.37.118"
    },
    "i-2a3aa71d": {
        "Name": "identity-prod-prod-bridge-gmail-0724",
        "private_ip_address": "10.148.37.180"
    },
    "i-2c3aa71b": {
        "Name": "identity-prod-prod-bigtent-0724",
        "private_ip_address": "10.148.35.74"
    },
    "i-2e3aa719": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.35.237"
    },
    "i-383aa70f": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.148.37.117"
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
    "i-42e95977": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.148.33.101"
    },
    "i-5ae76e6f": {
        "Name": "identity-prod-prod-dbread-univ",
        "private_ip_address": "10.148.35.87"
    },
    "i-763aa741": {
        "Name": "identity-prod-prod-dbwrite-0724",
        "private_ip_address": "10.148.33.81"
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
    "browserid-org-0724": {
        "dns_name": "browserid-org-0724-110878903.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-123aa725",
                "private_ip_address": "10.148.33.112"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-143aa723",
                "private_ip_address": "10.148.33.110"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-163aa721",
                "private_ip_address": "10.148.33.109"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-203aa717",
                "private_ip_address": "10.148.35.236"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-243aa713",
                "private_ip_address": "10.148.37.119"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-263aa711",
                "private_ip_address": "10.148.37.118"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-2e3aa719",
                "private_ip_address": "10.148.35.237"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-383aa70f",
                "private_ip_address": "10.148.37.117"
            }
        ]
    },
    "bt-login-persona-org-0724": {
        "dns_name": "bt-login-persona-org-0724-334229135.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0724",
                "id": "i-2c3aa71b",
                "private_ip_address": "10.148.35.74"
            },
            {
                "Name": "identity-prod-prod-bigtent-0724",
                "id": "i-103aa727",
                "private_ip_address": "10.148.33.141"
            },
            {
                "Name": "identity-prod-prod-bigtent-0724",
                "id": "i-223aa715",
                "private_ip_address": "10.148.37.176"
            }
        ]
    },
    "dbwrite-0724": {
        "dns_name": "internal-dbwrite-0724-1976734298.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0724",
                "id": "i-0c3aa73b",
                "private_ip_address": "10.148.37.105"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0724",
                "id": "i-0a3aa73d",
                "private_ip_address": "10.148.35.162"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0724",
                "id": "i-763aa741",
                "private_ip_address": "10.148.33.81"
            }
        ]
    },
    "gmail-login-persona-org-0724": {
        "dns_name": "gmail-login-persona-org-0724-1859210712.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0724",
                "id": "i-1a3aa72d",
                "private_ip_address": "10.148.33.180"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0724",
                "id": "i-1e3aa729",
                "private_ip_address": "10.148.35.167"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0724",
                "id": "i-2a3aa71d",
                "private_ip_address": "10.148.37.180"
            }
        ]
    },
    "keysign-0724": {
        "dns_name": "internal-keysign-0724-1486683145.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0724",
                "id": "i-1c3aa72b",
                "private_ip_address": "10.148.37.226"
            },
            {
                "Name": "identity-prod-prod-keysign-0724",
                "id": "i-183aa72f",
                "private_ip_address": "10.148.33.80"
            }
        ]
    },
    "persona-org-0724": {
        "dns_name": "persona-org-0724-602461580.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-123aa725",
                "private_ip_address": "10.148.33.112"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-143aa723",
                "private_ip_address": "10.148.33.110"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-163aa721",
                "private_ip_address": "10.148.33.109"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-203aa717",
                "private_ip_address": "10.148.35.236"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-243aa713",
                "private_ip_address": "10.148.37.119"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-263aa711",
                "private_ip_address": "10.148.37.118"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-2e3aa719",
                "private_ip_address": "10.148.35.237"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-383aa70f",
                "private_ip_address": "10.148.37.117"
            }
        ]
    }
}
instance_ip_list
"10.148.35.236 10.148.37.105 10.148.33.176 10.148.35.87 10.148.37.119 10.148.37.93 10.148.34.137 10.148.37.176 10.148.35.167 10.148.33.232 10.148.37.117 10.148.37.226 10.148.33.163 10.148.33.180 10.148.33.110 10.148.35.74 10.148.35.237 10.148.33.101 10.148.35.162 10.148.33.81 10.148.34.50 10.148.37.53 10.148.33.141 10.148.37.180 10.148.32.223 10.148.33.109 10.148.35.199 10.148.33.112 10.148.37.118 10.148.33.80"
```

# Stack 0724 : Production : us-east-1
identity-bridge-gmail live
```
instances
{
    "i-0ef0c365": {
        "Name": "identity-prod-prod-bridge-gmail-0724",
        "private_ip_address": "10.146.33.150"
    },
    "i-2d77dc42": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.37.176"
    },
    "i-2f77dc40": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.37.175"
    },
    "i-30f0c35b": {
        "Name": "identity-prod-prod-bigtent-0724",
        "private_ip_address": "10.146.33.94"
    },
    "i-3177dc5e": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.37.174"
    },
    "i-324c1851": {
        "Name": "identity-prod-prod-dbwrite-0724",
        "private_ip_address": "10.146.37.35"
    },
    "i-3d22a950": {
        "Name": "identity-prod-prod-metric-univ",
        "private_ip_address": "10.146.33.149"
    },
    "i-5cacaa30": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.37.191"
    },
    "i-6bacf004": {
        "Name": "identity-prod-prod-keysign-0724",
        "private_ip_address": "10.146.37.254"
    },
    "i-74147c15": {
        "Name": "identity-prod-prod-bridge-gmail-0724",
        "private_ip_address": "10.146.35.45"
    },
    "i-74926d1e": {
        "Name": "identity-prod-prod-graphite-univ",
        "private_ip_address": "10.146.32.93"
    },
    "i-7b445310": {
        "Name": "identity-prod-prod-bigtent-0724",
        "private_ip_address": "10.146.37.192"
    },
    "i-7e147c1f": {
        "Name": "identity-prod-prod-bigtent-0724",
        "private_ip_address": "10.146.35.13"
    },
    "i-8fb1ede0": {
        "Name": "identity-prod-prod-bridge-gmail-0724",
        "private_ip_address": "10.146.37.96"
    },
    "i-9eceedf2": {
        "Name": "identity-prod-prod-admin-univ",
        "private_ip_address": "10.146.32.116"
    },
    "i-a0bdd2ce": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.35.90"
    },
    "i-a3054ec1": {
        "Name": "identity-prod-prod-dbwrite-0724",
        "private_ip_address": "10.146.33.180"
    },
    "i-c3ed48ae": {
        "Name": "identity-prod-prod-dbwrite-0724",
        "private_ip_address": "10.146.35.14"
    },
    "i-c7ed48aa": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.35.169"
    },
    "i-c9ed48a4": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.35.168"
    },
    "i-ca63e7af": {
        "Name": "identity-prod-prod-keysign-0724",
        "private_ip_address": "10.146.35.86"
    },
    "i-cb3509a9": {
        "Name": "identity-prod-prod-monitor-univ",
        "private_ip_address": "10.146.33.98"
    },
    "i-cbed48a6": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.35.170"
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
    "i-e5769587": {
        "Name": "identity-prod-prod-proxy-univ",
        "private_ip_address": "10.146.33.8"
    },
    "i-e88aa382": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.33.211"
    },
    "i-ea8aa380": {
        "Name": "identity-prod-prod-webhead-0724",
        "private_ip_address": "10.146.33.210"
    },
    "i-f6f46e97": {
        "Name": "identity-prod-prod-db-univ",
        "private_ip_address": "10.146.35.96"
    }
}
load balancers
{
    "browserid-org-0724": {
        "dns_name": "browserid-org-0724-1764351502.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-3177dc5e",
                "private_ip_address": "10.146.37.174"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-2f77dc40",
                "private_ip_address": "10.146.37.175"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-2d77dc42",
                "private_ip_address": "10.146.37.176"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-c7ed48aa",
                "private_ip_address": "10.146.35.169"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-c9ed48a4",
                "private_ip_address": "10.146.35.168"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-cbed48a6",
                "private_ip_address": "10.146.35.170"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-e88aa382",
                "private_ip_address": "10.146.33.211"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-ea8aa380",
                "private_ip_address": "10.146.33.210"
            }
        ]
    },
    "bt-login-persona-org-0724": {
        "dns_name": "bt-login-persona-org-0724-1093517467.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bigtent-0724",
                "id": "i-30f0c35b",
                "private_ip_address": "10.146.33.94"
            },
            {
                "Name": "identity-prod-prod-bigtent-0724",
                "id": "i-7b445310",
                "private_ip_address": "10.146.37.192"
            },
            {
                "Name": "identity-prod-prod-bigtent-0724",
                "id": "i-7e147c1f",
                "private_ip_address": "10.146.35.13"
            }
        ]
    },
    "dbwrite-0724": {
        "dns_name": "internal-dbwrite-0724-388744054.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-dbwrite-0724",
                "id": "i-a3054ec1",
                "private_ip_address": "10.146.33.180"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0724",
                "id": "i-c3ed48ae",
                "private_ip_address": "10.146.35.14"
            },
            {
                "Name": "identity-prod-prod-dbwrite-0724",
                "id": "i-324c1851",
                "private_ip_address": "10.146.37.35"
            }
        ]
    },
    "gmail-login-persona-org-0724": {
        "dns_name": "gmail-login-persona-org-0724-1046631467.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-bridge-gmail-0724",
                "id": "i-74147c15",
                "private_ip_address": "10.146.35.45"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0724",
                "id": "i-0ef0c365",
                "private_ip_address": "10.146.33.150"
            },
            {
                "Name": "identity-prod-prod-bridge-gmail-0724",
                "id": "i-8fb1ede0",
                "private_ip_address": "10.146.37.96"
            }
        ]
    },
    "keysign-0724": {
        "dns_name": "internal-keysign-0724-609403982.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-keysign-0724",
                "id": "i-6bacf004",
                "private_ip_address": "10.146.37.254"
            },
            {
                "Name": "identity-prod-prod-keysign-0724",
                "id": "i-ca63e7af",
                "private_ip_address": "10.146.35.86"
            }
        ]
    },
    "persona-org-0724": {
        "dns_name": "persona-org-0724-361464122.us-east-1.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-2f77dc40",
                "private_ip_address": "10.146.37.175"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-3177dc5e",
                "private_ip_address": "10.146.37.174"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-2d77dc42",
                "private_ip_address": "10.146.37.176"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-c7ed48aa",
                "private_ip_address": "10.146.35.169"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-c9ed48a4",
                "private_ip_address": "10.146.35.168"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-cbed48a6",
                "private_ip_address": "10.146.35.170"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-e88aa382",
                "private_ip_address": "10.146.33.211"
            },
            {
                "Name": "identity-prod-prod-webhead-0724",
                "id": "i-ea8aa380",
                "private_ip_address": "10.146.33.210"
            }
        ]
    }
}
instance_ip_list
"10.146.33.94 10.146.35.13 10.146.37.174 10.146.33.8 10.146.37.35 10.146.35.45 10.146.33.210 10.146.32.223 10.146.37.43 10.146.32.93 10.146.33.98 10.146.35.90 10.146.33.150 10.146.33.213 10.146.33.211 10.146.37.192 10.146.35.170 10.146.32.116 10.146.37.96 10.146.37.191 10.146.33.180 10.146.35.14 10.146.33.149 10.146.37.176 10.146.37.254 10.146.35.169 10.146.35.86 10.146.37.175 10.146.35.168 10.146.35.96"
```