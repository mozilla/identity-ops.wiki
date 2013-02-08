Bootstrapping a Chef server
* This is not in a VPC since it'll be accessed by multiple regions and VPCs
* This isn't using knife ec2 at the moment because of the catch-22 of the lack of a chef server however I could see pointing to a free instance of opscode hosted chef only for provisioning our chef server
* This uses size m1.small though we may want to move to m1.medium over time as we grow the number of clients. We should watch performance
* This provisioning method uses the "svcops-sl62-base-key-us-west-2" keypair present in us-west-2. It doesn't need to and we could use any keypair here
* This is based off of the "SvcOps SL 6.2 v1.0" AMI at us-west-2

Outstanding questions
* How do we provide HA for the chef server or cross region data replication to be able to host it in multiple regions

# Establish Chef Server Security Group
    bin/ec2-add-group chef-server --description "Group to enable chef-server to be reached over 443 globally"
    bin/ec2-authorize chef-server --protocol tcp -p 443 # enable all internet clients to talk to the chef server over https
    bin/ec2-authorize chef-server --protocol tcp -p 22 --cidr 63.245.208.0/20 # enable mozilla IPs to SSH

# Provision Chef 11 on EC2

    myid="`date +%Y%m%d-%H%M%S`"; \
    bin/ec2-run-instances ami-5867ec68 \
      --instance-type m1.small \
      --group chef-server \
      --key svcops-sl62-base-key-us-west-2 \
      | tee ec2-instance.$myid.txt
    EC2_INSTANCE_ID="`awk '$1 == "INSTANCE" {print $2}' ec2-instance.$myid.txt`"
    bin/ec2-create-tags $EC2_INSTANCE_ID --tag Name=chef-server --tag Type=chef-server
    EC2_AVAILABILITY_ZONE="`awk '$1 == "INSTANCE" {print $8}' ec2-instance.$myid.txt`"
    unset EC2_PUBLIC_NAME
    while [ "${EC2_PUBLIC_NAME%compute.amazonaws.com}" = "${EC2_PUBLIC_NAME}" ]; do
      EC2_PUBLIC_NAME="`bin/ec2-describe-instances $EC2_INSTANCE_ID | awk '$1 == "INSTANCE" {print $4}'`"
      sleep 1
    done
    while ! ssh -o StrictHostKeyChecking=no -i ~/.ssh/svcops-sl62-base-key-us-west-2.pem root@$EC2_PUBLIC_NAME 'true' 2>/dev/null; do
      echo -n "."
      sleep 2
    done
    ssh -o StrictHostKeyChecking=no -i ~/.ssh/svcops-sl62-base-key-us-west-2.pem ec2-user@$EC2_PUBLIC_NAME '
    sudo yum install -y https://opscode-omnitruck-release.s3.amazonaws.com/el/6/x86_64/chef-server-11.0.4-1.el6.x86_64.rpm
    sudo chef-server-ctl reconfigure'

# Post Setup Config
    # This only ever need be done once
    bin/ec2-allocate-address --region us-west-2 \
      | tee ec2-elastic-ip.$myid.txt
    EC2_ELASTIC_IP="`awk '$1 == "ADDRESS" {print $2}' ec2-elastic-ip.$myid.txt`"
    
    bin/ec2-associate-address -i $EC2_INSTANCE_ID $EC2_ELASTIC_IP --region us-west-2
    bin/ec2-reboot-instances $EC2_INSTANCE_ID

    while [ "${EC2_PUBLIC_NAME%compute.amazonaws.com}" = "${EC2_PUBLIC_NAME}" ]; do
      EC2_PUBLIC_NAME="`bin/ec2-describe-instances $EC2_INSTANCE_ID | awk '$1 == "INSTANCE" {print $4}'`"
      sleep 1
    done
    while ! ssh -o StrictHostKeyChecking=no -i ~/.ssh/svcops-sl62-base-key-us-west-2.pem root@$EC2_PUBLIC_NAME 'true' 2>/dev/null; do
      echo -n "."
      sleep 2
    done