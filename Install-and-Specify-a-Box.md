# Install and Specify a Box

Instead of building a virtual machine from scratch, which would be a slow and tedious process, Vagrant uses a base image to quickly clone a virtual machine. These base images are known as "boxes" in Vagrant, and specifying the box to use for your Vagrant environment is always the first step after creating a new Vagrantfile.

You can add a box to Vagrant with vagrant box add. This stores the box under a specific name so that multiple Vagrant environments can re-use it. If you have not added a box yet, do so now. Vagrant will prompt you to select a provider. Type 2 and press Enter to select Virtualbox.

**vagrant box add hashicorp/bionic64 **

This will download the box named hashicorp/bionic64 from HashiCorp's [HashiCorp's Vagrant Cloud box catalog,](https://app.vagrantup.com/boxes/search), where you can find and host boxes.
Boxes are globally stored for the current user. Each project uses a box as an initial image to clone from, and never modifies the actual base image. This means that if you have two projects both using the hashicorp/bionic64 box you just added, adding files in one guest machine will have no effect on the other machine.

Boxes are broken down into two parts—the username and the box name—separated by a slash. In the example above, the username is hashicorp, and the box is bionic64.