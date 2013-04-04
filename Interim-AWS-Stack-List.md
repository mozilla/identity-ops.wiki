This page lists existing stacks in AWS and their ELB names. This is an interim workaround until we have Route53 autonaming setup.

Stack 0325 : Production bigtent
* bt-login-anosrep-org-0326-1243940736.us-west-2.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small
* bt-login-persona-org-0325-687039990.us-east-1.elb.amazonaws.com
 * yahoo.login.persona.org
 * desired_capacity : 3
 * instance type : m1.small

Stack 0326 : Staging bigtent
* bt-login-anosrep-org-0326-1243940736.us-west-2.elb.amazonaws.com
 * yahoo.login.anosrep.org
 * desired_capacity : 3
 * instance type : m1.small

Stack 0404 : Staging bigtent, webhead, keysign. Gene builds dbwrite

