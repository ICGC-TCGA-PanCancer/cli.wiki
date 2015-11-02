##Getting started

### Launch a VM
Launch a new VM in Amazon EC2. You **must** use the AWS region "us-east-1" (AKA North Virginia) for this tutorial to work. If you are unfamiliar with the process of launching VMs in Amazon EC2, you may want to read [this guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/LaunchingAndUsingInstances.html). When setting up your instance, be sure to include enough storage space to install docker and download docker images. 40 GB should be enough. The instance type normally used for this is m3.large. The following screen-shots  illustrate how the VM should be configured.

#### Choosing an AMI
Choosing an Ubuntu 14.04 AMI (here, AMI ami-d05e75b8 was used)

![choosing an AMI](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/1_Choose_AMI.png)[Click for larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/1_Choose_AMI.png?raw=true)

#### Choosing an instance type
Choosing an m3.large instance type
![choosing an instance type](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/2_Choose_Instance_Type.png?raw=true "Click for larger view")

#### Configuring your instance
Configure your instance. If you want to use [termination protection](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html#Using_ChangingDisableAPITermination), this is the screen where you can enable it.
![Configuring your instance](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/3_Configure_Instance.png?raw=true)[Click for larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/3_Configure_Instance.png?raw=true)

#### Adding storage
Setting up storage. 40 GB should be sufficient.
![Add Storage](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/4_Add_Storage.png?raw=true)[Click for larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/4_Add_Storage.png?raw=true)

#### Setting tags
Setting tags on your instance. Here, you can set the instance name that your VM will use.
![Tag instance](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/5_Tag_Instance.png?raw=true) [Click for larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/5_Tag_Instance.png?raw=true)

#### Configuring security groups
Configuring security groups for your instance. You can use an existing group, or let AWS create a new one. *Notice that the rules have been set to allow ssh access from the source "My IP".* It is **very** important to restrict traffic to your VMs to *only* the machines that *need* access. **Avoid** using the "Anywhere" source. If you need to allow access from an IP address that is not "My IP", you can use a Custom IP source.

When you choose the "MyIP" option, The AWS Console will attempt to determine the IP address that you are using to connect to it. If you are behind a router, it will see the public-facing IP of the router.

**IMPORTANT:** Please make a note of the *name* of the security group that is chosen at this step, you _will_ need it later.

![Security Groups](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/6_Security_Group.png?raw=true) [Click for larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/6_Security_Group.png?raw=true)

#### Review and Launch
When you have completed configuring Security Groups, you should see a "Review and Launch" button. Clicking on that will bring up a Review page where you can review your instance details:

![Review](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/Review.png?raw=true) [Click for a larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/Review.png?raw=true)

Once you have reviewed your choices, you can click the Launch button to move on the the next step: [Choosing or Generating an SSH key pair](#choosing-or-generating-an-ssh-key-pair).

#### Choosing or generating an SSH key pair
When AWS is ready to launch your VM, it will prompt you to choose an existing SSH key or to create a new one, like this:

![Choose or Create a key](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/AWS_Create_Key.png?raw=true)[Click for a larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/AWS_Create_Key.png?raw=true)

Click [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#having-ec2-create-your-key-pair) for more information about creating AWS key pairs.

It is recommended to use keyfiles generated with this Amazon utility. If you have existing keyfiles you wish to use, you may do so, but please be aware that if your keyfiles require a user to enter a passphrase in order to use them, it may not work with this system. 

### SSH to VM

Once the VM is running, log in to your new VM over ssh. If you are not sure how to connect to your VM using ssh, right-click on your VM in the AWS EC2 Management Console and click "connect". You will get a detailed information from AWS about how to connect to your VM.
![Connect to Instance](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/AWS_connect_to_VM2.png?raw=true)[Click for a larger view](https://github.com/ICGC-TCGA-PanCancer/cli/blob/L4A/images/AWS_connect_to_VM2.png?raw=true)

You will need the key you used in [this step](#choosing-or-generating-an-ssh-key-pair)

### Set up files
You will now need to set up a few files on your VM.

  - You will need to put your AWS pem key on to this machine in `~/.ssh/FillInYourKeyName.pem`. Also make sure you set the permissions correctly on this file, you can do that with the command:
```
chmod 600 ~/.ssh/FillInYourKeyName.pem
```
You can do this by editing the files on your VM in an editor such as vi and copying and pasting from the original files on your workstation, or you can transfer the files from your workstation using a tool such as scp.
   
A call to scp takes the form:
```
$ scp -i <KEY TO AUTHENTICATE WITH> <FILE TO COPY> <USER>@<HOST>:<DESTINATION PATH ON HOST>
```
Transferring your pem key file to your new VM using scp on linux can be done like this:
 
```
$ scp -i <YOUR PEM KEY FILE>.pem <YOUR PEM KEY FILE>.pem ubuntu@<YOUR VM PUBLIC DNS OR IP ADDRESS>:/home/ubuntu/.ssh/<YOUR PEM KEY FILE>.pem
```
   See "Transferring Files to Linux Instances from Linux Using SCP" on [this page](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html) for more details about copying files to your VM.

Click [here](https://github.com/ICGC-TCGA-PanCancer/cli/wiki/2-Run-the-installer) to read about installing the Pancancer Launcher.