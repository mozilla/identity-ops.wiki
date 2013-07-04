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

```for host in `get_hosts 0703 webhead`; do ssh $host "rpm -q browserid-server"; done```

To get a list of existing stacks run `get_hosts` or `get_hosts -o table`
