This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Bastion hosts
* staging : root@54.218.99.112
* prod : root@admin.identity.us-west-2.prod.mozaws.net

# Stack 0618 : Stage : train-2013.06.05-2 and bigtent-train-2013.05.29
```
instances
{
    "i-00735235": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.29.39"
    },
    "i-02735237": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.29.41"
    },
    "i-06735233": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.29.38"
    },
    "i-0a73523f": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.27.169"
    },
    "i-0e73523b": {
        "Name": "identity-dev-stage-proxy-0618",
        "private_ip_address": "10.148.25.144"
    },
    "i-16735223": {
        "Name": "identity-dev-stage-dbwrite-0618",
        "private_ip_address": "10.148.25.179"
    },
    "i-1a73522f": {
        "Name": "identity-dev-stage-proxy-0618",
        "private_ip_address": "10.148.29.84"
    },
    "i-22735217": {
        "Name": "identity-dev-stage-dbwrite-0618",
        "private_ip_address": "10.148.29.80"
    },
    "i-2a73521f": {
        "Name": "identity-dev-stage-dbwrite-0618",
        "private_ip_address": "10.148.27.129"
    },
    "i-2c735219": {
        "Name": "identity-dev-stage-admin-0618",
        "private_ip_address": "10.148.26.161"
    },
    "i-54735261": {
        "Name": "identity-dev-stage-graphite-0618",
        "private_ip_address": "10.148.29.241"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-62735257": {
        "Name": "identity-dev-stage-keysign-0618",
        "private_ip_address": "10.148.27.130"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-6c735259": {
        "Name": "identity-dev-stage-bigtent-0618",
        "private_ip_address": "10.148.27.162"
    },
    "i-6e73525b": {
        "Name": "identity-dev-stage-bigtent-0618",
        "private_ip_address": "10.148.25.125"
    },
    "i-70735245": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.25.121"
    },
    "i-72735247": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.25.120"
    },
    "i-74735241": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.27.168"
    },
    "i-76735243": {
        "Name": "identity-dev-stage-keysign-0618",
        "private_ip_address": "10.148.29.63"
    },
    "i-7c735249": {
        "Name": "identity-dev-stage-webhead-0618",
        "private_ip_address": "10.148.25.119"
    },
    "i-7e73524b": {
        "Name": "identity-dev-stage-bigtent-0618",
        "private_ip_address": "10.148.29.188"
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
"54.218.40.121"
load balancers
{
    "bt-login-anosrep-org-0618": {
        "dns_name": "bt-login-anosrep-org-0618-1974558008.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0618",
                "id": "i-6e73525b",
                "private_ip_address": "10.148.25.125"
            },
            {
                "Name": "identity-dev-stage-bigtent-0618",
                "id": "i-7e73524b",
                "private_ip_address": "10.148.29.188"
            },
            {
                "Name": "identity-dev-stage-bigtent-0618",
                "id": "i-6c735259",
                "private_ip_address": "10.148.27.162"
            }
        ]
    },
    "dbwrite-0618": {
        "dns_name": "internal-dbwrite-0618-76958515.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0618",
                "id": "i-2a73521f",
                "private_ip_address": "10.148.27.129"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0618",
                "id": "i-22735217",
                "private_ip_address": "10.148.29.80"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0618",
                "id": "i-16735223",
                "private_ip_address": "10.148.25.179"
            }
        ]
    },
    "diresworb-org-0618": {
        "dns_name": "diresworb-org-0618-1761455823.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-00735235",
                "private_ip_address": "10.148.29.39"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-02735237",
                "private_ip_address": "10.148.29.41"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-06735233",
                "private_ip_address": "10.148.29.38"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-0a73523f",
                "private_ip_address": "10.148.27.169"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-70735245",
                "private_ip_address": "10.148.25.121"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-72735247",
                "private_ip_address": "10.148.25.120"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-74735241",
                "private_ip_address": "10.148.27.168"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-7c735249",
                "private_ip_address": "10.148.25.119"
            }
        ]
    },
    "keysign-0618": {
        "dns_name": "internal-keysign-0618-752467600.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0618",
                "id": "i-62735257",
                "private_ip_address": "10.148.27.130"
            },
            {
                "Name": "identity-dev-stage-keysign-0618",
                "id": "i-76735243",
                "private_ip_address": "10.148.29.63"
            }
        ]
    },
    "proxy-0618": {
        "dns_name": "internal-proxy-0618-1253444481.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0618",
                "id": "i-0e73523b",
                "private_ip_address": "10.148.25.144"
            },
            {
                "Name": "identity-dev-stage-proxy-0618",
                "id": "i-1a73522f",
                "private_ip_address": "10.148.29.84"
            }
        ]
    },
    "w-anosrep-org-0618": {
        "dns_name": "w-anosrep-org-0618-1025472631.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-02735237",
                "private_ip_address": "10.148.29.41"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-00735235",
                "private_ip_address": "10.148.29.39"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-06735233",
                "private_ip_address": "10.148.29.38"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-0a73523f",
                "private_ip_address": "10.148.27.169"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-70735245",
                "private_ip_address": "10.148.25.121"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-72735247",
                "private_ip_address": "10.148.25.120"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-74735241",
                "private_ip_address": "10.148.27.168"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-7c735249",
                "private_ip_address": "10.148.25.119"
            }
        ]
    },
    "w-login-anosrep-org-0618": {
        "dns_name": "w-login-anosrep-org-0618-1622130636.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-00735235",
                "private_ip_address": "10.148.29.39"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-02735237",
                "private_ip_address": "10.148.29.41"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-06735233",
                "private_ip_address": "10.148.29.38"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-0a73523f",
                "private_ip_address": "10.148.27.169"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-70735245",
                "private_ip_address": "10.148.25.121"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-72735247",
                "private_ip_address": "10.148.25.120"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-74735241",
                "private_ip_address": "10.148.27.168"
            },
            {
                "Name": "identity-dev-stage-webhead-0618",
                "id": "i-7c735249",
                "private_ip_address": "10.148.25.119"
            }
        ]
    }
}
instance_ip_list
"10.148.25.125 10.148.27.168 10.148.29.40 10.148.29.41 10.148.29.63 10.148.29.80 10.148.27.129 10.148.29.241 10.148.26.161 10.148.27.130 10.148.25.120 10.148.27.162 10.148.27.92 10.148.25.144 10.148.25.179 10.148.27.169 10.148.25.68 10.148.29.39 10.148.25.119 10.148.25.121 10.148.29.84 10.148.29.188 10.148.29.38 10.148.25.150"
```

# Stack 0621 : Stage : bridge gmail fullstack
```
instances
{
    "i-00ad8135": {
        "Name": "identity-dev-stage-dbwrite-0621",
        "private_ip_address": "10.148.25.232"
    },
    "i-02ad8137": {
        "Name": "identity-dev-stage-proxy-0621",
        "private_ip_address": "10.148.29.159"
    },
    "i-06ad8133": {
        "Name": "identity-dev-stage-bigtent-0621",
        "private_ip_address": "10.148.27.11"
    },
    "i-0cad8139": {
        "Name": "identity-dev-stage-proxy-0621",
        "private_ip_address": "10.148.27.31"
    },
    "i-10ad8125": {
        "Name": "identity-dev-stage-bigtent-0621",
        "private_ip_address": "10.148.29.154"
    },
    "i-14ad8121": {
        "Name": "identity-dev-stage-dbwrite-0621",
        "private_ip_address": "10.148.29.247"
    },
    "i-16ad8123": {
        "Name": "identity-dev-stage-admin-0621",
        "private_ip_address": "10.148.24.39"
    },
    "i-18ad812d": {
        "Name": "identity-dev-stage-dbwrite-0621",
        "private_ip_address": "10.148.27.81"
    },
    "i-1aad812f": {
        "Name": "identity-dev-stage-keysign-0621",
        "private_ip_address": "10.148.29.231"
    },
    "i-22ad8117": {
        "Name": "identity-dev-stage-graphite-0621",
        "private_ip_address": "10.148.27.33"
    },
    "i-24ad8111": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.25.172"
    },
    "i-32ad8107": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.27.51"
    },
    "i-34ad8101": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.29.221"
    },
    "i-36ad8103": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.29.222"
    },
    "i-38ad810d": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.25.171"
    },
    "i-3aad810f": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.25.173"
    },
    "i-3cad8109": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.27.50"
    },
    "i-3ead810b": {
        "Name": "identity-dev-stage-webhead-0621",
        "private_ip_address": "10.148.27.49"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-70ad8145": {
        "Name": "identity-dev-stage-bridge-gmail-0621",
        "private_ip_address": "10.148.25.187"
    },
    "i-72ad8147": {
        "Name": "identity-dev-stage-keysign-0621",
        "private_ip_address": "10.148.25.69"
    },
    "i-76ad8143": {
        "Name": "identity-dev-stage-bigtent-0621",
        "private_ip_address": "10.148.25.178"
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
"54.218.42.212"
load balancers
{
    "bt-login-anosrep-org-0621": {
        "dns_name": "bt-login-anosrep-org-0621-1500106156.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0621",
                "id": "i-06ad8133",
                "private_ip_address": "10.148.27.11"
            },
            {
                "Name": "identity-dev-stage-bigtent-0621",
                "id": "i-10ad8125",
                "private_ip_address": "10.148.29.154"
            },
            {
                "Name": "identity-dev-stage-bigtent-0621",
                "id": "i-76ad8143",
                "private_ip_address": "10.148.25.178"
            }
        ]
    },
    "dbwrite-0621": {
        "dns_name": "internal-dbwrite-0621-1083017223.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0621",
                "id": "i-18ad812d",
                "private_ip_address": "10.148.27.81"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0621",
                "id": "i-14ad8121",
                "private_ip_address": "10.148.29.247"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0621",
                "id": "i-00ad8135",
                "private_ip_address": "10.148.25.232"
            }
        ]
    },
    "diresworb-org-0621": {
        "dns_name": "diresworb-org-0621-6553548.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-32ad8107",
                "private_ip_address": "10.148.27.51"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-24ad8111",
                "private_ip_address": "10.148.25.172"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-34ad8101",
                "private_ip_address": "10.148.29.221"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-36ad8103",
                "private_ip_address": "10.148.29.222"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3aad810f",
                "private_ip_address": "10.148.25.173"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3cad8109",
                "private_ip_address": "10.148.27.50"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3ead810b",
                "private_ip_address": "10.148.27.49"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-38ad810d",
                "private_ip_address": "10.148.25.171"
            }
        ]
    },
    "google-login-anosrep-org-0621": {
        "dns_name": "google-login-anosrep-org-0621-117370003.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0621",
                "id": "i-70ad8145",
                "private_ip_address": "10.148.25.187"
            }
        ]
    },
    "keysign-0621": {
        "dns_name": "internal-keysign-0621-676811838.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0621",
                "id": "i-1aad812f",
                "private_ip_address": "10.148.29.231"
            },
            {
                "Name": "identity-dev-stage-keysign-0621",
                "id": "i-72ad8147",
                "private_ip_address": "10.148.25.69"
            }
        ]
    },
    "proxy-0621": {
        "dns_name": "internal-proxy-0621-512796115.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0621",
                "id": "i-02ad8137",
                "private_ip_address": "10.148.29.159"
            },
            {
                "Name": "identity-dev-stage-proxy-0621",
                "id": "i-0cad8139",
                "private_ip_address": "10.148.27.31"
            }
        ]
    },
    "w-anosrep-org-0621": {
        "dns_name": "w-anosrep-org-0621-1690335439.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-24ad8111",
                "private_ip_address": "10.148.25.172"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-32ad8107",
                "private_ip_address": "10.148.27.51"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-34ad8101",
                "private_ip_address": "10.148.29.221"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-36ad8103",
                "private_ip_address": "10.148.29.222"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3aad810f",
                "private_ip_address": "10.148.25.173"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3cad8109",
                "private_ip_address": "10.148.27.50"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3ead810b",
                "private_ip_address": "10.148.27.49"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-38ad810d",
                "private_ip_address": "10.148.25.171"
            }
        ]
    },
    "w-login-anosrep-org-0621": {
        "dns_name": "w-login-anosrep-org-0621-1003530853.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-32ad8107",
                "private_ip_address": "10.148.27.51"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-24ad8111",
                "private_ip_address": "10.148.25.172"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-34ad8101",
                "private_ip_address": "10.148.29.221"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-36ad8103",
                "private_ip_address": "10.148.29.222"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3aad810f",
                "private_ip_address": "10.148.25.173"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3cad8109",
                "private_ip_address": "10.148.27.50"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-3ead810b",
                "private_ip_address": "10.148.27.49"
            },
            {
                "Name": "identity-dev-stage-webhead-0621",
                "id": "i-38ad810d",
                "private_ip_address": "10.148.25.171"
            }
        ]
    }
}
instance_ip_list
"10.148.29.159 10.148.25.69 10.148.29.40 10.148.25.171 10.148.27.31 10.148.27.49 10.148.25.178 10.148.29.222 10.148.27.33 10.148.29.154 10.148.25.232 10.148.29.231 10.148.27.81 10.148.27.92 10.148.25.173 10.148.29.221 10.148.25.68 10.148.25.187 10.148.25.150 10.148.27.11 10.148.27.51 10.148.24.39 10.148.27.50 10.148.29.247 10.148.25.172"
```

# Stack 0620 : Stage : bridge gmail ministack
```
instances
{
    "i-40ceef75": {
        "Name": "identity-dev-stage-graphite-0620",
        "private_ip_address": "10.148.29.189"
    },
    "i-42ceef77": {
        "Name": "identity-dev-stage-keysign-0620",
        "private_ip_address": "10.148.29.229"
    },
    "i-46ceef73": {
        "Name": "identity-dev-stage-admin-0620",
        "private_ip_address": "10.148.28.195"
    },
    "i-4aceef7f": {
        "Name": "identity-dev-stage-dbwrite-0620",
        "private_ip_address": "10.148.29.253"
    },
    "i-58ceef6d": {
        "Name": "identity-dev-stage-webhead-0620",
        "private_ip_address": "10.148.25.183"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-b2ceef87": {
        "Name": "identity-dev-stage-bigtent-0620",
        "private_ip_address": "10.148.25.88"
    },
    "i-baceef8f": {
        "Name": "identity-dev-stage-bridge-gmail-0620",
        "private_ip_address": "10.148.29.103"
    },
    "i-bcceef89": {
        "Name": "identity-dev-stage-proxy-0620",
        "private_ip_address": "10.148.29.58"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"54.218.28.35"
load balancers
{
    "bt-login-anosrep-org-0620": {
        "dns_name": "bt-login-anosrep-org-0620-288924922.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0620",
                "id": "i-b2ceef87",
                "private_ip_address": "10.148.25.88"
            }
        ]
    },
    "dbwrite-0620": {
        "dns_name": "internal-dbwrite-0620-1582350958.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0620",
                "id": "i-4aceef7f",
                "private_ip_address": "10.148.29.253"
            }
        ]
    },
    "diresworb-org-0620": {
        "dns_name": "diresworb-org-0620-1074487939.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0620",
                "id": "i-58ceef6d",
                "private_ip_address": "10.148.25.183"
            }
        ]
    },
    "google-login-anosrep-org-0620": {
        "dns_name": "google-login-anosrep-org-0620-410583610.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0620",
                "id": "i-baceef8f",
                "private_ip_address": "10.148.29.103"
            }
        ]
    },
    "keysign-0620": {
        "dns_name": "internal-keysign-0620-1772429014.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0620",
                "id": "i-42ceef77",
                "private_ip_address": "10.148.29.229"
            }
        ]
    },
    "proxy-0620": {
        "dns_name": "internal-proxy-0620-1136291502.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0620",
                "id": "i-bcceef89",
                "private_ip_address": "10.148.29.58"
            }
        ]
    },
    "w-anosrep-org-0620": {
        "dns_name": "w-anosrep-org-0620-812570572.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0620",
                "id": "i-58ceef6d",
                "private_ip_address": "10.148.25.183"
            }
        ]
    },
    "w-login-anosrep-org-0620": {
        "dns_name": "w-login-anosrep-org-0620-1143628450.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0620",
                "id": "i-58ceef6d",
                "private_ip_address": "10.148.25.183"
            }
        ]
    }
}
instance_ip_list
"10.148.25.150 10.148.28.195 10.148.29.253 10.148.29.40 10.148.25.68 10.148.29.58 10.148.25.183 10.148.29.189 10.148.25.88 10.148.29.103 10.148.27.92 10.148.29.229"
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

# Stack 0622 : Staging : bridge-gmail full stack
```
instances
{
    "i-00351d35": {
        "Name": "identity-dev-stage-proxy-0622",
        "private_ip_address": "10.148.27.37"
    },
    "i-02351d37": {
        "Name": "identity-dev-stage-admin-0622",
        "private_ip_address": "10.148.26.158"
    },
    "i-04351d31": {
        "Name": "identity-dev-stage-graphite-0622",
        "private_ip_address": "10.148.25.40"
    },
    "i-06351d33": {
        "Name": "identity-dev-stage-proxy-0622",
        "private_ip_address": "10.148.29.20"
    },
    "i-10351d25": {
        "Name": "identity-dev-stage-bigtent-0622",
        "private_ip_address": "10.148.29.104"
    },
    "i-12351d27": {
        "Name": "identity-dev-stage-keysign-0622",
        "private_ip_address": "10.148.29.139"
    },
    "i-14351d21": {
        "Name": "identity-dev-stage-dbwrite-0622",
        "private_ip_address": "10.148.25.228"
    },
    "i-18351d2d": {
        "Name": "identity-dev-stage-bigtent-0622",
        "private_ip_address": "10.148.27.144"
    },
    "i-1a351d2f": {
        "Name": "identity-dev-stage-bigtent-0622",
        "private_ip_address": "10.148.25.71"
    },
    "i-1e351d2b": {
        "Name": "identity-dev-stage-keysign-0622",
        "private_ip_address": "10.148.25.173"
    },
    "i-20351d15": {
        "Name": "identity-dev-stage-dbwrite-0622",
        "private_ip_address": "10.148.29.9"
    },
    "i-22351d17": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.25.252"
    },
    "i-24351d11": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.27.132"
    },
    "i-26351d13": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.27.131"
    },
    "i-28351d1d": {
        "Name": "identity-dev-stage-dbwrite-0622",
        "private_ip_address": "10.148.27.135"
    },
    "i-2a351d1f": {
        "Name": "identity-dev-stage-bridge-gmail-0622",
        "private_ip_address": "10.148.27.124"
    },
    "i-2c351d19": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.25.254"
    },
    "i-2e351d1b": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.25.253"
    },
    "i-38351d0d": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.29.250"
    },
    "i-3a351d0f": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.29.251"
    },
    "i-3e351d0b": {
        "Name": "identity-dev-stage-webhead-0622",
        "private_ip_address": "10.148.29.252"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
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
"54.218.63.119"
load balancers
{
    "bt-login-anosrep-org-0622": {
        "dns_name": "bt-login-anosrep-org-0622-1812624515.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0622",
                "id": "i-10351d25",
                "private_ip_address": "10.148.29.104"
            },
            {
                "Name": "identity-dev-stage-bigtent-0622",
                "id": "i-18351d2d",
                "private_ip_address": "10.148.27.144"
            },
            {
                "Name": "identity-dev-stage-bigtent-0622",
                "id": "i-1a351d2f",
                "private_ip_address": "10.148.25.71"
            }
        ]
    },
    "dbwrite-0622": {
        "dns_name": "internal-dbwrite-0622-1216100273.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0622",
                "id": "i-20351d15",
                "private_ip_address": "10.148.29.9"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0622",
                "id": "i-14351d21",
                "private_ip_address": "10.148.25.228"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0622",
                "id": "i-28351d1d",
                "private_ip_address": "10.148.27.135"
            }
        ]
    },
    "diresworb-org-0622": {
        "dns_name": "diresworb-org-0622-2004321171.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-24351d11",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-26351d13",
                "private_ip_address": "10.148.27.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-2e351d1b",
                "private_ip_address": "10.148.25.253"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-38351d0d",
                "private_ip_address": "10.148.29.250"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-3a351d0f",
                "private_ip_address": "10.148.29.251"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-22351d17",
                "private_ip_address": "10.148.25.252"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-2c351d19",
                "private_ip_address": "10.148.25.254"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-3e351d0b",
                "private_ip_address": "10.148.29.252"
            }
        ]
    },
    "google-login-anosrep-org-0622": {
        "dns_name": "google-login-anosrep-org-0622-1721223913.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0622",
                "id": "i-2a351d1f",
                "private_ip_address": "10.148.27.124"
            }
        ]
    },
    "keysign-0622": {
        "dns_name": "internal-keysign-0622-1963837098.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0622",
                "id": "i-1e351d2b",
                "private_ip_address": "10.148.25.173"
            },
            {
                "Name": "identity-dev-stage-keysign-0622",
                "id": "i-12351d27",
                "private_ip_address": "10.148.29.139"
            }
        ]
    },
    "proxy-0622": {
        "dns_name": "internal-proxy-0622-1341814998.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0622",
                "id": "i-06351d33",
                "private_ip_address": "10.148.29.20"
            },
            {
                "Name": "identity-dev-stage-proxy-0622",
                "id": "i-00351d35",
                "private_ip_address": "10.148.27.37"
            }
        ]
    },
    "w-anosrep-org-0622": {
        "dns_name": "w-anosrep-org-0622-558558270.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-22351d17",
                "private_ip_address": "10.148.25.252"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-2c351d19",
                "private_ip_address": "10.148.25.254"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-3e351d0b",
                "private_ip_address": "10.148.29.252"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-24351d11",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-26351d13",
                "private_ip_address": "10.148.27.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-2e351d1b",
                "private_ip_address": "10.148.25.253"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-38351d0d",
                "private_ip_address": "10.148.29.250"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-3a351d0f",
                "private_ip_address": "10.148.29.251"
            }
        ]
    },
    "w-login-anosrep-org-0622": {
        "dns_name": "w-login-anosrep-org-0622-1884638056.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-24351d11",
                "private_ip_address": "10.148.27.132"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-26351d13",
                "private_ip_address": "10.148.27.131"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-2e351d1b",
                "private_ip_address": "10.148.25.253"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-38351d0d",
                "private_ip_address": "10.148.29.250"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-3a351d0f",
                "private_ip_address": "10.148.29.251"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-2c351d19",
                "private_ip_address": "10.148.25.254"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-22351d17",
                "private_ip_address": "10.148.25.252"
            },
            {
                "Name": "identity-dev-stage-webhead-0622",
                "id": "i-3e351d0b",
                "private_ip_address": "10.148.29.252"
            }
        ]
    }
}
instance_ip_list
"10.148.27.135 10.148.29.40 10.148.25.173 10.148.25.254 10.148.27.144 10.148.29.104 10.148.25.252 10.148.29.252 10.148.25.68 10.148.25.228 10.148.27.92 10.148.27.132 10.148.29.139 10.148.27.124 10.148.29.9 10.148.27.131 10.148.25.253 10.148.25.40 10.148.26.158 10.148.29.251 10.148.29.20 10.148.25.150 10.148.25.71 10.148.29.250 10.148.27.37"
```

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

# Stack 0628 : Staging : mini stack of train-2013.06.19-2 for building amis
```
instances
{
    "i-44c5c271": {
        "Name": "identity-dev-stage-dbwrite-0628",
        "private_ip_address": "10.148.27.46"
    },
    "i-58c5c26d": {
        "Name": "identity-dev-stage-proxy-0628",
        "private_ip_address": "10.148.29.91"
    },
    "i-5ac5c26f": {
        "Name": "identity-dev-stage-keysign-0628",
        "private_ip_address": "10.148.29.215"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-60c5c255": {
        "Name": "identity-dev-stage-bridge-gmail-0628",
        "private_ip_address": "10.148.27.119"
    },
    "i-6ac5c25f": {
        "Name": "identity-dev-stage-webhead-0628",
        "private_ip_address": "10.148.25.214"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-6cc5c259": {
        "Name": "identity-dev-stage-bigtent-0628",
        "private_ip_address": "10.148.27.249"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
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
bastion_ip
"54.218.99.112"
load balancers
{
    "bt-login-anosrep-org-0628": {
        "dns_name": "bt-login-anosrep-org-0628-1080141682.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0628",
                "id": "i-6cc5c259",
                "private_ip_address": "10.148.27.249"
            }
        ]
    },
    "dbwrite-0628": {
        "dns_name": "internal-dbwrite-0628-1889371600.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0628",
                "id": "i-44c5c271",
                "private_ip_address": "10.148.27.46"
            }
        ]
    },
    "diresworb-org-0628": {
        "dns_name": "diresworb-org-0628-1297391884.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0628",
                "id": "i-6ac5c25f",
                "private_ip_address": "10.148.25.214"
            }
        ]
    },
    "google-login-anosrep-org-0628": {
        "dns_name": "google-login-anosrep-org-0628-1877708538.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0628",
                "id": "i-60c5c255",
                "private_ip_address": "10.148.27.119"
            }
        ]
    },
    "keysign-0628": {
        "dns_name": "internal-keysign-0628-1884565538.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0628",
                "id": "i-5ac5c26f",
                "private_ip_address": "10.148.29.215"
            }
        ]
    },
    "proxy-0628": {
        "dns_name": "internal-proxy-0628-553250663.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0628",
                "id": "i-58c5c26d",
                "private_ip_address": "10.148.29.91"
            }
        ]
    },
    "w-anosrep-org-0628": {
        "dns_name": "w-anosrep-org-0628-1390553711.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0628",
                "id": "i-6ac5c25f",
                "private_ip_address": "10.148.25.214"
            }
        ]
    },
    "w-login-anosrep-org-0628": {
        "dns_name": "w-login-anosrep-org-0628-822601873.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0628",
                "id": "i-6ac5c25f",
                "private_ip_address": "10.148.25.214"
            }
        ]
    }
}
instance_ip_list
"10.148.29.215 10.148.26.242 10.148.27.249 10.148.29.91 10.148.29.40 10.148.25.68 10.148.27.119 10.148.27.46 10.148.25.150 10.148.27.92 10.148.25.214"
```