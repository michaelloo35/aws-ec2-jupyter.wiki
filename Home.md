# Welcome to the aws-ec2-jupyter tutorial!

## Prerequisites
* AWS account

## (Optional but good practice) Step 0 - create an IAM role
Because of security precautions, you should not use your AWS root account to perform day-to-day operations.
[AWS has an excellent tutorial on that](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html)

## choosing a region
To achieve the best network performance I suggest you choose the appropriate region depending on your location.
I will go with Frankfurt or in other words eu-central-1

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/region.png" height="20%" width="20%">

***

## Configure and start up a server

* First, head over to EC2 section in AWS management console

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/management-console-ec2.png" height="80%" width="80%">

* Then scroll-down and smash that **launch instance** button.
 
_In a cloud environment, you do not have direct access to physical servers instead you operate on abstraction provided by cloud providers in case of AWS those are called **instances**._

* Now you will proceed to the configuration of your instance it consists of 7 steps:
<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/configuration-steps.png" height="80%" width="80%">

* Step 1: Choosing an AMI.
AMI(Amazon Machine Image) - it's like a template from which your instance will be created i.e. an operating system and any pre-installed additional software.  

In this tutorial we will choose the first one, it should be the latest AMI prepared by AWS but it is possible to create your own AMI if you wish to do so.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/choose-ami.png" height="80%" width="80%">

* Step 2: Choose an instance type.
Here you can decide how "powerful" you instance will be and whether the underlying hardware should be optimized for specific kind of computation, for example, you could choose GPU optimized instance type for bitcoin mining.
[You can read more about instance types here](https://aws.amazon.com/ec2/instance-types/)

For the sake of this tutorial choose general purpose t2.micro type that is included in free-tier.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/instance-type.png" height="80%" width="80%">

* Step 3: Configure instance
Here you can manage some advanced configuration for your instance that will be not necessary for this tutorial so please proceed to next step by clicking "Next Add Storage" button.

* Step 4: Add Storage
EBS (Elastic Block Storage) - is an AWS abstraction for the underlying storage devices. There are two main parameters of EBS volume(size) and type([more about EBS types](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/ebs-volume-types.html)).

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/add-storage.png" height="80%" width="80%">

For volume, I would recommend choosing here any number between 8GB and 30GB(this is the maximum to stay within free tier). 
I will go with 24GB.

* Step 5: Add Tags
We can skip that one so clicks "Next: Configure Security Group" and proceed to the next step.
For bigger AWS accounts for instance enterprise, AWS tags make life a lot easier by allowing, for example, you could have a "team" tag that would allow easy infrastructure cost analysis among different teams. 

* Step 6: Configure Security Group
Security groups are AWS abstraction for a firewall. They allow you to control inbound and outbound network traffic on your instance. They are key elements in your instance's security.

Choose to create a new security group here.
Set the security group name to "aws-ec2-jupyter" and the description of your choice.
Add two security group rules like in the picture below.
The first one called "SSH" will allow connecting to your instance through terminal window from the internet.
You should specify the source as your ip address with a mask of 32 bits for security reasons.
[You can check your ip here](https://www.whatismyip.com/)
The second will open port 80 through which your notebook will be exposed to the world.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/sg+updated2.png" height="80%" width="80%">

After that click "Review and launch".

* Step 7: Review and launch
here you can review your configuration and then proceed and click "Launch".
You will be prompted with the key-pair box here. Choose to create a new key-pair and download it. Keep this file secret and do not share it with anyone. It will you allow to securely connect to your instance.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/launch-keypair.png" height="80%" width="80%">

So the second layer of security here, the first one is a security group that will allow you to reach the instance only from your IP and the second one - key-pair that allows AWS to confirm your identity when connecting to the instance.

After that, you can smash the "Launch instances" button. Now go back to EC2 section and wait until your instance's state will change to running and both status checks will pass.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/running-instance.png" height="80%" width="80%">

***

## Connect to your instance

* Step 1
In Instances subsection select your running instance and find and copy its public IP or domain either should work.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/instance-public-ip.png" height="80%" width="80%">

Then proceed to your terminal window and type following command:

{} -> placeholders that should be replaced with your data

`ssh ec2-user@{your-instance-public-ip} -i {path-to-your-instance-key-pair-file}aws-ec2-jupyter.pem`

You may be prompted with the following message:

`The authenticity of host '54.93.246.186 (54.93.246.186)' can't be established.

ECDSA key fingerprint is SHA256:{SECRET}.
Are you sure you want to continue connecting (yes/no)?`

If so type yes.
You may also be prompted with a warning message like:

`WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions 0644 for '/Users/admin/Downloads/aws-ec2-jupyter.pem' are too open.`

In this case you will need to narrow permissions of your key-pair with following command:

`chmod 400 {path-to-your-instance-keyp-pair-file}/aws-ec2-jupyter.pem`

and then try connecting again.
After a successful connection you will see IP of your instance at the beginning of the line in your terminal like this:

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/ssh-instance.png" height="80%" width="80%">

Now you are connected to the instance and can type commands.

## Setting up jupyter on the server

# Installing conda
In order to install jupyter-notebook you will need to install first Conda (Package, dependency and environment management).

First, Navigate to [miniconda downloads website](https://docs.conda.io/en/latest/miniconda.html)
Choose the latest 64-bit linux Conda installer and copy the url.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/conda-url.png" height="80%" width="80%">
Now get back to the terminal connected to your instance, in case of timeout (your terminal became frozen) reconnect to your instance using ssh command from earlier and execute the following commands:

`wget {replace with url to installer}
chmod +x ./Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh`

Now the installation process should start, you might need to type yes several times when requested.
After installation completes conda will be added automatically to your path variable but you still have to refresh your terminal to use the conda command. You can do that by typing:
`source ~/.bash_profile`

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/conda.png" height="80%" width="80%">

Then you can verify that conda was installed properly with:

`conda --version`

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/conda-version.png" height="80%" width="80%">

# Installing notebook
Having conda you can proceed and install jupyter notebook on your instance with the following command:

`conda install -c conda-forge notebook`
you might need to type yes several times when requested.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/conda-version.png" height="80%" width="80%">

# Running Jupyter on the instance
First to make access through browser more convenient forward all traffic from (previously exposed) http port 80 to jupyter's default port 8888 with command: 

`sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8888`

**IMPORTANT**
Since python is a powerful language you should protect your notebook with password. To do that type:

`jupyter-notebook password`
and type an appropriate password ( I recommand LastPass for generating good passwords )

Last but not least use this command to start jupyter-notebook:

`jupyter-notebook --no-browser --ip=0.0.0.0`

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/jupyter-running.png" height="80%" width="80%">

# Congratulations
Now you are running jupyter-notebook securely in a cloud.
You can connect to it with your browser of choice by typing 

`http://{your-instance-public-ip}`
in your browser address bar.

<img src="https://aws-ec2-jupyter.s3.eu-central-1.amazonaws.com/jupyter-browser.png" height="80%" width="80%">






