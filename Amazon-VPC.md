## What is a VPC?

You can think of Amazon's VPC (Virtual Private Cloud) as a way of provisioning a a virtual network instead of a set of independent virtual machines; a VPC gives you more control over the network than setting up a bunch of EC2 instances. When you set up a bunch of EC2 instances, for example, every node is internet addressable -- this doesn't make much sense for a database server. Using a VPC gives us security benefits, and lets our network look more similar to what it looked like on our own hardware (or presumably some other service).

This is Amazon's overview:
http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Introduction.html

Amazon's quick startup guide (walks you through creating one via the web portal):
http://docs.aws.amazon.com/AmazonVPC/latest/GettingStartedGuide/ExerciseOverview.html

A table of most?all? of Amazon's VPC related docs:
http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/Welcome.html

A good blog post from someone who's transitioned from EC2 to VPC (it might be more helpful to start here and then read the Amazon docs):
* http://blog.engineering.kiip.me/post/12288961849/ec2-to-vpc-transition-worth-doing
* http://blog.engineering.kiip.me/post/14317098482/ec2-to-vpc-executing-a-zero-downtime-migration

A short video if you don't want to read anything just yet but just want a (very) high level overview:
http://www.youtube.com/watch?v=rv7-ec9Wt_U

## Creating a VPC programatically

From the docs: Amazon EC2 and Amazon VPC share the same programmatic interface.

Description of ways to access EC2/VPC (command line, web services, library): http://docs.aws.amazon.com/AmazonVPC/latest/GettingStartedGuide/WhereGoFromHere.html#AccessService

Description of the apis: http://docs.aws.amazon.com/AWSEC2/latest/APIReference/Welcome.html

Amazon's official Node SDK: 
* http://docs.aws.amazon.com/nodejs/latest/dg/nodejs-dg-aws-sdk-for-node.js.html
* http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/frames.html
* https://github.com/aws/aws-sdk-js

And there are other node libs:
* https://npmjs.org/package/awssum
* http://www.livelycode.com/aws-lib/ (IIRC awsbox uses this one)

Amazon's official Ruby SDK:
* http://aws.amazon.com/sdkforruby/

Not sure if this is helpful, but it looks like there is a tool called "Cloud Formation", which is a higher level tool for provisioning. There is some discussion about integrating that with Chef.

* http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
* http://community.cloudsidekick.com/blog/chef-and-cloud-formation
* http://aws.amazon.com/cloudformation/aws-cloudformation-articles-and-tutorials/ (provides a link to a pdf about integrating with chef)

More info on EC2/Chef:
* http://wiki.opscode.com/display/chef/EC2+Bootstrap+Fast+Start+Guide
* http://wiki.opscode.com/display/chef/Launch+Cloud+Instances+with+Knife
