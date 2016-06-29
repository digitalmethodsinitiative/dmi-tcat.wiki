1. Sign up to Amazon WS, following [this guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#sign-up-for-aws)  

	Choose a **Ubuntu** installation. Pay special attention to **Security Groups**: Amazon firewalls the HTTP (web-traffic) port by default. You have to explicitly open the HTTP port in the Amazon interface.
* On AWS, create a IAM user, following [this guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#create-an-iam-user) 
* Create and download an AWS key pair, following [this guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#create-a-key-pair) 
* Connect to your AWS EC2 instance with SSH, following [this guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)  
  
	For Ubuntu, the user name is `ubuntu`. So in Terminal you will enter something like this

	```
	ssh -i /path/my-key-pair.pem ubuntu@ec2-123-45-678-9.compute-1.amazonaws.com
	```
* Go to [apps.twitter.com](https://apps.twitter.com/) and create a new app, then generate an *Access Token* and a *Token Secret*.
* Follow the TCAT [automated installation guide](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Installation-Guide#automated-installation) 