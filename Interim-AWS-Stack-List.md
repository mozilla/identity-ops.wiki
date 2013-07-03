This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Bastion hosts
* staging : root@admin.identity.us-west-2.stage.mozaws.net
* prod : root@admin.identity.us-west-2.prod.mozaws.net
* prod : root@admin.identity.us-east-1.prod.mozaws.net

# Monitoring
## Performance
* stage and prod : http://perf.identity.us-west-2.prod.mozaws.net/

## Availability
* prod : http://monitor.identity.us-west-2.prod.mozaws.net/
* prod : http://monitor.identity.us-east-1.prod.mozaws.net/
* stage : http://monitor.identity.us-west-2.stage.mozaws.net/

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

# Stack 0629 : Staging
## browserid-server train-2013.06.19 : identity-bridge-gmail 0.9.0 : bigtent train-2013.05.29
```
instances
{
    "i-00f3f435": {
        "Name": "identity-dev-stage-bridge-gmail-0629",
        "private_ip_address": "10.148.25.231"
    },
    "i-02f3f437": {
        "Name": "identity-dev-stage-dbwrite-0629",
        "private_ip_address": "10.148.29.195"
    },
    "i-04f3f431": {
        "Name": "identity-dev-stage-bigtent-0629",
        "private_ip_address": "10.148.25.212"
    },
    "i-08f3f43d": {
        "Name": "identity-dev-stage-keysign-0629",
        "private_ip_address": "10.148.29.52"
    },
    "i-0af3f43f": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.29.73"
    },
    "i-0cf3f439": {
        "Name": "identity-dev-stage-dbwrite-0629",
        "private_ip_address": "10.148.27.25"
    },
    "i-0ef3f43b": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.29.72"
    },
    "i-18f3f42d": {
        "Name": "identity-dev-stage-bigtent-0629",
        "private_ip_address": "10.148.29.169"
    },
    "i-1af3f42f": {
        "Name": "identity-dev-stage-bigtent-0629",
        "private_ip_address": "10.148.27.130"
    },
    "i-5f8a616a": {
        "Name": "identity-dev-stage-monitor-univ",
        "private_ip_address": "10.148.25.150"
    },
    "i-64f3f451": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.25.191"
    },
    "i-6af3f45f": {
        "Name": "identity-dev-stage-proxy-0629",
        "private_ip_address": "10.148.27.196"
    },
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-6cf3f459": {
        "Name": "identity-dev-stage-proxy-0629",
        "private_ip_address": "10.148.29.136"
    },
    "i-72f3f447": {
        "Name": "identity-dev-stage-keysign-0629",
        "private_ip_address": "10.148.25.93"
    },
    "i-74f3f441": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.29.74"
    },
    "i-76f3f443": {
        "Name": "identity-dev-stage-dbwrite-0629",
        "private_ip_address": "10.148.25.149"
    },
    "i-78f3f44d": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.27.101"
    },
    "i-7af3f44f": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.25.192"
    },
    "i-7cf3f449": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.27.100"
    },
    "i-7ef3f44b": {
        "Name": "identity-dev-stage-webhead-0629",
        "private_ip_address": "10.148.27.102"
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
load balancers
{
    "bt-login-anosrep-org-0629": {
        "dns_name": "bt-login-anosrep-org-0629-801533583.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0629",
                "id": "i-04f3f431",
                "private_ip_address": "10.148.25.212"
            },
            {
                "Name": "identity-dev-stage-bigtent-0629",
                "id": "i-18f3f42d",
                "private_ip_address": "10.148.29.169"
            },
            {
                "Name": "identity-dev-stage-bigtent-0629",
                "id": "i-1af3f42f",
                "private_ip_address": "10.148.27.130"
            }
        ]
    },
    "dbwrite-0629": {
        "dns_name": "internal-dbwrite-0629-645861023.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0629",
                "id": "i-02f3f437",
                "private_ip_address": "10.148.29.195"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0629",
                "id": "i-0cf3f439",
                "private_ip_address": "10.148.27.25"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0629",
                "id": "i-76f3f443",
                "private_ip_address": "10.148.25.149"
            }
        ]
    },
    "diresworb-org-0629": {
        "dns_name": "diresworb-org-0629-66339791.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-78f3f44d",
                "private_ip_address": "10.148.27.101"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7cf3f449",
                "private_ip_address": "10.148.27.100"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-0af3f43f",
                "private_ip_address": "10.148.29.73"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-0ef3f43b",
                "private_ip_address": "10.148.29.72"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-64f3f451",
                "private_ip_address": "10.148.25.191"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-74f3f441",
                "private_ip_address": "10.148.29.74"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7af3f44f",
                "private_ip_address": "10.148.25.192"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7ef3f44b",
                "private_ip_address": "10.148.27.102"
            }
        ]
    },
    "google-login-anosrep-org-0629": {
        "dns_name": "google-login-anosrep-org-0629-1516970578.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bridge-gmail-0629",
                "id": "i-00f3f435",
                "private_ip_address": "10.148.25.231"
            }
        ]
    },
    "keysign-0629": {
        "dns_name": "internal-keysign-0629-1541187879.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0629",
                "id": "i-72f3f447",
                "private_ip_address": "10.148.25.93"
            },
            {
                "Name": "identity-dev-stage-keysign-0629",
                "id": "i-08f3f43d",
                "private_ip_address": "10.148.29.52"
            }
        ]
    },
    "proxy-0629": {
        "dns_name": "internal-proxy-0629-1194851886.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0629",
                "id": "i-6af3f45f",
                "private_ip_address": "10.148.27.196"
            },
            {
                "Name": "identity-dev-stage-proxy-0629",
                "id": "i-6cf3f459",
                "private_ip_address": "10.148.29.136"
            }
        ]
    },
    "w-anosrep-org-0629": {
        "dns_name": "w-anosrep-org-0629-189020440.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-0af3f43f",
                "private_ip_address": "10.148.29.73"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-0ef3f43b",
                "private_ip_address": "10.148.29.72"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-64f3f451",
                "private_ip_address": "10.148.25.191"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-74f3f441",
                "private_ip_address": "10.148.29.74"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7af3f44f",
                "private_ip_address": "10.148.25.192"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7ef3f44b",
                "private_ip_address": "10.148.27.102"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-78f3f44d",
                "private_ip_address": "10.148.27.101"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7cf3f449",
                "private_ip_address": "10.148.27.100"
            }
        ]
    },
    "w-login-anosrep-org-0629": {
        "dns_name": "w-login-anosrep-org-0629-360539061.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-78f3f44d",
                "private_ip_address": "10.148.27.101"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7cf3f449",
                "private_ip_address": "10.148.27.100"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-0ef3f43b",
                "private_ip_address": "10.148.29.72"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-64f3f451",
                "private_ip_address": "10.148.25.191"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-0af3f43f",
                "private_ip_address": "10.148.29.73"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-74f3f441",
                "private_ip_address": "10.148.29.74"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7af3f44f",
                "private_ip_address": "10.148.25.192"
            },
            {
                "Name": "identity-dev-stage-webhead-0629",
                "id": "i-7ef3f44b",
                "private_ip_address": "10.148.27.102"
            }
        ]
    }
}
instance_ip_list
"10.148.29.40 10.148.27.102 10.148.25.231 10.148.29.195 10.148.29.52 10.148.27.130 10.148.27.100 10.148.27.92 10.148.25.93 10.148.25.212 10.148.29.136 10.148.29.73 10.148.27.101 10.148.25.192 10.148.27.196 10.148.25.68 10.148.29.74 10.148.29.72 10.148.26.242 10.148.25.150 10.148.25.149 10.148.27.25 10.148.25.191 10.148.29.169"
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