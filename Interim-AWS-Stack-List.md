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


# Stack 0409 : Staging full stack
* w-anosrep-org-0409-665401344.us-west-2.elb.amazonaws.com
 * login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.185
* w-login-anosrep-org-0409-435976110.us-west-2.elb.amazonaws.com
 * static.login.anosrep.org
 * verifier.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.185
* diresworb-org-0409-1884788485.us-west-2.elb.amazonaws.com
 * diresworb.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.185
* keysign
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.27.98
* dbwrite
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.25.181 10.148.29.150
* bt-login-anosrep-org-0409-233098278.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.7
* internal-dbread-univ-1694419517.us-west-2.elb.amazonaws.com
 * desired_capacity : 3
 * instance type : m1.large
 * example instance : 10.148.29.40
* 10.148.27.92
 * DB Master
 * desired_capacity : 1
 * instance type : m1.large
 * example instance : 10.148.27.92
* ssh : root@50.112.184.50

# Stack 0418 : Staging stack for load testing with detailed cloudwatch monitoring and new AMIs
```
instances
{
    "i-6c12005e": {
        "Name": "identity-dev-stage-db-univ",
        "private_ip_address": "10.148.27.92"
    },
    "i-83668bb6": {
        "Name": "identity-dev-stage-dbwrite-0418",
        "private_ip_address": "10.148.29.132"
    },
    "i-87668bb2": {
        "Name": "identity-dev-stage-keysign-0418",
        "private_ip_address": "10.148.25.61"
    },
    "i-89668bbc": {
        "Name": "identity-dev-stage-dbwrite-0418",
        "private_ip_address": "10.148.25.203"
    },
    "i-8f668bba": {
        "Name": "identity-dev-stage-dbwrite-0418",
        "private_ip_address": "10.148.27.157"
    },
    "i-91668ba4": {
        "Name": "identity-dev-stage-proxy-0418",
        "private_ip_address": "10.148.27.31"
    },
    "i-93668ba6": {
        "Name": "identity-dev-stage-bigtent-0418",
        "private_ip_address": "10.148.29.160"
    },
    "i-95668ba0": {
        "Name": "identity-dev-stage-proxy-0418",
        "private_ip_address": "10.148.29.87"
    },
    "i-96405da4": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.25.68"
    },
    "i-99668bac": {
        "Name": "identity-dev-stage-admin-0418",
        "private_ip_address": "10.148.24.183"
    },
    "i-9b668bae": {
        "Name": "identity-dev-stage-keysign-0418",
        "private_ip_address": "10.148.29.115"
    },
    "i-9d668ba8": {
        "Name": "identity-dev-stage-bigtent-0418",
        "private_ip_address": "10.148.27.215"
    },
    "i-9f668baa": {
        "Name": "identity-dev-stage-bigtent-0418",
        "private_ip_address": "10.148.25.249"
    },
    "i-a1668b94": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.25.71"
    },
    "i-a5668b90": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.25.72"
    },
    "i-a7668b92": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.25.73"
    },
    "i-b3668b86": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.27.172"
    },
    "i-b5668b80": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.29.68"
    },
    "i-b7668b82": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.29.67"
    },
    "i-bd668b88": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.27.170"
    },
    "i-bf668b8a": {
        "Name": "identity-dev-stage-webhead-0418",
        "private_ip_address": "10.148.27.171"
    },
    "i-e0415cd2": {
        "Name": "identity-dev-stage-dbread-univ",
        "private_ip_address": "10.148.29.40"
    }
}
bastion_ip
"50.112.186.5"
load balancers
{
    "bt-login-anosrep-org-0418": {
        "dns_name": "bt-login-anosrep-org-0418-283670719.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-bigtent-0418",
                "id": "i-93668ba6",
                "private_ip_address": "10.148.29.160"
            },
            {
                "Name": "identity-dev-stage-bigtent-0418",
                "id": "i-9d668ba8",
                "private_ip_address": "10.148.27.215"
            },
            {
                "Name": "identity-dev-stage-bigtent-0418",
                "id": "i-9f668baa",
                "private_ip_address": "10.148.25.249"
            }
        ]
    },
    "dbwrite-0418": {
        "dns_name": "internal-dbwrite-0418-1553154004.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-dbwrite-0418",
                "id": "i-83668bb6",
                "private_ip_address": "10.148.29.132"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0418",
                "id": "i-89668bbc",
                "private_ip_address": "10.148.25.203"
            },
            {
                "Name": "identity-dev-stage-dbwrite-0418",
                "id": "i-8f668bba",
                "private_ip_address": "10.148.27.157"
            }
        ]
    },
    "diresworb-org-0418": {
        "dns_name": "diresworb-org-0418-439193310.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a1668b94",
                "private_ip_address": "10.148.25.71"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a5668b90",
                "private_ip_address": "10.148.25.72"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a7668b92",
                "private_ip_address": "10.148.25.73"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b3668b86",
                "private_ip_address": "10.148.27.172"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b5668b80",
                "private_ip_address": "10.148.29.68"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b7668b82",
                "private_ip_address": "10.148.29.67"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-bd668b88",
                "private_ip_address": "10.148.27.170"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-bf668b8a",
                "private_ip_address": "10.148.27.171"
            }
        ]
    },
    "keysign-0418": {
        "dns_name": "internal-keysign-0418-691436727.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-keysign-0418",
                "id": "i-87668bb2",
                "private_ip_address": "10.148.25.61"
            },
            {
                "Name": "identity-dev-stage-keysign-0418",
                "id": "i-9b668bae",
                "private_ip_address": "10.148.29.115"
            }
        ]
    },
    "proxy-0418": {
        "dns_name": "internal-proxy-0418-52775157.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-proxy-0418",
                "id": "i-95668ba0",
                "private_ip_address": "10.148.29.87"
            },
            {
                "Name": "identity-dev-stage-proxy-0418",
                "id": "i-91668ba4",
                "private_ip_address": "10.148.27.31"
            }
        ]
    },
    "w-anosrep-org-0418": {
        "dns_name": "w-anosrep-org-0418-2083956638.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a1668b94",
                "private_ip_address": "10.148.25.71"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a5668b90",
                "private_ip_address": "10.148.25.72"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a7668b92",
                "private_ip_address": "10.148.25.73"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b3668b86",
                "private_ip_address": "10.148.27.172"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b5668b80",
                "private_ip_address": "10.148.29.68"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b7668b82",
                "private_ip_address": "10.148.29.67"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-bd668b88",
                "private_ip_address": "10.148.27.170"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-bf668b8a",
                "private_ip_address": "10.148.27.171"
            }
        ]
    },
    "w-login-anosrep-org-0418": {
        "dns_name": "w-login-anosrep-org-0418-787540917.us-west-2.elb.amazonaws.com",
        "instances": [
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a1668b94",
                "private_ip_address": "10.148.25.71"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a5668b90",
                "private_ip_address": "10.148.25.72"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-a7668b92",
                "private_ip_address": "10.148.25.73"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b3668b86",
                "private_ip_address": "10.148.27.172"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b5668b80",
                "private_ip_address": "10.148.29.68"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-b7668b82",
                "private_ip_address": "10.148.29.67"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-bd668b88",
                "private_ip_address": "10.148.27.170"
            },
            {
                "Name": "identity-dev-stage-webhead-0418",
                "id": "i-bf668b8a",
                "private_ip_address": "10.148.27.171"
            }
        ]
    }
}
instance_ip_list
"10.148.27.215 10.148.29.40 10.148.29.115 10.148.29.160 10.148.29.67 10.148.25.203 10.148.25.72 10.148.25.61 10.148.27.172 10.148.25.249 10.148.25.71 10.148.27.92 10.148.27.157 10.148.27.31 10.148.27.171 10.148.29.68 10.148.25.68 10.148.29.87 10.148.24.183 10.148.29.132 10.148.27.170 10.148.25.73"
```