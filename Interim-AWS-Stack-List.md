This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0325 : Production bigtent
* bt-login-persona-org-0325-1155850721.us-west-2.elb.amazonaws.com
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

# Stack 0410 : Production bigtent w/ temp email address logging
* bt-login-persona-org-0410-2059723931.us-west-2.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small
 * root@54.236.214.156
* bt-login-persona-org-0410-785858900.us-east-1.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small
* root@50.112.185.39