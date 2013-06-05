This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0530 : Staging : train-2013.05.22-1
```
instances
{
    "i-4a0f6c7f": {
        "Name": "identity-dev-stage-keysign-0530",
        "private_ip_address": "10.148.29.147"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-800f6cb5": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.27.199"
    },
    "i-820f6cb7": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.27.198"
    },
    "i-840f6cb1": {
        "Name": "identity-dev-stage-admin-0530",
        "private_ip_address": "10.148.24.176"
    },
    "i-860f6cb3": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.27.197"
    },
    "i-8a0f6cbf": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.25.117"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-980f6cad": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.29.101"
    },
    "i-9c0f6ca9": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.29.102"
    },
    "i-9e0f6cab": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.29.103"
    },
    "i-b00f6c85": {
        "Name": "identity-dev-stage-keysign-0530",
        "private_ip_address": "10.148.25.209"
    },
    "i-b20f6c87": {
        "Name": "identity-dev-stage-dbwrite-0530",
        "private_ip_address": "10.148.27.160"
    },
    "i-b40f6c81": {
        "Name": "identity-dev-stage-dbwrite-0530",
        "private_ip_address": "10.148.29.154"
    },
    "i-b60f6c83": {
        "Name": "identity-dev-stage-proxy-0530",
        "private_ip_address": "10.148.29.246"
    },
    "i-b80f6c8d": {
        "Name": "identity-dev-stage-proxy-0530",
        "private_ip_address": "10.148.25.34"
    },
    "i-ba0f6c8f": {
        "Name": "identity-dev-stage-dbwrite-0530",
        "private_ip_address": "10.148.25.124"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    },
    "i-e60f6cd3": {
        "Name": "identity-dev-stage-graphite-0530",
        "private_ip_address": "10.148.25.39"
    },
    "i-f40f6cc1": {
        "Name": "identity-dev-stage-webhead-0530",
        "private_ip_address": "10.148.25.116"
    },
    "i-f60f6cc3": {
        "Name": "identity-dev-stage-bigtent-0530",
        "private_ip_address": "10.148.29.122"
    },
    "i-fc0f6cc9": {
        "Name": "identity-dev-stage-bigtent-0530",
        "private_ip_address": "10.148.27.220"
    },
    "i-fe0f6ccb": {
        "Name": "identity-dev-stage-bigtent-0530",
        "private_ip_address": "10.148.25.148"
    }
}
bastion_ip
"54.244.39.247"
load balancers
{
    "bt-login-anosrep-org-0530": {
        "dns_name": "bt-login-anosrep-org-0530-1145774203.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0530",
                "id": "i-f60f6cc3",
                "private_ip_address": "10.148.29.122"
            },
            {
                "Name": "identity-dev-stage-bigtent-0530",
                "id": "i-fe0f6ccb",
                "private_ip_address": "10.148.25.148"
            },
            {
                "Name": "identity-dev-stage-bigtent-0530",
                "id": "i-fc0f6cc9",
                "private_ip_address": "10.148.27.220"
            }
        ]
    },
    "dbwrite-0530": {
        "dns_name": "internal-dbwrite-0530-1252853475.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0530",
                "id": "i-b40f6c81",
                "private_ip_address": "10.148.29.154"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0530",
                "id": "i-b20f6c87",
                "private_ip_address": "10.148.27.160"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0530",
                "id": "i-ba0f6c8f",
                "private_ip_address": "10.148.25.124"
            }
        ]
    },
    "diresworb-org-0530": {
        "dns_name": "diresworb-org-0530-1457766042.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-f40f6cc1",
                "private_ip_address": "10.148.25.116"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-800f6cb5",
                "private_ip_address": "10.148.27.199"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-820f6cb7",
                "private_ip_address": "10.148.27.198"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-860f6cb3",
                "private_ip_address": "10.148.27.197"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-8a0f6cbf",
                "private_ip_address": "10.148.25.117"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-980f6cad",
                "private_ip_address": "10.148.29.101"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-9c0f6ca9",
                "private_ip_address": "10.148.29.102"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-9e0f6cab",
                "private_ip_address": "10.148.29.103"
            }
        ]
    },
    "keysign-0530": {
        "dns_name": "internal-keysign-0530-568170213.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0530",
                "id": "i-4a0f6c7f",
                "private_ip_address": "10.148.29.147"
            },
            {
                "Name": "identity-dev-stage-keysign-0530",
                "id": "i-b00f6c85",
                "private_ip_address": "10.148.25.209"
            }
        ]
    },
    "proxy-0530": {
        "dns_name": "internal-proxy-0530-2033116540.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0530",
                "id": "i-b80f6c8d",
                "private_ip_address": "10.148.25.34"
            },
            {
                "Name": "identity-dev-stage-proxy-0530",
                "id": "i-b60f6c83",
                "private_ip_address": "10.148.29.246"
            }
        ]
    },
    "w-anosrep-org-0530": {
        "dns_name": "w-anosrep-org-0530-794530208.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-f40f6cc1",
                "private_ip_address": "10.148.25.116"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-800f6cb5",
                "private_ip_address": "10.148.27.199"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-820f6cb7",
                "private_ip_address": "10.148.27.198"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-860f6cb3",
                "private_ip_address": "10.148.27.197"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-8a0f6cbf",
                "private_ip_address": "10.148.25.117"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-980f6cad",
                "private_ip_address": "10.148.29.101"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-9c0f6ca9",
                "private_ip_address": "10.148.29.102"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-9e0f6cab",
                "private_ip_address": "10.148.29.103"
            }
        ]
    },
    "w-login-anosrep-org-0530": {
        "dns_name": "w-login-anosrep-org-0530-1269324584.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-800f6cb5",
                "private_ip_address": "10.148.27.199"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-820f6cb7",
                "private_ip_address": "10.148.27.198"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-860f6cb3",
                "private_ip_address": "10.148.27.197"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-8a0f6cbf",
                "private_ip_address": "10.148.25.117"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-980f6cad",
                "private_ip_address": "10.148.29.101"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-9c0f6ca9",
                "private_ip_address": "10.148.29.102"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-9e0f6cab",
                "private_ip_address": "10.148.29.103"
            },
            {
                "Name": "identity-dev-stage-webhead-0530",
                "id": "i-f40f6cc1",
                "private_ip_address": "10.148.25.116"
            }
        ]
    }
}
instance_ip_list
"10.148.27.199 10.148.25.39 10.148.29.40 10.148.29.102 10.148.25.124 10.148.29.246 10.148.25.116 10.148.27.160 10.148.25.34 10.148.27.92 10.148.24.176 10.148.29.103 10.148.29.154 10.148.25.150 10.148.25.68 10.148.25.209 10.148.27.198 10.148.27.220 10.148.27.197 10.148.29.101 10.148.29.147 10.148.29.122 10.148.25.117 10.148.25.148"
```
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

# Stack 0601 : Staging : train-2013.04.26 (for DB schema change testing)
```
instances
{
    "i-40503b75": {
        "Name": "identity-dev-stage-bigtent-0601",
        "private_ip_address": "10.148.25.143"
    },
    "i-44503b71": {
        "Name": "identity-dev-stage-dbwrite-0601",
        "private_ip_address": "10.148.25.48"
    },
    "i-46503b73": {
        "Name": "identity-dev-stage-keysign-0601",
        "private_ip_address": "10.148.27.234"
    },
    "i-4a503b7f": {
        "Name": "identity-dev-stage-graphite-0601",
        "private_ip_address": "10.148.27.115"
    },
    "i-4c503b79": {
        "Name": "identity-dev-stage-admin-0601",
        "private_ip_address": "10.148.26.218"
    },
    "i-50503b65": {
        "Name": "identity-dev-stage-dbwrite-0601",
        "private_ip_address": "10.148.29.146"
    },
    "i-52503b67": {
        "Name": "identity-dev-stage-proxy-0601",
        "private_ip_address": "10.148.27.237"
    },
    "i-56503b63": {
        "Name": "identity-dev-stage-proxy-0601",
        "private_ip_address": "10.148.29.119"
    },
    "i-58503b6d": {
        "Name": "identity-dev-stage-dbwrite-0601",
        "private_ip_address": "10.148.27.166"
    },
    "i-5a503b6f": {
        "Name": "identity-dev-stage-bigtent-0601",
        "private_ip_address": "10.148.27.58"
    },
    "i-5c503b69": {
        "Name": "identity-dev-stage-bigtent-0601",
        "private_ip_address": "10.148.29.160"
    },
    "i-5e503b6b": {
        "Name": "identity-dev-stage-keysign-0601",
        "private_ip_address": "10.148.29.83"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-60503b55": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.27.32"
    },
    "i-62503b57": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.27.33"
    },
    "i-64503b51": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.29.109"
    },
    "i-66503b53": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.27.31"
    },
    "i-68503b5d": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.25.201"
    },
    "i-6a503b5f": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.25.200"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-6e503b5b": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.25.199"
    },
    "i-7a503b4f": {
        "Name": "identity-dev-stage-webhead-0601",
        "private_ip_address": "10.148.29.110"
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
"50.112.154.152"
load balancers
{
    "bt-login-anosrep-org-0601": {
        "dns_name": "bt-login-anosrep-org-0601-114767143.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0601",
                "id": "i-40503b75",
                "private_ip_address": "10.148.25.143"
            },
            {
                "Name": "identity-dev-stage-bigtent-0601",
                "id": "i-5a503b6f",
                "private_ip_address": "10.148.27.58"
            },
            {
                "Name": "identity-dev-stage-bigtent-0601",
                "id": "i-5c503b69",
                "private_ip_address": "10.148.29.160"
            }
        ]
    },
    "dbwrite-0601": {
        "dns_name": "internal-dbwrite-0601-1188020585.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0601",
                "id": "i-50503b65",
                "private_ip_address": "10.148.29.146"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0601",
                "id": "i-44503b71",
                "private_ip_address": "10.148.25.48"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0601",
                "id": "i-58503b6d",
                "private_ip_address": "10.148.27.166"
            }
        ]
    },
    "diresworb-org-0601": {
        "dns_name": "diresworb-org-0601-1408228341.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-60503b55",
                "private_ip_address": "10.148.27.32"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-62503b57",
                "private_ip_address": "10.148.27.33"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-64503b51",
                "private_ip_address": "10.148.29.109"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-66503b53",
                "private_ip_address": "10.148.27.31"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-68503b5d",
                "private_ip_address": "10.148.25.201"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-6a503b5f",
                "private_ip_address": "10.148.25.200"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-6e503b5b",
                "private_ip_address": "10.148.25.199"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-7a503b4f",
                "private_ip_address": "10.148.29.110"
            }
        ]
    },
    "keysign-0601": {
        "dns_name": "internal-keysign-0601-1191290357.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0601",
                "id": "i-5e503b6b",
                "private_ip_address": "10.148.29.83"
            },
            {
                "Name": "identity-dev-stage-keysign-0601",
                "id": "i-46503b73",
                "private_ip_address": "10.148.27.234"
            }
        ]
    },
    "proxy-0601": {
        "dns_name": "internal-proxy-0601-722773611.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0601",
                "id": "i-52503b67",
                "private_ip_address": "10.148.27.237"
            },
            {
                "Name": "identity-dev-stage-proxy-0601",
                "id": "i-56503b63",
                "private_ip_address": "10.148.29.119"
            }
        ]
    },
    "w-anosrep-org-0601": {
        "dns_name": "w-anosrep-org-0601-1371968083.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-60503b55",
                "private_ip_address": "10.148.27.32"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-62503b57",
                "private_ip_address": "10.148.27.33"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-64503b51",
                "private_ip_address": "10.148.29.109"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-66503b53",
                "private_ip_address": "10.148.27.31"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-68503b5d",
                "private_ip_address": "10.148.25.201"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-6a503b5f",
                "private_ip_address": "10.148.25.200"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-6e503b5b",
                "private_ip_address": "10.148.25.199"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-7a503b4f",
                "private_ip_address": "10.148.29.110"
            }
        ]
    },
    "w-login-anosrep-org-0601": {
        "dns_name": "w-login-anosrep-org-0601-1731291587.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-60503b55",
                "private_ip_address": "10.148.27.32"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-62503b57",
                "private_ip_address": "10.148.27.33"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-64503b51",
                "private_ip_address": "10.148.29.109"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-66503b53",
                "private_ip_address": "10.148.27.31"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-68503b5d",
                "private_ip_address": "10.148.25.201"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-6a503b5f",
                "private_ip_address": "10.148.25.200"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-6e503b5b",
                "private_ip_address": "10.148.25.199"
            },
            {
                "Name": "identity-dev-stage-webhead-0601",
                "id": "i-7a503b4f",
                "private_ip_address": "10.148.29.110"
            }
        ]
    }
}
instance_ip_list
"10.148.27.31 10.148.27.58 10.148.25.199 10.148.29.40 10.148.27.115 10.148.25.48 10.148.29.109 10.148.27.32 10.148.27.237 10.148.29.146 10.148.27.92 10.148.25.200 10.148.27.166 10.148.27.234 10.148.29.83 10.148.25.143 10.148.25.68 10.148.26.218 10.148.25.150 10.148.25.201 10.148.29.119 10.148.29.160 10.148.27.33 10.148.29.110"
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