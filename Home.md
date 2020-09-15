Welcome to the Vagrant-Related wiki!

# **Introduction to Vagrant**

Vagrant is a tool for building and managing virtual machine environments in a single workflow. With an easy-to-use workflow and focus on automation, Vagrant lowers development environment setup time, increases production parity, and makes the "works on my machine" excuse a relic of the past.

For introduction please refer to: [Vagrant Introduction](https://www.vagrantup.com/intro)

To get started, Refer to: [To get started Vagrant](https://learn.hashicorp.com/vagrant)

## **Prerequisites:**
* Install the latest version of Vagrant. Refer to: [To Install Vagrant](https://www.vagrantup.com/docs/installation)
* Install VirtualBox. Refer to : [To install Virtualbox](https://www.virtualbox.org/)

## _Vagrant in Action:_
### Initialize Vagrant.
**vagrant init hashicorp/bionic64**
### Start the virtual machine.
**vagrant up**

SSH into this machine with **vagrant ssh**, and explore your environment. Leave the SSH session with **logout**.
When you are done exploring terminate the virtual machine, and confirm when the CLI prompts you by typing yes.
### To Destroy the Vagrant VM
**vagrant destroy**
