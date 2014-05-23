* [SSHing into hosts](Access Guide#sshing-into-hosts)
* [Monitoring](Access Guide#monitoring)
* [Determining which stack is live](Access Guide#determining-which-stack-is-live)
* [Determining ELB Load Balancer Information](Access Guide#determining-elb-load-balancer-information)

# SSHing into hosts
## Bastion hosts
Hosts are accessed by first sshing to a [bastion host](http://en.wikipedia.org/wiki/Bastion_host) and then sshing to the target machine from the bastion host. The recommended way to accomplish this is to use [ssh-agent](http://en.wikipedia.org/wiki/Ssh-agent) combined with ssh's authentication agent forwarding. Many unix flavored operating systems have ssh-agent functionality built in. If yours does not you'll want to load your private key into ssh-agent manually ( http://kb.iu.edu/data/aeww.html )

Once your key is loaded into ssh-agent you can ssh to the target bastion host and forward your authentication agent along with a command like `ssh -A root@admin.example.com`

### Staging
The staging hosts have most identity developer's and qa personnel's keys loaded for the `root` user. If your key is missing from the [list of authorized_keys](https://github.com/mozilla/identity-ops/blob/master/chef/cookbooks/access/files/default/root/.ssh/authorized_keys) open a github issue requesting access.

#### Bastion host name
* root@admin.identity.us-west-2.stage.mozaws.net

### Production
The production hosts are only accessible by Services Operations personnel.

#### Bastion host names
* [us-west-2 Oregon](http://aws.amazon.com/about-aws/globalinfrastructure/) : root@admin.identity.us-west-2.prod.mozaws.net
* [us-east-1 Virginia](http://aws.amazon.com/about-aws/globalinfrastructure/) : root@admin.identity.us-east-1.prod.mozaws.net

## Identifying a target host
To find the ip of a target host in a [stack](#stack) use the built in `get_hosts` tool. For example to see the ips of the webheads in stack 0703 run 

`get_hosts 0703 webhead`

To query the version of browserid on each host run 

```for host in `get_hosts 0703 webhead`; do ssh ec2-user@$host "rpm -q browserid-server"; done```

Or to, in parallel, get the uptime of each webhead

```pssh --user ec2-user --host "`get_hosts 0703 webhead`" --inline "uptime"```

Or run chef-solo

```pssh --user ec2-user -H "`get_hosts 0730`" --timeout=0 --inline --par=10 --extra-args='-t -t -o StrictHostKeyChecking=no' 'sudo chef-solo -c /etc/chef/solo.rb -j /etc/chef/node.json --force-formatter'```

To get a list of existing stacks run `get_hosts` or `get_hosts -o table`

## Determining configuration
To find out how a given instance is configured look at the node attributes for the instance in `/etc/chef/node.json`. In the node json file you'll see all the node's custom attributes as well as the `run_list`. The `run_list` lists the cookbooks that the node runs when provisioning itself. Our cookbooks can be found in `/root/identity-ops/chef/cookbooks` and third-party cookbooks are in `/var/chef/cookbooks`.

For example, if the `run_list` in the `node.json` file shows `"run_list": [ "recipe[persona-webhead]" ]`, then the associated cookbook can be found at `/root/identity-ops/chef/cookbooks/persona-webhead`.

You can examine the cookbook on the host or in github : https://github.com/mozilla/identity-ops/tree/master/chef/cookbooks

The provisioning steps for a cookbook are contained in its default recipe. For a webhead this would be in `/root/identity-ops/chef/cookbooks/persona-webhead/recipes/default.rb`

In this recipe you'll see resources defined as well as other recipes included. In the [persona-webhead coobook's default recipe](https://github.com/mozilla/identity-ops/blob/master/chef/cookbooks/persona-webhead/recipes/default.rb) you can see that a few other recipes are included with statements like `include_recipe "persona-common::default"`. You'll also see resources defined like `package` which install a package, or `file` which create a file on disk.

# Monitoring
## Availability Monitoring
To view the [Opsview](http://www.opsview.com/) web UI for an environment, browse to
* staging : https://monitor.identity.us-west-2.stage.mozaws.net/
* production us-west-2 : https://monitor.identity.us-west-2.prod.mozaws.net/
* production us-east-1 : https://monitor.identity.us-east-1.prod.mozaws.net/

Log in with Persona. If you're not granted access it's probably because you're not on the [approved list of users](https://github.com/mozilla/identity-ops/blob/master/chef/cookbooks/identity-gateway/files/default/var/www/mod_browserid_users). Open a Github issue to request access.

Once you're at the Opsview login screen, log in with the read only `identity` user with a password of `identity`.

## Performance Monitoring
To view the [Graphite](http://graphite.wikidot.com/) performance monitoring web UI browse to
* staging and production us-west-2 : https://perf.identity.us-west-2.prod.mozaws.net/
* production us-east-1 : https://perf.identity.us-east-1.prod.mozaws.net/

Here you can drill into the stack you're looking for in the "Tree" pane.

[[graphite_tree.png]]

For example to see performance graphs of the frontend load balancer for persona in stack 0703 go to `Graphite/aws/elb/0730/persona-org`

# Determining which stack is live
The easiest way to find out what stack is currently receiving traffic is to resolve the DNS name for the site you're wondering about. For example to determine the stack running in production, you could 

`dig login.persona.org`

which would show you the CNAME. If the CNAME was `persona-org-0625-599714699.us-west-2.elb.amazonaws.com.` then the stack would be `0625`. You can simplify the output with 

`dig login.persona.org CNAME +short`

# Determining ELB Load Balancer Information

To query for ELB DNS CNAMEs for a given stack run 

`get_hosts -e 0703`

or to get the name of a specific ELB

`get_hosts -e 0703 person-org`
