By default, Vagrant shares your project directory (the one containing the Vagrantfile) to the /vagrant directory in your guest machine.

Create and configure a guest machine, as specified by your Vagrantfile.

Explore the synced folder
On the virtual machine, list the files in the vagrant directory.

Tip: When you vagrant ssh into your machine, you're in /home/vagrant, which is a different directory from the synced /vagrant directory.

`vagrant@vagrant:~$ ls /vagrant`
`Vagrantfile`

Test the synced folder
To see the files sync between the guest machine and yours add a new folder in your virtual machine's vagrant directory.

`vagrant@vagrant:~$ touch /vagrant/foo`

`agrant@vagrant:~$ exit`
`logout`
`Connection to 127.0.0.1 closed.`
List the contents of your local vagrant directory, and notice that the new directory you created on your virtual machine is reflected there.

`$ ls`
`Vagrantfile foo`


