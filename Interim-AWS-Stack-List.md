This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0325 : Production bigtent
* bt-login-anosrep-org-0326-1243940736.us-west-2.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small
 * admin : root@54.244.8.9
 * members : 10.148.37.8 10.148.35.76 10.148.33.156
* bt-login-persona-org-0325-687039990.us-east-1.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small
 * admin : root@54.236.109.242
 * members : 10.148.35.60 10.148.33.123 10.148.37.36
# Stack 0326 : Staging bigtent
* bt-login-anosrep-org-0326-1243940736.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small

# Stack 0407 : Staging bigtent, webhead, keysign, dbwrite. Gene builds dbread
* w-anosrep-org-0407-73286410.us-west-2.elb.amazonaws.com
 * login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.91
* w-login-anosrep-org-0407-116982433.us-west-2.elb.amazonaws.com
 * static.login.anosrep.org
 * verifier.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.91
* diresworb-org-0407-1177889403.us-west-2.elb.amazonaws.com
 * diresworb.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.91
* internal-keysign-0407-1093224171.us-west-2.elb.amazonaws.com
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.29.254
* internal-dbwrite-0407-1482499868.us-west-2.elb.amazonaws.com
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.27.138
* bt-login-anosrep-org-0407-1507247837.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.8
* ssh : root@54.244.13.235