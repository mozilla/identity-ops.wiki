This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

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

# Stack 0412 : Production bigtent running browserid-bigtent-0.2013.01.17-17.el6_114414.x86_64.rpm
