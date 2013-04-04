This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

# Stack 0325 : Production bigtent
* bt-login-anosrep-org-0326-1243940736.us-west-2.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small
* bt-login-persona-org-0325-687039990.us-east-1.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small

# Stack 0326 : Staging bigtent
* bt-login-anosrep-org-0326-1243940736.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small

# Stack 0404 : Staging bigtent, webhead, keysign. Gene builds dbwrite
* w-anosrep-org-0404-2113071580.us-west-2.elb.amazonaws.com
 * login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
 * example instance : 10.148.29.196
* w-login-anosrep-org-0404-2127218791.us-west-2.elb.amazonaws.com
 * static.login.anosrep.org
 * verifier.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
* internal-keysign-0404-89689605.us-west-2.elb.amazonaws.com
 * none
 * desired_capacity : 2
 * instance type : m1.small
 * example instance : 10.148.29.143
* bt-login-anosrep-org-0404-83502612.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small
* ssh : root@54.244.13.235